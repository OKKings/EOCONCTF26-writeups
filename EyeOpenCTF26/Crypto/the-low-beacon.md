# The Low Beacon

**CTF:** EyesOpenCTF26 ("The Convergence")
**Category:** Crypto
**Points:** 400
**Status:** Solved

## Challenge

A relay station "officially dead eleven years" suddenly transmits again, signed in-fiction by the missing EyesOpen Protocol founder. The challenge file, `douala_gate_emergency.txt`, contained an RSA public key and ciphertext with a comment in the file itself practically narrating what I was supposed to try:

```
// Cipher: RSA (textbook, small primes — factorise n to recover d)
// n = p * q  where p and q are ~335-bit primes
// Recover: d = modinv(e, (p-1)*(q-1))  →  flag = pow(c, d, n).to_bytes(...).decode()

N: 2310416023713837921786224518890360287444083585765412059314411839594357279316280965916024451509316310223851147118551828569917159208864429923205911386185297554368317190138240330868763134955760921669450221
E: 3
C: 388881970200209976747272799978159369436522459824909692398954002930123211203707199018895548354607247455593948542711685644853044450329608202395109098854072473927001791647034640919027656998760515758697317
```

## What the comment wanted me to try

Factor the ~670-bit modulus (two ~335-bit primes) to recover the private exponent. My first reaction was that for a general modulus of that size, with no special mathematical weakness, that's computationally infeasible inside the CTF timeframe and I didn't find one here either. I became suspicious of the comment itself because it reads like a dead end dressed up as a hint.

## What I actually found

The real flaw, I think, is sitting in the two most innocuous-looking lines of the file: `E: 3`, combined with **textbook (unpadded) RSA**. Encryption here is nothing more than `C = M^E mod N` no OAEP, no PKCS#1 padding, nothing to inflate the plaintext before exponentiation.

My reasoning from there: the modulus only does any work if `M^E` actually exceeds it that's the entire mechanism of modular reduction. We know CTF flag strings are short; converted to an integer, it's tiny next to a 670-bit modulus. With `E = 3`, `M^3` can very plausibly stay **smaller than `N` outright**. When that happens, the `mod N` step never triggers at all `C` isn't really a modular residue, it's just the literal integer `M^3`, and recovering `M` is nothing more than taking an exact integer cube root.

This is the textbook low-public-exponent attack (a Håstad-style case): small `e` plus no padding plus a short message breaks RSA regardless of how large or well-chosen the modulus is. Once I made that connection, I was fairly confident I'd found the real path.

## Solving it

I knew going in that a naive `C ** (1/3)` in Python goes through floating point, which only carries about 53 bits of precision  hopelessly short of what a 670-bit number needs, and worse, it silently returns a wrong value rather than erroring, which is exactly the kind of mistake that would waste my time without telling me it had. So I wrote an exact integer cube root via binary search instead, and made sure to verify the result actually cubes back to `C` exactly, not approximately:

```python
N = 2310416023713837921786224518890360287444083585765412059314411839594357279316280965916024451509316310223851147118551828569917159208864429923205911386185297554368317190138240330868763134955760921669450221
E = 3
C = 388881970200209976747272799978159369436522459824909692398954002930123211203707199018895548354607247455593948542711685644853044450329608202395109098854072473927001791647034640919027656998760515758697317

def icbrt(n):
    if n == 0:
        return 0
    lo, hi = 0, 1 << ((n.bit_length() // 3) + 2)
    while lo < hi:
        mid = (lo + hi + 1) // 2
        if mid ** 3 <= n:
            lo = mid
        else:
            hi = mid - 1
    return lo

m = icbrt(C)
assert m ** 3 == C   # proves no modular wraparound occurred — exact cube root
b = m.to_bytes((m.bit_length() + 7) // 8, 'big')
print(b.decode())
```

`m**3 == C` holding *exactly* (not just approximately) was the proof, to me, that there was never any modular reduction in the first place  confirming the whole "factor n" path the comment pointed at was a red herring from the start.

<details>
<summary>🚩 Flag (click to reveal)</summary>

```
EOC{mesa_kestrel_cqw2vrs9mz}
```
</details>

## What I'd take from this

- A huge, "secure-looking" modulus is irrelevant if the modular reduction never actually engages. Before committing to factoring a big `n`, I now always check whether `message^e` could plausibly stay below `n` for a short plaintext  especially with a small public exponent like `3` or `5`.
- I noticed the same misdirection pattern here as in [The Root Key](the-root-key.md): the file's own comments pointed at the hardest, most "textbook impressive" attack path (factor the modulus), while the actual exploitable mistake was a much simpler implementation error (no padding scheme) one level below the surface framing. That's twice in one CTF, which convinced me to treat an author's own inline hints with a healthy amount of suspicion going forward.
- Floating-point cube/nth roots silently lie on large integers. Any "take the Nth root" step on RSA-sized numbers needs an exact integer algorithm (binary search, Newton's method on integers, or a library built for it), with an explicit `==` check against the original value to confirm no precision was lost. I built that habit into my scripts after this one.

**Thank you for reading, hope you learned something,** 
**Please if yo have any suggestions or ideas or anything to add, drop it in the comments, I will be glad to here your pov and learn too.**
**Happy hacking!**
