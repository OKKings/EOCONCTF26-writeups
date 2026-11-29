# The Root Key

**CTF:** EyesOpenCTF26 ("The Convergence")
**Category:** Crypto
**Points:** 600
**Status:**  Solved
## Challenge

The brief described a recovered "handshake chamber capture" whose "case label carries the date written twice, the second pass pressed hard enough to score the plastic" an "Anchor" that "has opened under an unknown authority." Dense flavor text, but the workbench underneath it was concrete: two files.

- `output_crypto_artifact.txt` an RSA public key (`n`, `e`) and a ciphertext `c`.
- `oracle.py` — a script that decrypts a submitted ciphertext and reports only whether the result is PKCS#1 v1.5 conforming (`VALID`/`INVALID`), i.e. whether the decrypted bytes start with `00 02`.

The combination of public key, ciphertext, conformance oracle is the exact shape of a **Bleichenbacher attack**, the 1998 adaptive-chosen-ciphertext attack that broke early SSL/TLS using nothing but a padding valid/invalid oracle.

## What I assumed I'd have to do

A genuine Bleichenbacher attack doesn't really need the private key, you repeatedly query the oracle with crafted ciphertexts, use the valid/invalid answers to narrow the range the plaintext must sit in, and after enough queries (often thousands) the range collapses to the exact plaintext. Slow, mathematically intricate, and exactly the kind of "real cryptographic attack" I expected a 600-point challenge to demand.

## What I actually found

`oracle.py` is handed to the players as a plain, readable file in the sandbox. I read it instead of just running it as a black box, and the private exponent and modulus were sitting directly in the source as literal integers:

```python
N = 612020980234540760781651578438790383427756882620166910330166369004613395116229795602946218881368790769696732788271505189368512714378216225958117950914005847054086074360986419810862371042831625482787452257817099398604519201580850748424820653585505148716145451346803259769557539657194214812410925865659815189
D = 53410006443007903522262231602987226146121579241795025867087607218030812986377970764483121132310183942645017682163681883967153436491498421672067137596509952329983991074587911865688543559233862976517130291443196403660446438528910291543737109727199319154602238138763132175059534693302901745765862222478325629273
K = 128
```

That's the entire private key, in cleartext. I didn't need the oracle at all, I could decrypt `c` directly with `m = c^D mod N`. I verified this wasn't a fluke by round-tripping a small test plaintext through `pow(m, e, N)` then `pow(c, D, N)` and checking they matched.

Looking back at the brief's own phrasing "the second pass pressed hard enough to score the plastic," a private value written somewhere it shouldn't be  I think that's a fairly on-the-nose description of exactly this of a key accidentally left sitting in a file I already had read access to.

## How I solved it

The numbers here run 300+ digits I'd already learned from a mistake on a different challenge in this CTF that hand-transcribing values like this from a screenshot silently corrupts them. A misread digit doesn't crash anything, it just produces a plausible-looking but wrong plaintext. So I parsed them directly out of the files instead:

```python
import re

with open('output_crypto_artifact.txt') as f:
    data = f.read()

def get(name):
    m = re.search(rf'{name}\s*=\s*(\d+)', data)
    return int(m.group(1))

n = get('n'); e = get('e'); c = get('c')
k = 128

with open('oracle.py') as f:
    odata = f.read()

D = int(re.search(r'D\s*=\s*(\d+)', odata).group(1))
N = int(re.search(r'N\s*=\s*(\d+)', odata).group(1))

assert n == N   # sanity check: both files describe the same key

m = pow(c, D, N)
b = m.to_bytes(k, 'big')
# b now looks like: 00 02 <random non-zero padding> 00 <message>
idx = b.find(b'\x00', 2)
msg = b[idx + 1:]
print(msg.decode())
```

Running this against the real file contents gave me a correctly-structured PKCS#1 v1.5 block `00 02` header, random non-zero padding, a `00` separator, then the message. Exactly what I'd expect from a legitimate RSA encryption of a short plaintext under that scheme.

<details>
<summary>🚩 Flag (click to reveal)</summary>

```
EOC{granite_quartz_ktyxv5qhx}
```
</details>

## What I'd take from this

- The intimidating, named attack can be a decoy. The oracle script's interface was a strong nudge toward "go implement Bleichenbacher," but the actual vulnerability was a leaked secret sitting in plain sight, not a weakness requiring thousands of adaptive queries.
- Any file handed to me in a crypto challenge is worth reading in full, not just querying as a black box. The oracle's job was to look like infrastructure I interact with  but it was also just a text file, and reading it directly skipped the intended attack entirely.
- I never hand-transcribe large numeric values from a screenshot anymore. Parsing them out of the source programmatically is cheap insurance against a single misread digit silently ruining the result. A single misread digit in a multi-hundred-digit RSA value fails silently (wrong plaintext, not a crash), which makes it a much worse bug to debug than one that errors out loudly.

**Thank you for reading, hope you learned something,** 
**Please if yo have any suggestions or ideas or anything to add, drop it in the comments, I will be glad to here your pov and learn too.**
**Happy hacking!**