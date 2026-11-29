# pwn01 — The Leaking Console

**CTF:** EyesOpenCTF26 ("The Convergence")
**Category:** Pwn
**Points:** 250
**Status:** Unsolved — I got the real data out, but never confirmed the actual flag

## Challenge

> **Context:** Gate 12 has a diagnostic console, which tells you what you need to know about the people who installed it: they decided a Gate was equipment. The service still prints an operator banner  "shift 3, phase nominal, report deviations to your supervisor" above a value that has not been nominal in months. It leaks fragments of its own runtime every time it formats a message for a human being, which is the most human failure a system can have. Inside that state is a phase offset: the Gate's position relative to Douala-Prime, in a unit chosen by someone who did not know what they were measuring. Nobody at Meridian appears to have read the number since the laboratory closed.
>
> **Objective:** Recover the console's internal phase value and establish the only thing that matters about this reality: is it moving away from this reality, or is it coming closer?

The entry point was `nc <host> 1337` —an interactive "Diagnostic Console." On connect, I got an ASCII-art banner and a prompt to type a gate number (0–12), `help`, or `exit`. Typing `12` dropped me into `investigator@gate12:~$`, a restricted shell-like prompt where the only apparent command was a single-token `grep <search term>`.

## Working out what was actually running underneath

My first job was figuring out whether this was a real shell wrapped in roleplay, or a fully scripted fake. A few genuine, unmodified tool error messages leaking through the narrative wrapper convinced me it was real:

- `grep: runtime.dump: binary file matches`  this is exactly what real GNU/BusyBox grep says when a pattern matches inside a binary file but it isn't being told to treat it as text.
- `grep: exactly one search term expected (quote it if it has spaces)` a genuine grep/wrapper-script argument-count error, not flavor text.

That told me user input really was being passed into a real `grep` invocation against a file called `runtime.dump`, filtered by a small blocklist of specific characters rather than any kind of safe escaping the classic incomplete-blocklist pattern I've learned to recognize.

## Mapping the filter

I went character by character and found:
- **Blocked** (triggers "forbidden character detected"): `;` `` ` `` `,` `<` `>` `'`
- **Allowed through:** `[`, `]`, and `${IFS}` and I confirmed `${IFS}` was actually being interpreted as whitespace by the underlying shell, which told me this really was live shell processing and not a purely scripted simulation.

I also ran a batch of plain-word guesses to map out which search terms actually matched something real in `runtime.dump`. Deterministic hits (same message, every time) on `phase`, `offset`, `operator`, `shift`, `gate`, `nominal`, `12`, and a few punctuation characters (`-`, `+`, digits) all triggered `grep: runtime.dump: binary file matches`. Everything else came back with randomized "miss" flavor text different wording on repeated identical input, which was a useful way to tell a genuine match apart from decoy noise.

## The actual breakthrough

For a while I was stuck trying to break *out* of the single grep argument to run a second command the classic command-injection approach. Every character I needed for that (`;`, backticks, pipes) was blocked, and `${IFS}` alone wasn't enough to build a working chain. I went down that path for longer than I should have.

The thing that actually worked didn't need any of that. **`-a` is a legitimate grep flag**,  it forces grep to treat a binary file as text instead of refusing to search it properly. The filter was blocking specific punctuation characters, but it was never blocking leading dashes or flag-style arguments. So I just ran:

```
grep -a phase
grep -a nominal
grep -a DOUALA-PRIME
grep -a fmt_ctx
grep -a rt
```

And that dumped the full, unobstructed contents of `runtime.dump`. Every blocked attempt before this had been me trying to get a *second* shell command to run when the actual available path was just giving grep a flag it already understood. I'd call this **argument injection** rather than full command injection unsanitized input reaching a command's own flag parser, which turned out to be a much lower bar to clear than a real shell breakout, and I didn't need any kind of injection payload at all to use it.

## What I actually recovered

`runtime.dump` turned out to contain around 49 timestamped log lines shaped like:
```
[rt] fmt_ctx=0x... gate=12 epoch=<unix_ts> phase_offset=<float> qlu ref=DOUALA-PRIME
```
plus some `status=nominal` lines for other gate numbers and an `operator_note`.

Looking at the `phase_offset` values for gate 12 over time, I saw a clean, monotonically shrinking magnitude:
```
epoch 1714252352 -> phase_offset = -8407.4328
...
epoch 1721882935 -> phase_offset = -55.5607   (most recent)
```

My read: the offset is converging toward zero over time, meaning Gate 12's phase is steadily aligning with the `DOUALA-PRIME` reference rather than drifting away from it.

## Where it stalled

I had the data, and I had a clear trend converging, not diverging but I never landed on the right flag format. I tried a handful of guesses because time was running out like; (`EOC{closer}`, `EOC{approaching}`, a few combinations with the raw `-55.5607` value wrapped in `EOC{}`) and all of them were rejected before the CTF ended. Looking back, a couple of things might explain why:

- I think I may have misread the question's framing until very late. "Moving away from **this reality**" could mean the player's own (contaminated) timeline, not Douala-Prime in which case a trend converging *toward* Douala-Prime might actually mean the Gate is moving *away* from the current reality, not closer to it. I only thought of this reframing near the very end and never got the time to test it properly.
- I never confirmed what the flag field actually expected a plain word, a raw number, or something else entirely wrapped in `EOC{}`.


## What I'd take from this

- When a challenge wraps real tool output in narrative flavor text, genuine unmodified error messages leaking through are the fastest way I've found to confirm what's actually running underneath the roleplay.
- Before assuming a restricted-input challenge needs a shell-breakout payload, I'd check first whether the restricted command's **own legitimate flags** are passed through unfiltered. Argument injection through flags can get you just as far as full command injection, and it's a much lower bar to clear.
- For an "is X approaching or receding" framing, I need to read the reference frame literally and carefully  approaching *what*, relative to *whom*. That ambiguity cost me real time right at the end, when I had the least room to spare.

**Thank you for reading, hope you learned something,** 
**Please if yo have any suggestions or ideas or anything to add, drop it in the comments, I will be glad to here your pov and learn too.**
**Happy hacking!**
