# The Choir Seed

**CTF:** EyesOpenCTF26 ("The Convergence")
**Category:** Reverse Engineering
**Points:** 600
**Status:** Solved

## Challenge

"At Meridian's malware lab, eight different people speak from one sample; beneath an unregistered woman's name, the analyst wrote: I know her. Dr Assa Abene sends you after The Null Choir before Douala's histories collide. Reach the innermost payload and recover the stable voiceprint every layer shares." The framing is heavy and specific, my first read of it was that it strongly implied an **8-layer packer/crypter**: a Russian-doll binary where I'd have to individually peel back eight stages to reach a real payload underneath.

## What I found

The binary itself undercut its own story almost immediately, which made me suspicious from the start, a small (14 KB), stripped, PIE ELF with almost no library imports at all (`puts`, `fflush`), and exactly two visible strings`CHECKIN` and `Windows Security Health Service` (a fake, disguised process name, standard malware-flavor dressing). I ran `capa` against it for capability detection and got back **nothing**, no flagged crypto primitives, no packer signatures, nothing which on its own told me this was probably a crafted puzzle rather than real unpacking logic. 
My reasoning was a genuine 8-layer packer/crypter would almost certainly trip at least one of capa's heuristics somewhere along the chain, and this tripped none.

`main` wasn't auto-detected by the disassembler (it's referenced only indirectly, as a function-pointer argument passed into `__libc_start_main`, rather than being called directly). I had to force `radare2` to analyze it at its real address, and that revealed a short function making exactly **three calls**, not eight layers of anything:

1. `fcn.0000116f` — a 4-byte repeating-key XOR decoder: for byte index `i` of a 29-byte encoded blob at `0x2040`, XOR against `KEY[i & 3]`, where `KEY` is 4 bytes sitting at `0x2020`.
2. `fcn.00001149` — on the surface, a comparison of the decoded result against the literal string `"CHECKIN"` (reading like a license/authentication gate) but on closer inspection I realized it's a **dead stub**: it stores its arguments and returns, without ever actually acting on the comparison.
3. `fcn.00001158` — unconditionally returns `-1` no matter what it's given.

## The actual vulnerability

My conclusion was that the entire "eight voices"/"Null Choir" narrative is pure misdirection there is no multi-layer unpacking happening anywhere in this binary. The real mechanism is a single 4-byte XOR key (`b2 c9 d5 8e`) decoding one short embedded blob, full stop. The two functions shaped like a license/authentication gate the kind of thing that would normally make me think "I need to find the right CHECKIN value to unlock the real payload" never actually gate anything at all, they're decoys built purely to make the control flow *look* more defended than it is.

## Exploit

```python
key = bytes.fromhex("b2c9d58e")
enc = bytes.fromhex("f78696f5d8bcbbe7c2aca7d1daacb9e7ca96a1ba8abda0b8d5a1e0fbcf")

dec = bytes([b ^ key[i & 3] for i, b in enumerate(enc)])
print(dec.decode())
```

`i & 3` cycles `0, 1, 2, 3, 0, 1, 2, ...` — the same bit trick the binary itself used in its own disassembly (`and eax, 3`) to implement a repeating 4-byte key without an actual division instruction. I noticed XORing the ciphertext against the same key a second time simply undoes the original encoding, since XOR is its own inverse, which is what made the fix this short once I'd found the key.

<details>
<summary>🚩 Flag (click to reveal)</summary>

```
EOC{juniper_helix_t48tu6gh5u}
```
</details>

## What I'd take from this

- No part of an elaborate narrative framing has to correspond to anything real in the disassembly here, nothing about "eight layers" existed; there was exactly one decode operation and two functionally inert decoy functions dressed up to look like a gate. I believed the story a little too readily at first, and I think that's the actual trap this challenge was setting.
- A clean `capa` scan (zero capabilities flagged) turned out to be itself a data point, not a non-result on a binary this small, it told me whatever obfuscation exists is either too simple for capa's heuristics to register as notable, or that the real "difficulty" of the challenge is narrative misdirection rather than cryptographic or structural complexity.
- A function that compares input against a value but never branches on the result, or a function that always returns the same thing regardless of its arguments, is a strong tell that it's set dressing I'd now confirm that with a quick read of its actual instructions before assuming it's a real gate worth defeating.


**Thank you for reading, hope you learned something,** 
**Please if yo have any suggestions or ideas or anything to add, drop it in the comments, I will be glad to here your pov and learn too.**
**Happy hacking!**