# forensics02 — The Last Warning

**CTF:** EyesOpenCTF26 ("The Convergence")
**Category:** Forensics
**Points:** 100
**Status:** Solved

## Challenge

> **Context:** This executable has been asleep for decades in a Directorate maintenance folder. It does exactly what it claims: it polls three sensors and reports everything nominal. But someone added text inside the binary, wedged between two perfectly boring labels PUMP 3 NOMINAL, SENSOR 7 OFFLINE  and padded it out so the file size would not shift by a single byte. That is the work of a careful man.
>
> **Objective:** Recover the message hidden in that program, word for word, and tell me whose hand put it there.

The entry point was a single downloadable file, `program.py`.

## What I found

On the surface, `program.py` looked exactly like what the brief promised  a boring diagnostic script that prints a banner and loops through status messages. Nothing about it looked suspicious when I opened it in an editor, nano.

What tipped me off was the brief's own wording: "padded it out so the file size would not shift by a single byte." That's an oddly specific thing to say about a text file, so I went looking for something that wouldn't show up visually but *would* show up in the raw bytes. The first 11 lines of the file turned out to be made up **entirely** of tabs and spaces completely invisible in a normal editor, since whitespace just renders as blank no matter which character it actually is.

I confirmed this with `cat -A` and `xxd`; those lines really were nothing but `0x09` (tab) and `0x20` (space) bytes, laid out in a specific repeating pattern short runs of spaces, each one ending in a tab, across all 11 lines.

## Working out the encoding

My first instinct was to treat this as a simple binary encoding tab as `1`, space as `0` and try a handful of bit-group sizes (8-bit bytes, 5-bit, even grouping into octal digits). None of it produced anything readable. I went through a few of these guesses before stepping back and actually describing the pattern precisely instead of guessing at groupings: **runs of 0 to 7 spaces, each one followed by a tab.**

That specific shape  3-bit values (0–7) delimited by a tab  is the exact scheme used by a classic Unix tool I'd heard of but never actually used: **`snow`** (and its common Linux packaging, `stegsnow`). It hides a message in trailing whitespace by encoding roughly 3 bits per space-run, and by default it also Huffman-compresses the message before encoding it  which is exactly why my manual bit-decoding attempts kept failing. I wasn't looking at raw ASCII, I was looking at a compressed bitstream.

Once I recognized that, I didn't try to reimplement `stegsnow`'s Huffman table by hand  that felt like the wrong use of time for a 100-point challenge. I just installed the real tool and pointed it at the file.

## How I got the flag

```bash
sudo apt-get install stegsnow
stegsnow -C program.py
```

That gave me:
```
EOCON{0v3er_0bs3rv4t10n_1s_7h3_k3y}
```

(there was a little trailing garbage reported as a decompression residual warning  I read that as normal end-of-message padding noise, not part of the actual message)

The `-C` flag is what tells `stegsnow` to Huffman-decompress the extracted bitstream, which is exactly the step my manual decoding attempts were missing.

<details>
<summary>🚩 Flag (click to reveal)</summary>

```
EOC{0v3er_0bs3rv4t10n_1s_7h3_k3y}
```
</details>

## Why I think this worked

`snow`/`stegsnow` leans on the fact that trailing or standalone whitespace is functionally invisible to a human reader but still fully preserved on disk. The encoding uses space-run lengths bounded 0–7 (3 bits), separated by tabs, and then compresses the result which is exactly why my naive "tab=1, space=0, slice into bytes" attempts never worked as I was trying to read compressed bits as if they were plain ASCII. Using the real reference implementation sidestepped having to reverse-engineer the Huffman table by hand.

## What I'd take from this

- When I'm manually decoding a steganographic pattern and keep failing *despite* a clean, consistent underlying structure (here: values bounded 0–7, a very deliberate-looking range), that's usually my cue that a known tool or format is in play, rather than a sign I need to keep guessing at bit groupings.
- Real steganography tools often compress the message before encoding it. A naive bit-level decode attempt needs to account for that, or  more realistically under time pressure I should just reach for the actual tool once I recognize the format.

**Thank you for reading, hope you learned something,** 
**Please if yo have any suggestions or ideas or anything to add, drop it in the comments, I will be glad to here your pov and learn too.**
**Happy hacking!**