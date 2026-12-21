---
layout: post
title: "Semantic meaning: what the words around a value say"
description: "The fourth detection signal: a model that reads the words around a value, which finds names in plain text that no pattern or key would catch."
series: masking
part: 5
---


Patterns, intrinsic form and structural position all need something besides the words themselves: a known format, a check digit, randomness or a key. A note like "Jan from Acme asked us to retest the payment flow" has none of those. Jan is a person and Acme is a company only because of the words around them.

This post is about the fourth detection signal, semantic meaning: a model reads the text and says what each part of it is. It's the only signal that can find a name in a sentence. It's also the one that's wrong most confidently, so most of this post is about where it fails and what to put around it.

## Named Entity Recognition (NER)

The classic tool here is named entity recognition (NER). A model reads the text and labels spans as a person, a place or an organization. Most NER models come with a fixed set of labels, and some also let you name the labels at runtime instead.

Whichever model you pick, expect it to over-predict names. Even the authors of GLiNER2-PII, a model built for PII, say so openly. Their model sometimes confuses names with common nouns, organizations or product names. The other models I tried did it too.

Also, don't forget to keep only the labels that pay. A label is worth only what it catches that the other signals don't. It might be tempting to ask for every label the model supports, but when I tried twelve of them, most didn't pay off:

- `customer_id` tagged the words `userId` and `customerId` themselves.
- `account_number` tagged plain amounts like `124000`.
- `phone_number` read JSON floats and millisecond timestamps as phone numbers.
- `api_key` and `internal_hostname` found nothing the patterns didn't already find.

So ask the model only for what the other signals can't find.

## Picking a model

I tested five models on the same pentest prompts. Here's what each did well and where it fell short:

| Model | Strength | Drawback |
| --- | --- | --- |
| spaCy `en_core_web_lg` | milliseconds per prompt | 15% precision; read Czech words and XML tags as names |
| NameTag 3, Czech model | knows Czech inflection: `Brně` is Brno | trained on general Czech text; about 5% of its detections were useful |
| Flair `ner-english-large` | 2.6× more real values than spaCy at higher precision, Czech names with diacritics | needs a GPU |
| OpenAI Privacy Filter (PyTorch) | raised recall by several points on my GPU pipeline | 37 s on my longest prompt on a CPU; no organization label |
| GLiNER2-PII | labels chosen at runtime | about 2.5 s per prompt on a laptop CPU; over-predicts names |

For maskerade I chose GLiNER2-PII. It runs on a laptop CPU, so I could drop Flair and the GPU with it. And because it takes labels at runtime, it can look for organizations too.

OpenAI Privacy Filter deserves a second try. I ran its PyTorch version, which is slow on a CPU, and didn't know the model also ships as a quantized ONNX build. PrivAiTe uses that build, and on my laptop it had a median of 341 ms per message, against 811 ms for my pipeline with GLiNER.

## Right answer, wrong question

Ask an NER model whether `GitHub`, `OWASP` or `Django REST framework` is an organization, and it says yes. It's right. But masking them is useless, because none of them is the client. The model correctly answers "is this an organization", but your masking needs "is this client data". On the public HTTP corpus, GLiNER's organization spans were 63% of all over-masks.

**A confidence threshold doesn't fix it.** The model's confidence tracked how famous a name is, not whether it belongs to the client. When I raised the organization threshold, a client bank's name dropped out at 0.65, while `sqlmap` and `WSDL` survived to 0.90. A moderate threshold plus evidence works better. Mask an organization only if one of two things holds:

- **It ends in a registered legal form**, like `a.s.`, `GmbH`, `plc` or `SE`. ISO 20275 and GLEIF publish the list. In my test, this matched over nine in ten real company names and none of 282 technology terms.
- **It shares a word with client identity already found in the same chat**: a name the pentester entered, a masked hostname or an email domain. If the traffic contains `portal.acmebank.cz`, then `Acmebank` in a sentence is masked and `OWASP` isn't.

The most reliable source of the client's name is still the pentester. A masking tool should ask for the client's name and domains before the first request. The model then becomes a safety net for names nobody thought to enter.

**Program identifiers look like names.** A model reads `onLoginSuccess` as a person. Nobody writes a person's name in camelCase, so camelCase person spans can go. For organizations, drop only lowerCamelCase, because a client can write its name as `AcmeBank`. Leave hyphens and underscores alone too - a tenant slug like `acme-bank-cz-prod` names the client.

**A label can be named for something it never catches.** GLiNER's credential label tagged translation keys like `invalidPasswordMinLengthMessage`. It caught no credential in either of my data sets and caused 665 over-masks on the corpus. Switch a label like that off with a threshold above 1.0 rather than removing it from the request. GLiNER scores every span between 0 and 1, so a threshold above 1.0 means the label never fires. And GLiNER reads all the labels together with the text, so removing one changes how it scores the others. The same text can then come back as a person or an organization.

## Caveats from practice

**Wrong labels can cover right spans.** When I dropped the phone label, a bare international number with no `+` and no spaces stopped being masked. No pattern matched it, and the phone label had been the only thing catching it. Dropping the organization label briefly did the same to a few opaque IDs it had been tagging by accident. Before you remove a label, look at what it catches that it shouldn't own, and hand that to the signal that should.

**Long messages get cut into pieces.** An NER model can read only a limited amount of text at once, a few hundred words in GLiNER's case. Anything longer is split into chunks, and the model reads each chunk on its own. If a cut falls between "Jan from Acme" and "asked us to retest", the model no longer sees the words that make Jan a person. So cut at line breaks, where a thought usually ends. Chunks of about 1,200 characters worked for me.

**Trust the offsets, not the text.** NER libraries usually return each span's position and its text. They don't always agree: GLiNER2 once returned a bare hostname as a Markdown link, a string that doesn't exist in the input. Masking that string does nothing. Take the text from the input at the returned offsets instead.

**It will read your own placeholders.** Earlier stages have already replaced their findings with placeholders like `[PHONE_NUMBER_1]`, and a model happily detects `PHONE_NUMBER_1` as a new entity. Masking it nests one placeholder inside another. Drop spans that sit inside brackets or look like a placeholder.

**There's always a cost.** Every chunk costs a full pass through the model. On my laptop, that was about 1.2 seconds per chunk with GLiNER, and a 4.5 KB message with nothing to find still took 9.4 seconds. Large bodies are mostly bundles, dumps and generated markup, not the prose this signal is for, so it pays to skip them. With a limit of 16,384 characters, skipping the 41 corpus messages above it lost no true positives and removed 378 over-masks. The catch: a client name in prose inside a very large body won't be seen by this layer.

## Where semantic meaning stops working

**Text can't tell a vendor from a client.** `Acme Bank` and `Django REST framework` are both capitalized words that name an organization. Nothing in the words says which one is your client. That's why organizations need outside evidence.

**Opaque IDs mean nothing to it.** A value like `82yaragy7jy95uk` has no meaning to read. A model that reads meaning can only guess, and it sometimes guesses organization, which is the accidental coverage from the section above.

**It costs time.** Every other signal in this series runs in milliseconds on a typical message. This one needs seconds per message on a laptop CPU.

## What semantic meaning adds

Here are the four signals on the public HTTP corpus.

| Layers | Values found | Precision |
| --- | --- | --- |
| Semantic meaning only | 10.2% | 26.9% |
| Patterns + intrinsic form + structural position | 94.8% | 52.9% |
| All four | 95.7% | 45.6% |

On HTTP traffic, the gain is under one point, and precision drops by seven. Most values there are tokens, hosts and keys, and the other signals already find them. The model's strength is prose. On my 30 pentest prompts, adding it lifts values found from 76.8% to 87.1%, while precision goes from 80.5% to 76.9%.

The price is time. On my laptop (Intel i7-1365U, 8 threads), the median corpus message took 2.5 ms without the model and 867 ms with it, and the whole corpus took 54 minutes instead of 31 seconds. So a masking tool should make the model optional, or run it only where it pays: on the prose a pentester writes, not on every message from the proxy.

## Four signals, most of the value

Patterns know published formats, intrinsic form knows whether a value is valid, encoded or random, structural position knows what a value is called, and semantic meaning knows what the words around it say. Each finds things the others miss, and each has its own false positives.

These four are the most basic techniques for finding sensitive data, and in my measurements they do most of the work.
