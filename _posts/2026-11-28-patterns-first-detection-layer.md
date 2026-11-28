---
layout: post
title: "Patterns: the first detection layer for pentest prompts"
description: "Patterns alone find about half of the sensitive data in pentest work, with precision close to 90%. Where patterns come from, what makes them work on HTTP traffic, and where they stop being the right tool."
series: masking
part: 2
---

In the first post I described four signals that good detection is built on. This post is about the first one, known patterns: the values someone published a format for. The usual tool for that is a regular expression, so this post is mostly about regex.

Regex is the oldest and least exciting layer, but on pentest traffic it's the strongest one. Patterns alone find about half of the sensitive data. On my set of pentest prompts, maskerade's regex layer masked 57% of the sensitive values, with precision close to 90%.

| Pattern layer only | Masked | Precision |
| --- | --- | --- |
| maskerade (regex) | 57.2% | 89.6% |
| PrivAiTe (light) | 50.1% | 58.9% |
| LiteLLM + Presidio (patterns) | 49.7% | 83.7% |
| maskflow (patterns) | 29.7% | 60.0% |

That result says nothing special about regular expressions, only that the patterns are what matter. All four tools have a pattern layer, and they still end up almost 30 points apart, with precision anywhere from 60% to 90%. Which formats a tool knows, and what it does around each match, decides how well it works. So below I go through what a pattern layer is, where the patterns come from, what it takes to make them work well on HTTP traffic, and where patterns stop being the right tool.

## What a pattern layer is

A pattern layer looks for values whose format someone published. A vendor decides what its tokens look like and documents it. A standard defines how a JWT or a private key is written down. Once the format is public, anyone can write a pattern for it.

Some formats carry a fixed prefix, which makes them easy and safe to match:

- `AKIA…` is a long-term AWS access key ID, `ASIA…` a temporary one.
- `ghp_…` is a GitHub personal access token, `xoxb-…` a Slack bot token, `sk_live_…` a Stripe secret key.
- `eyJ…` starts almost every JWT.
- `-----BEGIN RSA PRIVATE KEY-----` and `$2b$12$…` (bcrypt) announce themselves.

Other formats have no prefix but a strict shape: an email, a UUID, an IPv4 address in a private range.

Patterns have three strengths:

- **Deterministic.** The same input always gives the same answer.
- **Fast.** On my laptop, the regex layer took a median of 1.4 ms per HTTP message.
- **Clear labels.** The placeholder can say `[AWS_ACCESS_KEY_1]` instead of a vague `[SECRET_1]`, which helps the model reason about the finding.

They also have one weakness. A pattern only knows the formats that existed when someone wrote it. A token type launched next month, or an ID format invented by your client's developers, is invisible to it.

## Where the patterns come from

Patterns come from several places, including:

- **Vendors** that document their own token formats, like AWS.
- **Standards** that define how a value is written, like JWT.
- **Frameworks** that set conventions every app built on them inherits, like `JSESSIONID`.

You don't have to collect them from scratch. Secret scanners like [gitleaks](https://github.com/gitleaks/gitleaks), [TruffleHog](https://github.com/trufflesecurity/trufflehog) and [detect-secrets](https://github.com/Yelp/detect-secrets) have done a lot of this work already, and their rule sets are public. They're a good place to start. But a secret scanner reads source code and a PII recognizer reads prose, so neither covers what fills a pentest: session cookies, CSRF tokens, request headers. Those patterns you have to add yourself.

When you're unsure whether to add a pattern, ask whether the format is general. If it is, like a cookie name a whole framework uses, it deserves a pattern. If it's one client's own ID scheme, it doesn't belong in the list.

## Making patterns work on HTTP traffic

A list of patterns is only half the layer. The other half is what happens around each match, and that's what makes the patterns work on pentest traffic.

**Mask the value, keep the key.** In `"password":"Str0ngP@ss2026!"` the key stays untouched and only the value becomes `[CREDENTIAL_1]`. The model still sees that a password was sent and can reason about the structure.

**Require context for weak formats.** A Czech company ID (IČO) is just eight digits, and eight digits are everywhere. On my HTTP corpus, which contains no IČO at all, a bare eight-digit pattern matched 153 times, most often `max-age=31536000` from a response header. Requiring a word like "IČO" or a legal form like "s.r.o." nearby brought that to zero. In my tests, a range of 50 characters on each side worked best.

**Let arithmetic confirm the shape.** Any run of 13 to 19 digits looks like a card number, but only one in ten passes the Luhn check. So the card pattern runs Luhn before it counts as a match: `4111 1111 1111 1111` is masked, and `4111 1111 1111 1112` isn't.

**Never mask "nothing".** A pattern that captures whatever follows a key also captures `null`, so `"secret": null` would come out as `"secret": [CREDENTIAL_1]`. So every captured value is compared, as a whole, with a short list of empty markers like `null`, `undefined` and `N/A`.

**Ignore values shorter than three characters.** Passwords, tokens and hashes are never that short. The rule keeps out junk like `==` and similar values captured from JavaScript.

**Use validation libraries.** `{"number": "420741598696"}` is a phone number, but twelve plain digits also look like a timestamp or an order ID. So it counts only if [libphonenumber](https://github.com/google/libphonenumber) says the digits can be a phone number and a word like `phone` or `tel` is nearby.

## What patterns shouldn't do

It's tempting to add a pattern every time something slips through. But many values have no published format, and a pattern for them either misses most cases or fires everywhere. Each of these is better handled by another signal:

- **Names and organisations.** "Tereza Malá approved the change" has no format. A name model reads it correctly as a name.
- **Values that only matter because of their key.** In `{"claimNumber": "B3-94108-XY"}` the value looks like nothing on its own. The key says what it is, so the layer that reads keys catches it.
- **Secrets with no prefix.** An in-house API key is just 40 random characters. A randomness test finds it without knowing who issued it.
- **Identifiers proven by arithmetic.** A pattern can check that something looks like an IBAN or a Czech birth number. Only the mod-97 or mod-11 check proves it is one.

## Pattern layers compared

Every masking tool I tested has a pattern layer, so I ran all four on my public HTTP corpus with everything else switched off.

| Pattern layer only | Masked | Masked completely | Precision | Over-masks | JSON bodies broken (of 348) | Median time |
| --- | --- | --- | --- | --- | --- | --- |
| maskerade (regex) | 85.4% | 84.8% | 88.5% | 211 | 0 | 1.4 ms |
| maskflow (patterns) | 52.8% | 17.9% | 24.4% | 3,131 | 0 | 1.0 ms |
| PrivAiTe (light, no spaCy model) | 46.5% | 14.2% | 10.5% | 7,585 | 17 | 8.3 ms |
| LiteLLM + Presidio (pattern entities) | 40.6% | 8.0% | 18.4% | 3,450 | 50 | 44.7 ms |

The difference comes from which formats each tool implements. Every tool masked all 530 target hosts, because in this corpus they're IP addresses and every pattern set has an IP recognizer. The gap is in values that only exist in web traffic:

| Value type | maskerade | maskflow | PrivAiTe | LiteLLM |
| --- | --- | --- | --- | --- |
| Session IDs (of 230) | 180 | 17 | 7 | 7 |
| JWTs (of 149) | 149 | 149 | 93 | 41 |

A PII pattern set has no reason to know what a session cookie looks like. And the patterns it does have were written for prose, so in HTTP they fire on the wrong things. PrivAiTe's pattern layer masked 5,766 URLs that weren't sensitive. LiteLLM's masked 1,066 values as US driver's licences. maskflow's pattern for person names fired 2,039 times on things that weren't names. And this brings us to the next important point.

## Layered detection is good detection

Each layer should catch only what it's good at, and leave the rest to the layers built for it. maskerade is a good example. Regex takes the known formats and stays precise: 88.5% on traffic, 89.6% on prompts. Key names, randomness, checksums and a name model take what has no format.

maskflow shows the opposite. Its pattern layer also tries to find names, and on web traffic those name patterns fired 2,039 times on things that weren't names. A name has no format, so a pattern for names can only guess. Why build name patterns when a name model is built for exactly this job? Let the model find names, and keep the patterns for formats.

To be fair to the other tools, they're layered too, and the pattern layer isn't how anyone should run them. These are the full configurations from my [benchmark](https://github.com/adamectimotei/maskerade-proxy/blob/main/BENCHMARK.md):

| Tool, full configuration | HTTP corpus | Prompts |
| --- | --- | --- |
| maskerade, full tier | 95.7% | 92.0% |
| maskerade, fast tier (default) | 94.8% | 81.6% |
| PrivAiTe, max | 72.1% | 71.3% |
| PrivAiTe, onnx (default) | 69.5% | 69.4% |
| maskflow | 54.4% | 34.0% |
| LiteLLM + Presidio | 45.5% | 61.8% |

## What's next

The next post is about the second signal, intrinsic form: what a value is, mathematically. That covers checksums, like the mod-97 check that tells a real IBAN from a random run of digits, and randomness tests for secrets nobody has a pattern for. One of them uses an LLM's tokenizer to tell a random secret from an ordinary word, which is one of the most interesting tricks in the whole pipeline.
