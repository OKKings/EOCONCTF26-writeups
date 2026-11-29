# Assa's Burned Drive

**CTF:** EyesOpenCTF26 ("The Convergence")
**Category:** Forensics
**Points:** 400
**Status:** Solved

## Challenge

> **Context:** In Douala's burned storage room, a warped drive has a missing middle; the EyesOpen Protocol stakes a gate closure on its journal. Dr Assa Abene had timestamped every field note by hand to the minute, including entries no one would ever read. Recover her conclusion for the EyesOpen Codex before worlds collide.
>
> **Objective:** Recover Dr Assa Abene's conclusion for EyesOpen Codex from Douala's burned storage room.

The entry point was a disk-forensics workbench  the usual Sleuth Kit toolchain (`mmls`, `fsstat`, `fls`, `icat`) alongside `binwalk`, `strings`, `xxd` with one challenge file, `abene_journal_backup.img`.

## What I found

My habit on any "disk image" challenge is to check the actual file size before committing to the full forensics workflow, and that paid off immediately here: `ls -la` showed the image was only **512 bytes**. That's nowhere near enough to hold a real partition table or filesystem, and `mmls` confirmed it, nothing to find. That one check ruled out the entire Sleuth Kit pipeline (`fsstat`/`fls`/`icat`) before I'd wasted time on it. (Mind you, this were the hints the authors gave)

512 bytes is the size of exactly one disk sector  the size of a classic MBR/boot sector, for instance. So I read the brief's "warped drive has a missing middle" line as completely literal only one sector of the original drive had survived. Everything else was gone.

With the forensics-tool path closed off, I went straight to direct inspection using `xxd` on the whole file (trivial at 512 bytes), plus `strings` and `file` as a sanity check. Most of the dump was high-entropy noise, consistent with a damaged or encrypted sector, exactly what I'd expect if this really was a scorched remnant of a drive. But starting around offset `0x70`, I found a long run of **plain, readable ASCII hex digits**:

```
7d3666756462346e7d3666756462346e5f6b6c6168635f6574696e6172677b434f45
```

Random binary data doesn't naturally produce long runs of valid lowercase hex characters that's a pattern I've learned to recognize on sight by now, and it stood out immediately against the noise around it.

## How I got the flag

Decoding the hex straight to bytes gave me something that was clearly *close* to a flag, but backwards and with some extra junk:

```python
bytes.fromhex("7d3666756462346e7d3666756462346e5f6b6c6168635f6574696e6172677b434f45")
# -> b'}6fudb4n}6fudb4n_klahc_etinarg{COE'
```

That string starts with `}` and ends in `E`/`C`/`O` which is exactly what I'd expect from a normal `EOC{...}` flag read backwards. So my next move was simple, reverse it!.

```
EOC{granite_chalk_n4bduf6}n4bduf6}
```

That's the real flag with some obvious trailing junk tacked on (`n4bduf6}` repeated). Looking back at the original hex, the first 8 bytes (`7d3666756462346e`) were duplicated before the message properly started I confirmed this by taking my best guess at the clean flag, reversing it, and hex-encoding it myself, then checking that it matched the *non-duplicated* portion of the original hex exactly.

One-liner that gets you most of the way there (the duplicated leading chunk still needs trimming by hand afterward):

```bash
echo "7d3666756462346e7d3666756462346e5f6b6c6168635f6574696e6172677b434f45" | xxd -r -p | rev
```

<details>
<summary>🚩 Flag (click to reveal)</summary>

```
EOC{granite_chalk_n4bduf6}
```
</details>

## Why I think this worked

My read is that the challenge deliberately shrank the "disk" down to a single surviving sector, which strips away the entire normal attack surface (filesystem metadata, deleted file recovery, slack space) that the provided forensics tools are built around. The real content was never going to be found by walking a filesystem, it was sitting in plain bytes the whole time. The obfuscation itself was simple and stackable reversal plus hex-encoding, with a small amount of duplicate-byte padding at the front, which felt consistent with the "padded it out so the file size would not shift" theme I ran into on other challenges in this CTF too.

## What I'd take from this

- I don't assume a forensics challenge's provided toolset is the intended path just because it's handed to me. Checking the file size and running `file` first before committing to a heavyweight workflow saved me real time here.
- A run of plausible ASCII (hex digits, or a base64 alphabet) sitting inside otherwise-random binary data is one of the most reliable "something is hidden here" signals I've come across in this kind of challenge.
- When a decoded string looks almost-but-not-quite like a flag  wrong character order, junk at one end  my first move now is to try the simplest reversible transforms (reverse, byte-swap) before assuming the whole encoding theory is wrong.

**Thank you for reading, hope you learned something,** 
**Please if yo have any suggestions or ideas or anything to add, drop it in the comments, I will be glad to here your pov and learn too.**
**Happy hacking!**