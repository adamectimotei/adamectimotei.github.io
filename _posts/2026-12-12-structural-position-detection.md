---
layout: post
title: "Structural position: where a value sits"
description: "The third detection signal: matching the key a value sits under, which finds sensitive values that have no format of their own."
series: masking
part: 4
---


Patterns and intrinsic form find sensitive values by looking at the value itself. That leaves a gap, because many sensitive values look like nothing at all. A claim number like `CLM-2026-00847`, an employee reference, a customer's name in a JSON field: no pattern knows their format, they carry no check digit, and none of them is random.

What gives them away is where they sit. A value under a key called `claimNumber` is a claim number, whatever it looks like. This post is about the third detection signal, structural position: match the key, mask the value.

## Match the key, mask the value

Value formats are endless, because every application invents its own IDs. Key names aren't. Developers usually pick from a small shared vocabulary, so `claimId`, `claim_id`, `claimNumber` and `ClaimID` mean the same thing in most codebases. That's why this signal generalizes: one rule for "claim" plus "id" covers most applications that have claims.

Matching keys sounds trivial, but the obvious way is wrong. Take Rails, which filters sensitive parameters out of its logs by partial match. Its default list includes keywords like `_key`, `token` and `otp`. That means `partition_key`, `max_tokens` and `footprint` get filtered too. That's fine for a log, where filtering too much costs nothing. In a prompt, every false match hides context the model needs.

What works better is to split the key into words, whether it's written in camelCase, snake_case, kebab-case or with dots, and match whole words:

- `customerAccountNumber` becomes customer, account, number: masked
- `orderId` becomes order, id: masked
- `orderBy` becomes order, by: not masked
- `author` stays author, so it never matches "auth"

The rules on top of that lean toward catching. A missed password or client ID is a leak that can't be taken back, while an extra mask only costs the model some context. So when the key says a value is sensitive, the value is masked, whatever it looks like. There are three kinds of rules. Secret words like password, token, secret or session mask a value on their own. So do personal data words like email, phone, iban or birthdate. And a business noun followed by an ID word, like order plus id or claim plus number, marks an identifier that belongs to a client. That last rule is what catches `CLM-2026-00847`: neither word is sensitive alone, but together they are.

## Finding the keys

HTTP traffic isn't only JSON like `{"email": "jan.novak@acmebank.cz"}`. The same pair often arrives as a query string, `?email=jan.novak@acmebank.cz`, and that's just the start:

| Where | How the key names the value |
| --- | --- |
| Multipart upload | `Content-Disposition: form-data; name="email"`, with the value in the body of the part |
| GraphQL | `query { user(email: "jan.novak@acmebank.cz") { id } }` |
| SQL in a pentest prompt | `SELECT id FROM customers WHERE email = 'jan.novak@acmebank.cz'` |

A key finder that only reads JSON misses all of these. Fortunately, each format is defined by a standard or a common convention, not by any single application. So the work is finite: one small extractor per format, and the rules that classify the keys never change.

The specs are the best place to start an extractor: [RFC 8259](https://datatracker.ietf.org/doc/html/rfc8259) for JSON, the [WHATWG URL Standard](https://url.spec.whatwg.org/#application/x-www-form-urlencoded) for query strings and form bodies, [RFC 9110](https://datatracker.ietf.org/doc/html/rfc9110) for headers, [RFC 6265](https://datatracker.ietf.org/doc/html/rfc6265) for cookies, [RFC 7578](https://datatracker.ietf.org/doc/html/rfc7578) for multipart uploads, [RFC 3986](https://datatracker.ietf.org/doc/html/rfc3986) for the `user:password@host` part of a URL, the [GraphQL spec](https://spec.graphql.org/) for arguments and [RFC 4514](https://datatracker.ietf.org/doc/html/rfc4514) for LDAP names. For the key words themselves, borrow vocabularies other people maintain: the [Rails default filter list](https://guides.rubyonrails.org/configuring.html), the [OpenID Connect standard claims](https://openid.net/specs/openid-connect-core-1_0.html#StandardClaims) like `given_name`, `birthdate` and `phone_number`, the SCIM user schema in [RFC 7643](https://datatracker.ietf.org/doc/html/rfc7643), and the [IANA registry of HTTP field names](https://www.iana.org/assignments/http-fields/http-fields.xhtml).

## Where the key isn't enough

The same word can mean different things in different applications. Two words show it best:

- **`name`.** Almost every object in an API has one: `fileName`, `hostName`, `typeName`. Spring Boot's `/actuator/env` returns objects like `{"name": "systemEnvironment"}`. To get the best results, look at the value too, and only mask one that looks like a name: capitalized words with no digits. So `"name": "Jan Novak"` is masked and `"name": "systemEnvironment"` isn't.
- **`key`.** `apiKey` is a secret, but `partitionKey`, `cacheKey` and `routingKey` aren't. Translation files are full of entries like `{"key": "invalidPasswordMessage", "value": "Invalid password."}`. So under a bare `key`, the value only counts if it doesn't look like an identifier built from English words. The trap is that real secrets can read like English words too. What really separates identifiers is how they join their words: with dots, underscores or camelCase. A secret usually has none of those.

**Keys that describe a secret.** `sessionTimeout`, `hashAlgorithm` and `passwordMinLength` all contain a secret word, but their values are `1800`, `SHA-256` and `12`. When the last word of a key names a property, like timeout, algorithm or length, the value describes the secret instead of being one. In that case, there's nothing to mask.

**Values that are never sensitive.** Keys like `lastLogin` or `sessionExpires` contain sensitive words, but they hold timestamps. A timestamp identifies nobody, and masking it destroys the order of events a pentester is trying to read.

## Where structural position stops working

**The key can mislead.** `"csrfHeaderName": "X-CSRFTOKEN"` contains csrf, but the value is just the name of a header. In `/assets/index-CZQtfejN.js`, "asset" reads as a business record, so the build hash after it gets masked as an ID.

**Whole words cut both ways.** Matching whole words is why `author` never matches "auth". It's also why `"author": "Jan Novak"` isn't masked.

**Some values have no key.** A name in running text, like "call Jan at 776 123 456", sits under no key at all. Neither does a value under a minified key like `f1` or a generic one like `data`. Those need a signal that reads meaning.

## What structural position adds

Here are the first three layers on the public HTTP corpus.

| Layers | Values found | Precision |
| --- | --- | --- |
| Structural position only | 41.5% | 33.3% |
| Patterns + intrinsic form | 93.3% | 74.5% |
| Patterns + intrinsic form + structural position | 94.8% | 52.9% |

On the corpus, structural position adds 28 values. The number is small because most of the corpus' sensitive values are tokens and keys that the first two layers already find. What it adds is a different kind of value: names, usernames, passwords and street addresses, which have no format and aren't random. The price is precision, which falls from 74.5% to 52.9%, and 1,065 of the 1,610 strings masked by mistake come from this layer. In my sandbox, the most common keys behind them were `key`, `name` and `assetsId`, the cases from the sections above. That's the trade-off: the layer that finds values with no form also over-masks the most.

## What's next

Patterns know published formats. Intrinsic form knows whether a value is valid, encoded or random. Structural position knows what a value is called. None of them can read "call Jan at 776 123 456" and see that Jan is a person.

The next post is about the fourth signal, semantic meaning: models that recognize names, companies and places from the words around them.
