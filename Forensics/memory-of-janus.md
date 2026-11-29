# Memory of Janus

**CTF:** EyesOpenCTF26 ("The Convergence")
**Category:** Forensics
**Points:** 200
**Status:** Solved

## Challenge

"Meridian's team saved a Project Janus 'flaw image' four minutes before the lab was sealed. Meeting notes, console and staff chat survive beside 'moving dinner back, this one is going to run long.' The activation note challenges Meridian's claim: did it watch the first controlled Gate arrive, or order it?" I was given one file: `midnight_orchard.bin`, exactly 131,072 bytes, styled as a raw memory dump.

## Ruling out the tempting theories first

Before I committed to manually reading through 128 KB of binary data, I tested three other hypotheses that felt like reasonable first guesses given patterns I'd already seen elsewhere in this CTF, and ruled all three out.

**AES-ECB block repetition.** Two other challenges in this same CTF hid messages via an AES-ECB block-repeat leak, so I checked for the same signature here counted every 16-byte-aligned block across the full file and looked for repeats. Result: 8,192 unique blocks out of 8,192 total zero repeats anywhere. That ruled out ECB-style encoding for this file specifically.

**Raw image rendering.** The file size is a round power of two (128 KB), which factors cleanly into several plausible image dimensions such as; `64×2048`, `128×1024`, `256×512`, `512×256`, `1024×128`, `2048×64`. I rendered the raw bytes as grayscale at every one of those, on the theory that "the flaw image" from the brief might be a literal hidden bitmap. All six came back as uniform visual noise.

**Entropy scan.** A sliding-window Shannon entropy scan (256-byte windows) across the whole file, looking for a low-entropy island that might mark an embedded payload. Entropy stayed flat around 7.8 bits/byte the entire way through nothing dropped meaningfully, not even the regions I later found actually did contain readable strings, since they're short relative to a 256-byte window.

## What actually worked

With all three "clever" theories ruled out, I went back to basics:

```bash
strings -n 5 midnight_orchard.bin > all_strings.txt   # 600 lines
cat -n all_strings.txt
```

Most of what came back was convincing decoy debris environment-variable-shaped fragments that read exactly like real memory-dump residue, and thematically right on target with the brief:

```
CASE_ROOT=/evidence/offline/2026_douala/project_janus
tmp_path=/tmp/meridian_janus_evidence_extract
IPC_SOCKET=/run/user/1000/analysis_agent.sock
CONSOLE_TTY=/dev/pts/14
console_url=eyesopen-protocol.example/ops/investigation/janus-activation
env_var=JANUS_IMAGE_4min_before_seal
run_tag=gate_arrival_window
activation_note_buffer=unsent_input_buffer
log_channel=meeting_console_chat_sync
```

These were convincing enough that I almost stopped there but every one was immediately followed by more noise, not a flag. Reading further down, at line 231, I hit something shaped completely differently bracketed, underscore-separated, the right length for this CTF's flag format, but with every letter scrambled:

```
RBP{cvar_pbzrg_hsihwlk2sm}
```

I took `RBP{...}` wrapper to an online software dcode to detect the kind of encoding method used and the highest percentage pointed at  ROT13. A simple cipher once you suspect it, but one that completely defeats a naive `grep -i eoc` pass, since the flag's own wrapper gets rotated into something that matches neither string anywhere in the file.

```python
import codecs
print(codecs.decode('RBP{cvar_pbzrg_hsihwlk2sm}', 'rot_13'))
```
You could still use the tool decode to decode the the cipher

<details>
<summary>🚩 Flag (click to reveal)</summary>

```
EOC{pine_comet_ufvujyx2fz}
```
</details>

## What I'd take from this

- Ruling out the clever theories first wasn't wasted time for me each one was cheap to check and eliminated a real hypothesis this CTF had already used elsewhere. By the time all three came back negative, a brute-force full `strings` read was the right next move.
-  The environment-variable fragments matched the brief's own language almost too well the actual flag looked nothing like what the brief described, and I only found it by reading linearly through every extracted string rather than stopping at the ones that felt right.
- ROT13 defeats literal-prefix searching completely, because the flag's own wrapper gets rotated into something unrecognizable. My takeaway: search for the general bracketed shape this CTF's flags use, not the exact expected prefix, and try ROT13 against anything that matches the shape without matching the text.


**Thank you for reading, hope you learned something,** 
**Please if yo have any suggestions or ideas or anything to add, drop it in the comments, I will be glad to here your pov and learn too.**
**Happy hacking!**