---
layout: post
title: "Intrinsic form: what a value is, not what it looks like"
description: "The second detection signal: checksums, encoding standards and randomness tests, which recognize a sensitive value by what it is rather than by a known format."
series: masking
part: 3
---


In the last post I wrote about patterns, and we saw how precise they are: about nine in ten values they mask are really sensitive. But patterns only know the formats that existed when someone wrote them. A token type launched next month, or a bank account number that looks like any other run of digits, slips through.

This post is about the second detection signal, intrinsic form. Patterns ask whether a value matches a format someone published. Intrinsic form asks what the value is, mathematically. Does it pass its own check digit? Does it follow a published encoding? Or is it random in the way only secrets are random?

## Checksums: arithmetic that proves an identifier

Many identifiers carry a check digit. Every IBAN leaves a remainder of 1 when divided by 97. Card numbers pass the Luhn check. A Czech bank account passes a weighted mod-11 check.

That makes a checksum a precise filter. Take a Czech bank account like `19-2000145399/0800`. It's just digits, a slash and four more digits. But that shape is everywhere: `12/2026` is a date, `1920/1080` a screen resolution, `1024/4096` a ratio. A pattern would match them all. The mod-11 check keeps the account and rejects the rest.

One check can also cover a lot of countries. IBAN uses the same mod-97 calculation for every country in the registry, so there's no need for a separate German, Italian or Slovak detector.

A checksum also tells real data from made-up data. A number that fails the check was never issued, so it isn't anyone's account and there's nothing to protect. Leaving it unmasked even helps, because the model keeps more context to reason with. I learned this from my own test prompts. I had typed bank accounts like `1234567890/0800` by hand, and none of them passed mod-11. My benchmark counted them as misses, but the detector was right and my test data was wrong. If you build test data for a detector, generate valid values, or your benchmark will punish correct behavior.

Checksums have one weakness worth knowing: **they pass by chance**. A single check digit lets about one random number in ten through. That's fine for a long IBAN, but short checks fire on noise. A JSON metric like `"lastScrapeDuration":0.123456782` contains a valid Dutch citizen number. Short checks need context, like the word "BSN" nearby, before they count.

## Encoding standards: formats that describe themselves

Some values aren't checked by arithmetic but by their own structure, defined in a public standard. The difference from a pattern is that the value is decoded and checked, not just matched by shape:

- **JWT** (RFC 7519): three base64url segments, and the first two must decode to JSON. An `eyJ…` fragment that doesn't decode isn't a JWT.
- **UUID** (RFC 9562): the version digit and the variant bits sit in fixed positions and only allow certain values.
- **Windows SIDs**, **AWS ARNs** and **MAC addresses** each follow a published grammar.

This part overlaps with patterns on purpose. When a pattern breaks, structure is the safety net. maskerade's MAC address pattern once had a bug that captured only the last three characters of the address. The address was still masked, because this layer recognized it by its IEEE 802 grammar.

Encoding standards have one weakness too: **valid doesn't mean sensitive**. Every Windows SID follows the same grammar, but `S-1-5-32-544` is the built-in Administrators group on every Windows machine, and `S-1-5-18` is Local System. Both are public. Only a SID that contains a domain identifier points to a specific organization.

## Randomness: from entropy to tokenizers

Most secrets have no prefix and no check digit. An in-house API key, a session token or a signing key is just a long random string. Being random is the one property they all share, because that's how they're made. So the last part of this layer asks: is this string random?

For years, the go-to answer was **Shannon entropy**, and secret scanners like TruffleHog, gitleaks and detect-secrets all use it. Entropy measures how evenly the characters in a string are spread. The problem is that it looks only at the characters, not at what they spell. A long code identifier like `PInvoke.User32.WindowMessage.WM_SYSCOLORCHANGE` mixes cases, digits and dots, so it scores above the usual 4.5 limit. A short random token can't score high at all, because the score is capped by the length: a 22-character string can't go above 4.46, so even a perfectly random token like `q7Xk2mZp9RvT4wLn8sBfYd` never reaches 4.5.

**Token efficiency** is a newer idea from Zach Rice, the original author of gitleaks, in his scanner Betterleaks. It uses the tokenizer that LLMs use to read text. A tokenizer cuts text into tokens, which are just chunks it has seen often in huge amounts of text and code. `PInvoke.User32.WindowMessage.WM_SYSCOLORCHANGE` looks complicated, but it's made of familiar chunks like `Invoke`, `.User` and `Message`, so it becomes just 12 tokens. A random string like `qT7vZ2mK9pX4wR8sL1nB6yH3jF5dG0aC2eU8iO4t` has no familiar chunks, so it falls apart into single characters. Divide the length of a string by its number of tokens and you get its token efficiency.

<style>
.tokens { margin: 1.4rem 0 1.6rem; }
.tokens p { margin: 0 0 0.2rem; font-size: 0.95rem; }
.tokens .row { font-family: var(--font-mono); font-size: 0.9rem; line-height: 2.1; margin: 0 0 1.1rem; }
.tok { display: inline-block; padding: 0 0.35em; margin: 0 1px; border-radius: 4px; border: 1px solid; white-space: pre; line-height: 1.6; }
.t0 { background: rgba(59,130,246,.14); border-color: rgba(59,130,246,.45); }
.t1 { background: rgba(234,179,8,.18); border-color: rgba(202,138,4,.5); }
.t2 { background: rgba(34,197,94,.15); border-color: rgba(22,163,74,.45); }
.t3 { background: rgba(168,85,247,.14); border-color: rgba(147,51,234,.45); }
</style>
<div class="tokens">
<p><strong>A long identifier made of words</strong>: 46 characters ÷ 12 tokens = <strong>3.8 characters per token</strong></p>
<div class="row"><span class="tok t0">P</span><span class="tok t1">Invoke</span><span class="tok t2">.User</span><span class="tok t3">32</span><span class="tok t0">.Window</span><span class="tok t1">Message</span><span class="tok t2">.W</span><span class="tok t3">M</span><span class="tok t0">_SY</span><span class="tok t1">SC</span><span class="tok t2">OLOR</span><span class="tok t3">CHANGE</span></div>
<p><strong>A random 40-character secret</strong>: 40 characters ÷ 40 tokens = <strong>1.0 characters per token</strong></p>
<div class="row"><span class="tok t0">q</span><span class="tok t1">T</span><span class="tok t2">7</span><span class="tok t3">v</span><span class="tok t0">Z</span><span class="tok t1">2</span><span class="tok t2">m</span><span class="tok t3">K</span><span class="tok t0">9</span><span class="tok t1">p</span><span class="tok t2">X</span><span class="tok t3">4</span><span class="tok t0">w</span><span class="tok t1">R</span><span class="tok t2">8</span><span class="tok t3">s</span><span class="tok t0">L</span><span class="tok t1">1</span><span class="tok t2">n</span><span class="tok t3">B</span><span class="tok t0">6</span><span class="tok t1">y</span><span class="tok t2">H</span><span class="tok t3">3</span><span class="tok t0">j</span><span class="tok t1">F</span><span class="tok t2">5</span><span class="tok t3">d</span><span class="tok t0">G</span><span class="tok t1">0</span><span class="tok t2">a</span><span class="tok t3">C</span><span class="tok t0">2</span><span class="tok t1">e</span><span class="tok t2">U</span><span class="tok t3">8</span><span class="tok t0">i</span><span class="tok t1">O</span><span class="tok t2">4</span><span class="tok t3">t</span></div>
</div>

People have run token efficiency tests over large sets of known secrets and known non-secrets, and the value that separates them best is around 2.2 to 2.5 characters per token. That's the range to use when you look for secrets.

I compared both methods (Shannon entropy and token efficiency) on my test datasets, and the results confirm it.

| Method | Values it found | Precision |
| --- | --- | --- |
| Shannon entropy | 336 | 45% |
| Token efficiency | 519 | 45% |

Token efficiency found 519 values against Shannon's 336, more than half as many again, at the same precision.

## Where intrinsic form stops working

**Random isn't always secret.** HTTP traffic is full of harmless random strings. A file upload separates its parts with a random multipart boundary (`boundary=8d7b5f2c9e4a4f1b9c3d2e6f7a8b9c0d`). Subresource Integrity puts a hash of a public file in a `<script>` tag (`integrity="sha256-47DEQpj8HBSa+/TImW+5JCeuQeRkm5NMpJWZG3hSuFU="`). Build tools put a content hash in every asset file name (`main.3f2a9c1e5b7d4e8a9c21.js`). All three score between 1.0 and 1.5 characters per token, so a randomness test flags all of them. The fix is a short list of exceptions, and each one has to be proved by the format's own standard, not by how the string looks. A real multipart boundary opens the first part and closes the last, so it always appears at least twice. An integrity hash only counts if its decoded length matches the algorithm in front of it. Every exception is a hole a real secret could slip through, so the list stays short.

**Some harmless values stay masked on purpose.** A git commit hash is 40 hex characters. A SHA-1 password hash is also 40 hex characters, and so were GitHub's old access tokens. The commit hash is harmless, the other two are not, and nothing in the string tells them apart. So the safe choice is to mask all of them: hiding a commit hash costs the reader almost nothing, while leaking a token costs a lot. The same goes for base64 that decodes to a gzip stream: it might be a compressed favicon, or a database dump.

**Short values don't work.** Token efficiency needs length. Below about 20 characters, almost everything splits into small tokens: `v1.2.3` scores 1.0, exactly like a random string. So don't score short strings at all. This will keep version numbers and short IDs out. A short secret then has to be caught by another signal.

**Not every secret is random.** A password like `Summer2024!` is made of words, so it compresses well and looks harmless. Usernames, names and internal hostnames aren't random either. Intrinsic form has nothing to say about them. They need a different signal: the key a value sits under, or what the words mean.

## What intrinsic form adds to patterns

In the last post I argued that detection has to be layered, because no single signal finds everything. Here's what that looks like with the first two layers on the public HTTP corpus:

| Layers | Values found | Precision |
| --- | --- | --- |
| Patterns only | 85.4% | 88.5% |
| Intrinsic form only | 34.5% | 47.4% |
| Patterns + intrinsic form | 93.3% | 74.5% |

On its own, intrinsic form is weak, but on top of patterns it found 151 values they missed, all of them through the randomness test: CSRF tokens, session IDs and API keys with no known prefix. It also flagged 398 strings that nobody annotated, 357 of them through the randomness test. That's the trade-off.

## What's next

Patterns know published formats. Intrinsic form knows whether a value is valid, encoded or random. Neither can see that `"approver": "jnovak"` holds a username, or that `Summer2024!` sits under a `password` key.

The next post is about the third signal, structural position: masking a value because of where it sits, even when nothing about the value itself looks sensitive.
