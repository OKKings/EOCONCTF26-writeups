# Assa's Maze

**CTF:** EyesOpenCTF26 ("The Convergence")
**Category:** Reverse Engineering
**Points:** 400
**Status:** Solved
## Challenge

"Dr Assa Abene wrapped this tool in seven layers. Two thirds down she stopped renaming her variables, and one of them is still called papa. It keeps how the Watcher mandate passes on, and what ends it... Recover it as Assa recorded it, not as the Protocol says." Another "many layers" framing  a recurring motif across this CTF's Rev challenges (see [The Choir Seed](the-choir-seed.md)) this time with a specific planted landmark a leftover variable supposedly still named `papa`.

## What I found

`strings` on the stripped, PIE ELF binary turned up `Activated.`, `Invalid key.`, and `License key: `classic crackme/license-check flavor. Running `capa` here was the pivotal move for me: unlike The Choir Seed, it came back with a concrete, specific, verifiable finding **real XTEA encryption** (`encrypt data using XTEA`, filed under `data-manipulation/encryption/xtea`), not a vague heuristic guess.

I tried a direct `grep -i papa` against the binary's strings and found nothing the planted "leftover variable" clue didn't correspond to an actual surviving symbol name in this stripped binary. My guess is it was either pure narrative flavor, or referred to something not visible via static string extraction. Either way, it wasn't a useful lead for me, and the real path forward came from the `capa` result instead.

Disassembling `main` showed a complete, legitimate, **textbook XTEA implementation** I verified it instruction-by-instruction against the published algorithm (the characteristic `<<4` / `>>5` / xor / add pattern, the delta constant `0x9E3779B9`, 32 rounds, and the `sum & 3` / `(sum >> 11) & 3` key-indexing scheme), because I wanted to be sure before I trusted it. The program's flow:

1. Reads up to 128 bytes of user input via `fgets`, strips the trailing newline.
2. Zero-pads the input into a 64-byte buffer.
3. Encrypts all 8 blocks of that buffer with a hardcoded 128-bit key except the "128-bit" key turns out to be only **two unique 32-bit values, each repeated twice**: `[0xc3a1794e, 0x3b7df628, 0xc3a1794e, 0x3b7df628]`.
4. `memcmp`s the resulting ciphertext against a static 64-byte reference value embedded at `0x2040`.

## The actual vulnerability

XTEA itself is implemented correctly here there's no flaw in the cipher's logic, and no shortcut through the algorithm. I think the vulnerability is purely in **key management** ie the key is **hardcoded directly in the binary**, and the value it's being compared against is a **static reference ciphertext**, also embedded in the binary. Since XTEA is a symmetric cipher and I had the exact key the program itself uses, my reasoning was that there's no need to brute-force or guess the "correct" license input at all  I could simply **decrypt the reference ciphertext directly**, using the program's own key, and read off the plaintext it was generated from in the first place.

## Exploit

```python
import struct

def xtea_decrypt_block(v0, v1, key, rounds=32):
    delta = 0x9E3779B9
    mask = 0xFFFFFFFF
    s = (delta * rounds) & mask
    for _ in range(rounds):
        v1 = (v1 - (((v0 << 4 ^ v0 >> 5) + v0) ^ (s + key[(s >> 11) & 3]))) & mask
        s = (s - delta) & mask
        v0 = (v0 - (((v1 << 4 ^ v1 >> 5) + v1) ^ (s + key[s & 3]))) & mask
    return v0, v1

key = [0xc3a1794e, 0x3b7df628, 0xc3a1794e, 0x3b7df628]
ct = bytes([
    0xe6,0x76,0x5b,0xc5,0xe5,0x00,0x85,0x50,0x92,0xf4,0x45,0x3b,0xc8,0x85,0xce,0xf0,
    0x9c,0x5a,0x24,0x89,0xa2,0x60,0x44,0xce,0x36,0x9a,0xc6,0x88,0x73,0x0e,0xd9,0xc8,
    0x37,0x36,0x89,0x6c,0x98,0x58,0x99,0xc8,0x37,0x36,0x89,0x6c,0x98,0x58,0x99,0xc8,
    0x37,0x36,0x89,0x6c,0x98,0x58,0x99,0xc8,0x37,0x36,0x89,0x6c,0x98,0x58,0x99,0xc8,
])

plaintext = b''
for i in range(0, len(ct), 8):
    v0, v1 = struct.unpack('<II', ct[i:i + 8])
    d0, d1 = xtea_decrypt_block(v0, v1, key)
    plaintext += struct.pack('<II', d0, d1)

print(plaintext.rstrip(b'\x00').decode())
```

The trailing decrypted bytes came out as clean `\x00` padding, which I took as a good internal consistency check it confirmed the original input really was zero-padded to exactly 64 bytes, exactly as the disassembly suggested, and that the flag sits at the start of the buffer, null-terminated.

<details>
<summary>🚩 Flag (click to reveal)</summary>

```
EOC{lantern_maple_zvgkpc779}
```
</details>

## What I'd take from this

- This is the one Rev challenge in the set where the cryptography itself was genuine and correctly implemented the flaw was purely in key management (a real, properly-implemented cipher compared against a static reference value, using a weak and fully recoverable hardcoded key). I think that's a meaningfully different failure mode from The Choir Seed and The Second Observer, where the "crypto" framing was itself mostly decoration.
- A symmetric cipher with a known key never needs to be attacked by brute force or guessing if I can read the key straight out of the binary, decrypting the stored reference value directly is faster and more certain than trying inputs against the program and hoping for a match.
- A planted narrative landmark (the `papa` variable) isn't guaranteed to correspond to anything real and my actual solving path here came entirely from `capa`'s capability detection, not from chasing the specific clue the flavor text pointed at. I believe that's worth remembering before I spend too much time hunting for a planted detail that may just be flavor.


**Thank you for reading, hope you learned something,** 
**Please if yo have any suggestions or ideas or anything to add, drop it in the comments, I will be glad to here your pov and learn too.**
**Happy hacking!**