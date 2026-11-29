# forensics01 — The First Photograph

**CTF:** EyesOpenCTF26 ("The Convergence")
**Category:** Forensics (file format corruption + steganography + metadata)
**Points:** 100
**Status:** Solved

## Challenge

I was given a single file, `Samuel_Photo.png`. Despite the extension, every basic tool I threw at it  `file`, `exiftool`, `binwalk` either choked or reported it as unrecognized. My job was to recover it, find the planted decoy, and get to the real flag, which turned out to be split across two completely different hiding techniques layered in the same file.

## What I found

### A broken header

Every valid PNG has to start with a fixed 8-byte magic number: `89 50 4E 47 0D 0A 1A 0A` (bytes 2–4 spell `PNG` in ASCII). When every tool refused to parse this file, my first move was to hex-dump the start and compare it byte-for-byte against that known-good signature, rather than assuming the file was genuinely corrupted. Sure enough, bytes 2–4 had been tampered with a classic "header stomping" trick meant to hide data from automated triage tools while leaving the real chunk data completely intact underneath.

I patched it:

```bash
cp Samuel_Photo.png Samuel_Photo_fixed.png
printf '\x50\x4e\x47' | dd of=Samuel_Photo_fixed.png bs=1 seek=1 count=3 conv=notrunc
```

### Two more things, once the file was readable

With a valid PNG in hand, my rule for any forensics file is to run two passes, a metadata pass and a pixel-level pass  because I've learned authors often hide more than one thing, and I shouldn't assume the first flag-shaped string I find is the whole story.

```bash
exiftool -a -u -g1 -ee Samuel_Photo_fixed.png
pngcheck -v Samuel_Photo_fixed.png
strings -n 6 Samuel_Photo_fixed.png | grep -i eoc
```

I found a decoy sitting in the PNG's `tEXt` chunk (`Software` keyword): `EOCON{F4ke_Fl4g_hahaha}`. The "hahaha" was enough of a tell on its own that I didn't take this one seriously.

I also found Fragment 1 of what I was confident was the real flag, in an XMP field (`Iptc4xmpCore:Location`), Base64-encoded:

```bash
echo "RU9DT057M3hpZl9kYXRhXzRuZF8=" | base64 -d
# EOCON{3xif_data_4nd_
```

My first thought was that I'd made a decode mistake, since it was missing a closing brace  but trying several padding variants all gave me the exact same truncated result, which convinced me this was intentional a deliberate partial fragment, meaning a second half had to be hiding somewhere else.

I ran the fixed PNG through an external steganography tool (aperisolve) to check for LSB-encoded data in the pixel planes, and that surfaced a hidden image layer with text in it. OCR on that layer (`tesseract recovered_layer.png stdout`) gave me: `Part2: m4gic_numb3r_1s_m4tt3r}`.

Putting the two fragments together:

```
EOCON{3xif_data_4nd_  +  m4gic_numb3r_1s_m4tt3r}
```

<details>
<summary>🚩 Flag (click to reveal)</summary>

```
EOCON{3xif_data_4nd_m4gic_numb3r_1s_m4tt3r}
```
</details>

## What I'd take from this

- When every tool refuses to open a file with a well-known magic number, I check the raw bytes against the real signature before assuming genuine corruption a 2–3 byte stomp on the header is trivially fixable once I see it.
- I don't stop at the first flag-shaped string. The obviously-joking decoy and the suspiciously truncated real fragment were both strong enough signals on their own that I kept looking rather than submitting either one.
- Combining metadata forensics with pixel-level steganography in the same file, each holding half the flag, is a technique I'll be watching for in future challenges generally  it's an effective way to force use of more than one toolset.

**Thank you for reading, hope you learned something,** 
**Please if yo have any suggestions or ideas or anything to add, drop it in the comments, I will be glad to here your pov and learn too.**
**Happy hacking!**