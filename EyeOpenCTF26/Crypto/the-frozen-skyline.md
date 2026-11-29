# The Frozen Skyline

**CTF:** EyesOpenCTF26 ("The Convergence")
**Category:** Crypto
**Points:** 200
**Status:**  Unsolved — same blocker as its companion challenge, The Glass Ledger.

## Challenge

"Douala-7's intercepted still after an overlap under a minute; its camera always leans three degrees to the left... establish whether you are looking at one city recorded badly, or several cities standing in the same place at the same time." The file was `douala7_leftlean_still.png`, 1680×270, 8-bit grayscale visually and structurally almost identical to [The Glass Ledger](the-glass-ledger.md)'s artifact, just wider, which made me treat the two as connected from the start.

## What I found

The "one city vs. several cities" framing read to me like a prompt about **keystream/nonce reuse**  the classic "two-time pad" scenario, where XORing two ciphertexts encrypted under the same key and nonce cancels the key entirely and leaks `plaintext1 XOR plaintext2`. That was my first guess, and I tested it directly rather than assuming it:

- I computed the match rate between the image and itself shifted by every integer divisor of the width (16, 48, 80, 112, 240, 336, 560 pixels), looking for a tiling period that would indicate several overlaid or repeated sub-images. Every period came back in the same narrow 73–77% match range nothing stood out as a genuine repeating structure, which convinced me "one single wide image" was more likely than "several overlapping images."

I then applied the exact same block-equality silhouette technique I'd built for [[EyeOpenCTF26/Crypto/the-glass-ledger|the-glass-ledger]] (16-byte AES-ECB block period, same style of bitmap-font rendering), and it produced a clean, single, non-overlapping line of text further supporting "one message, recorded badly" over the "several cities" reading. That settled the ambiguity for me.

Underscore detection (the same bottom-row-only lit signature I used on the companion challenge) found two clean word boundaries, confirming the same `EOC{word1_word2_word3}` structure, out of 105 total 16-byte blocks:

- Segment 1 (`EOC{` + word1): columns 5–38 (width 34)
- Segment 2 (word2): columns 42–56 (width 15)
- Segment 3 (word3 + `}`): columns 60–99 (width 40, the longest segment again)

## Why I think this stayed unsolved

This runs into the identical limitation I hit on The Glass Ledger: this challenge uses the same AES-ECB block-leak mechanism, the same 16-pixel block quantization ceiling, and the same fundamental inability to resolve individual letterforms purely from block-equality data. I tried a high-zoom, high-contrast pass on the actual grayscale render (not just the binarized silhouette mask) as a last resort here too, and it also failed to produce anything legible beyond the already-known segment shapes.

Given this challenge was worth fewer points than its companion and shared the exact same blocker, I made the call to park both of them together rather than keep spending time against what was clearly the same hard resolution limit on two separate artifacts.

## What would be needed to finish this

The same two things that would unblock The Glass Ledger: either the original bitmap font the challenge author used to render the plaintext before encryption, or the actual AES key. Since the two challenges look like they may share infrastructure (near-identical artifact structure, same rendering approach, same companion-naming pattern), **the key list I built for The Glass Ledger's dictionary attack is worth trying against this image's ciphertext too** I identified that cross-check as the natural next step but never actually got around to running it.

## What I'd take from this

- When two challenges in the same CTF produce visually and structurally near-identical artifacts, I'd now treat them as potentially sharing a key or infrastructure rather than two fully independent problems a successful key recovery on one may directly solve the other.
- I resolved the "one city vs. several cities" ambiguity in the flavor text by testing the two concrete hypotheses it implied (tiling/overlay vs. single image) with actual measurements (shift-and-compare match rates) rather than guessing from the prose alone a pattern I'd reuse for any flavor text phrased as a riddle between two possibilities.
