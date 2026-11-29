# The Impossible Street

**CTF:** EyesOpenCTF26 ("The Convergence")
**Category:** Cloud
**Points:** 400
**Status:** Solved

## Challenge

> **Location:** Deido Monument — A monument in the Deido district. Its foundations do not match the plans on file.
>
> **Context:** In Douala, a warning display names a street that never existed. Dr Assa Abene of the EyesOpen Protocol needs you to authenticate the Reality Fragment recovered with its records. It may be the first trace of the EyesOpen Codex.
>
> **Objective:** Authenticate the Reality Fragment with EyesOpen Protocol records so there is no guessing which gates to close.

The entry point was a single downloadable file: `eyesopenprotocol-continuityscp-restrictidentityandfragmentauth.json`, an AWS Service Control Policy (SCP) document.

## What I found

I opened the JSON expecting a normal IAM/SCP document, and on the surface that's exactly what it was, two policy statements, a region-restriction `Deny` and a catch-all `Allow`, syntactically valid and plausible-looking. My first instinct with any cloud/IAM file like this is to go field by field and ask "does this match the real schema?", because that's usually where something's been smuggled in.

It didn't take long to spot it. The `Sid` (statement ID) on the first statement wasn't a normal short label  compare it to the second statement's clean `"AllowAllInApprovedRegions"` it was a long, base64-shaped string instead:

```
"Sid": "UlU5RGUyWmhiR052Ymw5d1pXSmliR1ZmY1dOb1pYRndjWDA9"
```

Real AWS `Sid` values are short, human-readable identifiers. A 48-character base64 blob sitting in that field was a clear tell that something had been smuggled into an otherwise legitimate-looking document and it lined up nicely with the challenge's own hint: "its foundations do not match the plans on file."

## How I got the flag

I decoded it, and the result was *still* base64  not garbage, which told me I wasn't done:

```python
import base64
s = "UlU5RGUyWmhiR052Ymw5d1pXSmliR1ZmY1dOb1pYRndjWDA9"
base64.b64decode(s)
# -> b'RU9De2ZhbGNvbl9wZWJibGVfcWNoZXFwcX0='
base64.b64decode(b'RU9De2ZhbGNvbl9wZWJibGVfcWNoZXFwcX0=')
# -> b'EOC{falcon_pebble_qcheqpq}'
```

So it was double base64-encoded. One line does the whole thing:

```bash
echo "UlU5RGUyWmhiR052Ymw5d1pXSmliR1ZmY1dOb1pYRndjWDA9" | base64 -d | base64 -d
```

<details>
<summary>🚩 Flag (click to reveal)</summary>

```
EOC{falcon_pebble_qcheqpq}
```
</details>

## Why this worked, as I understood it

My read is that this challenge banks entirely on how easy it is to skim past a well-formed, convincing cloud IAM document without actually scrutinizing every field for length or format anomalies. A single layer of base64 is usually recognizable on sight but a second layer just makes the string *look* like slightly longer base64, and you only catch it if you actually try decoding and notice the output is still base64-shaped rather than readable text or garbage.

## What I'd take from this

- In cloud/IAM-flavored challenges, I've learned to check every string field against what the real schema expects. Fields that act as identifiers such as; `Sid`, ARNs, tags  are exactly the kind of place where something extra gets hidden, because they're free-text in practice even though they're "supposed to" be short labels.
- If a decoded value still looks like base64 (padding characters, base64-only alphabet), that's my signal to decode it again before assuming it's garbage or that I misread something.

Thank you for reading, hope you learned something.
Please if yo have any suggestions or ideas or anything to add, drop it in the comments, I will be glad to here your pov and learn too.
Happy hacking!