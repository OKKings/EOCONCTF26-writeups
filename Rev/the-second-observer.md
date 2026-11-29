# The Second Observer

**CTF:** EyesOpenCTF26 ("The Convergence")
**Category:** Reverse Engineering
**Points:** 200
**Status:** Solved

## Challenge

Set at "The Convergence" rather than Douala "merely looking at a message could change it... Eleven builds renewed its false delivery schedule while people entered without a trace." My read of the phrasing was a fairly direct nod to the **observer effect**, the idea that a program can detect when it's being watched (traced/debugged) and change its behavior in response, the classic anti-debugging/anti-analysis trope.

## What I found

`strings` turned up `System diagnostics: all services operational.` and `Usage: %s <hex_token>`the binary expects a single CLI argument. I ran `capa` against it and it flagged **RC4** (`encrypt data using RC4 PRGA`)  but when I actually read the disassembly of `main` myself, I found this to be a **false positive** from capa's heuristics; the real mechanism turned out to be considerably simpler than an RC4 keystream.

`main` parses its CLI argument with `strtoul(..., base=16)` and treats the result as a **plain integer** not hex-decoded raw bytes comparing it directly against a magic constant `0xdeadc0de`. If the comparison succeeds, it calls into a function that:

- XOR-decodes 64 bytes sitting at `0x2040`, using a 3-byte repeating key stored at `0x2020`.
- Computes `i % 3` via the classic compiler optimization trick of multiplying by the magic constant `0xAAAAAAAAAAAAAAAB` and shifting a recognizable disassembly pattern that replaces an actual division/modulo instruction, and one I made a point of learning to recognize on sight after running into it here, since it can otherwise look mysterious in a raw instruction listing.
- `putchar`s the decoded bytes out one at a time.

## The actual vulnerability

I think this has the same underlying shape as [The Choir Seed](the-choir-seed.md): the runtime "unlock" check (matching the magic value `0xdeadc0de`) and the whole anti-debugging-flavored framing turn out to be irrelevant to actually recovering the flag. Both the XOR key (`f1 e2 d3`) and the ciphertext (27 meaningful bytes before a null terminator) are sitting as static data embedded directly in the binary. My conclusion was that there's no need to satisfy the runtime check, supply the "correct" magic argument, or even run the program at all the data needed to recover the flag can be read and decoded entirely offline.

## Exploit

```python
key = bytes.fromhex("f1e2d3")
enc = bytes.fromhex("b4ad908a86a19884a7ae8ab28380bc83bde68991bd9a95b4c492ae")

dec = bytes([b ^ key[i % 3] for i, b in enumerate(enc)])
print(dec.decode())
```

<details>
<summary>🚩 Flag (click to reveal)</summary>

```
EOC{drift_harbor_5xsnkwg5p}
```
</details>

## What I'd take from this

- Automated capability detection (`capa` flagging RC4) is a lead worth investigating, not a conclusion I should trust outright. Once I actually read the disassembly, the real mechanism was a far simpler repeating-key XOR with a compiler-optimized modulo trick, not genuine RC4 keystream generation the heuristic had pattern-matched something superficially RC4-shaped without it actually being RC4.
- I now recognize the `i % 3` via `0xAAAAAAAAAAAAAAAB` multiply-and-shift pattern on sight it's a standard compiler trick for implementing modulo-by-a-small-constant without an actual division instruction, and seeing it in disassembly is a strong signal of a repeating-key cipher with that period, not some more exotic operation.
- Once again in this CTF, I found that the "hard" runtime gate (a magic-value check, anti-debugging flavor text) was entirely bypassable because the actual secret data was static readable and decodable without ever running the binary or satisfying its intended unlock condition. That's a pattern I started looking for by default after a couple of these.


**Thank you for reading, hope you learned something,** 
**Please if yo have any suggestions or ideas or anything to add, drop it in the comments, I will be glad to here your pov and learn too.**
**Happy hacking!**