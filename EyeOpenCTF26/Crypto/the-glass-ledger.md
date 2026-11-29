# The Glass Ledger

**CTF:** EyesOpenCTF26 ("The Convergence")
**Category:** Crypto
**Points:** 400
**Status:**  Unsolved — structure fully recovered, exact letters not recoverable with the tools/time available

## Challenge

"A Directorate ledger: forty-one years of maintenance, its protected section intact... I want the destination of the money, not the label it was filed under." The challenge supplied `output_crypto_artifact.png`, a 1424×270, 8-bit grayscale PNG.

## What I found

Rendering the raw file produces a vertical-striped, noisy image with faintly legible text bleeding through and on research, this is a  classic **"ECB penguin"** effect, named after the famous demonstration of encrypting a bitmap image under AES in ECB mode and still being able to make out the original shape, because identical plaintext blocks always encrypt to identical ciphertext blocks.

I wrote a PNG parser (manual zlib inflate + scanline unfiltering,  after earlier transcription errors elsewhere in this CTF cost real time) and measured the pixel data directly by decoding it's base64 and rendering the photo through `feh`. The background repeats in an exact **16-byte period** , precisely the AES block size. This is AES-ECB, a uniform background (identical plaintext blocks) produces identical, repeating ciphertext blocks, while the blocks containing actual message content stand out as non-repeating "noise" against that pattern.

### Ruling out my theories 

- **Repeating-key XOR:** I derived a candidate key from the dominant background block and XOR-decoded the whole image with it. Only the exact block the key was derived from came out flat every other block stayed noisy. A real XOR cipher with the correct key would have cleanly decoded the *entire* image, not just one block; this result was an actual useful evidence that the cipher has genuine diffusion (i.e. it behaves like a real block cipher, not a simple repeating-XOR scheme).
- **Dictionary attack on the AES key:** built roughly twenty candidate keys out of every proper noun and phrase appearing in this CTF's fictional universe (`Black Reef Relay`, `Assa Abene`, `EyesOpen Protocol`, `Harborwatch`, `Douala`, `Deido`, etc.), tried both as raw UTF-8 (padded/truncated to 16 bytes) and as MD5/SHA-256 hashes, and brute-forced all 256 possible single-byte background-plaintext values against each candidate key. No match against the known repeating ciphertext block. (I was losing it at this point hahaha...)

### Recovering the message's structure (without the key)

Built a block-equality silhouette: for every row, flag each 16-byte block that differs from that row's most common ("background") block. This collapsed the image down to an **11-distinct-row bitmap** gave me a hint the original plaintext message was rendered at a low native pixel resolution and then scaled up before encryption (each real pixel row repeats roughly 10× vertically in the ciphertext).

Scanned column-by-column for the signature of an underscore glyph (only the very bottom row of a block lit, nothing above it in that column) and found two clean word-boundary underscores, confirming the same `EOC{word1_word2_word3}` three-segment flag shape seen throughout this CTF:

- Segment 1 (`EOC{` + word1): ~34 blocks wide
- Segment 2 (word2): ~15 blocks wide (the shortest segment)
- Segment 3 (word3 + `}`): ~40 blocks wide (the longest, consistent with the random alphanumeric suffix pattern seen on every other solved flag in this CTF)

## Why this stayed unsolved

Reading individual letters out of an 11-row-tall, ~89-column-wide block-quantized bitmap, without knowing the exact font the challenge author rendered the plaintext in, runs me into a**information-theoretic ceiling that**: ECB only ever leaks *block equality* whether two blocks are the same and not the actual bytes inside a block that doesn't repeat anywhere else. No amount of contrast enhancement, cropping, or zooming on either the monochrome silhouette or the original grayscale render resolved individual glyph shapes beyond ambiguous blocky outlines. Any specific letter guessed at that point would be unverifiable speculation dressed up as a decode, not a real recovery.

## What would be needed to finish this

- **I think the exact bitmap font (or font family) used to render the plaintext before encryption** with that in hand, the 11-row block signatures could be pattern-matched directly against known glyph shapes, turning the silhouette into actual text.
- **Or: the real AES key.** The dictionary attack covered the obvious in-universe story terms, but not an exhaustive search  a wider key-space search, or finding the key via some other route entirely (a leaked config, a related challenge's artifact, etc.), might succeed where the dictionary attack didn't.

## Lessons / what to try next time

- **Verify the suspected primitive by direct measurement, not by eye.** The visual "ECB penguin" look was a strong hint, but writing an actual PNG decoder and measuring the literal 16-byte repeat period is what turned "this looks like ECB" into a confirmed fact worth building the rest of the analysis on.
- **Ruling out the simpler alternative (repeating-key XOR) before committing time to the harder one (AES-ECB) was the right order of operations for me** it would have been easy to assume AES from the visual pattern alone and skip straight to a (much more time-expensive) key-recovery attempt, without first confirming the cipher actually has real diffusion.
- **Block-equality analysis can fully recover message *shape* (word count, relative lengths, word boundaries) without ever recovering the actual text**  useful as a sanity check against the expected flag format, but not a substitute for actually breaking the encryption or finding the key.

Thank you for reading, hope you learned something, 
Please if yo have any suggestions or ideas or anything to add, drop it in the comments, I will be glad to here your pov and learn too.
Happy hacking!