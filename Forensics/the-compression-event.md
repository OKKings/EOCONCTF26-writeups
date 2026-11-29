# The Compression Event

**CTF:** EyesOpenCTF26 ("The Convergence")
**Category:** Forensics
**Points:** 600
**Status:**Solved

## Challenge

"Meridian's containment lab loses eleven thousand files in under two seconds... the flaw: 'like two photographs printed on a single sheet'... the lab needs the event's entropy pattern." The workbench was themed heavily around disk forensics  the file was `incident_notes_shrinking_drafts.img`, and the expected toolchain was clearly The Sleuth Kit (`mmls`, `fsstat`, `fls`, `icat`).

The flavor text stacked up a cluster of real forensic and crypto concepts, each pointing somewhere specific:

- "Eleven thousand files in under two seconds" read like a zip bomb.
- "Two photographs printed on a single sheet" read like a hash collision.
- "The event's entropy pattern" read like a prompt to run entropy analysis.
- The tooling and `.img` extension implied a real, parseable filesystem.

## Taking the forensic-toolchain framing at face value  and hitting a wall

My first pass followed the implied path literally, and ran straight into trouble:

1. I typed `fstat <image>` out of habit wrong command entirely. The correct Sleuth Kit tool is `fsstat`, not `fstat` (an unrelated syscall-wrapper utility). An easy mix-up to make from memory under time pressure hahahaha...
2. Corrected to `fsstat <image>`  it ran, but came back with `Cannot determine file system type`, meaning the image doesn't start with a recognizable filesystem at offset 0. Normal for a partitioned disk image, where you'd usually find the partition start with `mmls` first and pass that offset to `fsstat`/`fls`.
3. I guessed a typical partition offset and tried `fls -r -o 2048 <image>` this failed outright, because the image turned out to be **only 2 sectors large in total**. An offset of 2048 sectors against a 2-sector image made no sense, and that's exactly what told me this wasn't a conventional disk image at all.

That failure was the actual turning point and changed my direction of thinking. It told me the whole Sleuth Kit framing and everything riding on it, the zip-bomb theory, the hash-collision theory was misdirection, and I needed to drop the standard toolchain and go back to raw-byte inspection.

## What I actually found

Once I stopped treating it as a disk image:

- `mmls` and `fsstat` both failing confirmed this was never a real disk image, whatever the extension claimed.
- A direct hex dump of the header showed a garbled, non-standard magic string (`.ENTROPTNTXT`)  not any real filesystem signature, clearly placed to look like a broken header rather than carry one.
- The bulk of the file's actual bytes (1024 total) is genuinely high-entropy, essentially random but buried around offset `0x200`, I found a run of plain ASCII hex-digit characters, visually and statistically distinct from everything around it.

## How I got the flag

Decoding that run of hex characters as literal bytes gave me garbage at first. The thing that worked was the single simplest additional transform available reversing the byte order:

```python
hex_text = "7d726462753867787532655f6e6f7265685f78696c65687b434f45"
decoded = bytes.fromhex(hex_text)
print(decoded)           # b'}rdbu8gxu2e_noreh_xileh{COE'  — readable, but backwards
print(decoded[::-1])     # b'EOC{helix_heron_e2uxg8ubdr}'  — there it was
```

The flag had been hex-encoded as literal ASCII, then byte-reversed, and dropped into the middle of an otherwise-random blob built specifically, I'm fairly sure, to defeat a naive `strings | grep -i flag` pass, since `EOC{` never appears forward anywhere in the file.

```python
import re

with open('incident_notes_shrinking_drafts.img', 'rb') as f:
    data = f.read()

matches = re.findall(rb'[0-9a-fA-F]{20,}', data)
for m in matches:
    decoded = bytes.fromhex(m.decode())
    print("forward: ", decoded)
    print("reversed:", decoded[::-1])
```

<details>
<summary>🚩 Flag (click to reveal)</summary>

```
EOC{helix_heron_e2uxg8ubdr}
```
</details>

## What I'd take from this

- The whole "disk forensics" framing  the tool banner, the quick-start commands the workbench gave, the zip-bomb/hash-collision story  turned out to be pure misdirection. What actually worked was much simpler, notice that one short stretch of a file doesn't match the statistical profile of everything around it, and try the simplest transforms on exactly that region.
- A tool failure is information, not just friction. The too-small-image discovery via a failed `fls -o 2048` run is what actually redirected me away from the Sleuth Kit path and toward the raw-byte approach that worked. I've learned to treat "this standard tool refuses to even parse the file" as a signal the file isn't what its extension claims, rather than just a syntax problem to fight through.
- I always check a forensic image's real size before picking a sector offset a "disk image" that's barely over a kilobyte is a strong tell the standard partitioned-disk workflow doesn't apply.


**Thank you for reading, hope you learned something,** 
**Please if yo have any suggestions or ideas or anything to add, drop it in the comments, I will be glad to here your pov and learn too.**
**Happy hacking!**