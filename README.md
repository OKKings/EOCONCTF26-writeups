# EyesOpenCTF26 — Writeups

My writeups from **EyesOpenCTF26** ("The Convergence"), a 48-hour CTF on `ctf.ctffactory.com`. I played solo, and joined roughly 11 hours late hahahah

**Final result:** 16th place globally and 2nd in Cameroon, 5,400 points, 14 challenges solved across Pwn, Cloud, Forensics, Rev, and Crypto.

> **A note before you read any of this:** Every challenge here is specific to this year's EOCON and won't come back in a future editions. So I'm not writing this as a cheat sheet for a future CTF but I'm writing it as a knowledge resource, a record of the techniques I used and, more importantly, the reasoning behind each step. What I tried first, why I believed a particular theory, what convinced me to abandon one path for another, and what I'd do differently next time. If you're hoping to find "the answer" to something you're stuck on right now, it's probably not here :( but if you're trying to learn how to think through a CTF challenge, that's what I was actually going for. Also worth saying that the challenges on here are ones I attempted and no guarantee the weren't more across the CTF that I never touched.

Each file covers the problem, the actual vulnerability, how I exploited it (or why I didn't), the reasoning behind every step, and the flag where I got one. For the ones I didn't finish, I tried to be just as clear about what I tried and where it broke down, the attempt is the point, not just the win right...?haha  If you read through any of this and have a contribution, an idea, or something you think I could've done differently or more easily, Please let me know : )
## Index

### Solved

| Challenge | Category | Points | File |
|---|---|---|---|
| Seven Missing Minutes | Forensics | 400 | [`Forensics/seven-missing-minutes.md`](Forensics/seven-missing-minutes.md) |
| The Office of Silence | Forensics | 400 | [`Forensics/the-office-of-silence.md`](Forensics/the-office-of-silence.md) |
| forensics01 — The First Photograph | Forensics | 100 | [`Forensics/forensics01-the-first-photograph.md`](Forensics/forensics01-the-first-photograph.md) |
| Memory of Janus | Forensics | 200 | [`Forensics/memory-of-janus.md`](Forensics/memory-of-janus.md) |
| The Compression Event | Forensics | 600 | [`Forensics/the-compression-event.md`](Forensics/the-compression-event.md) |
| forensics02 — The Last Warning | Forensics | 100 | [`Forensics/forensics02-the-last-warning.md`](Forensics/forensics02-the-last-warning.md) |
| Assa's Burned Drive | Forensics | 400 | [`Forensics/assas-burned-drive.md`](Forensics/assas-burned-drive.md) |
| The Root Key | Crypto | 600 | [`Crypto/the-root-key.md`](Crypto/the-root-key.md) |
| The Low Beacon | Crypto | 400 | [`Crypto/the-low-beacon.md`](Crypto/the-low-beacon.md) |
| The Choir Seed | Rev | 600 | [`Rev/the-choir-seed.md`](Rev/the-choir-seed.md) |
| Assa's Maze | Rev | 400 | [`Rev/assas-maze.md`](Rev/assas-maze.md) |
| The Second Observer | Rev | 200 | [`Rev/the-second-observer.md`](Rev/the-second-observer.md) |
| Dead Memory | Pwn | 600 | [`Pwn/dead-memory.md`](Pwn/dead-memory.md) |
| The Impossible Street | Cloud | 400 | [`Cloud/the-impossible-street.md`](Cloud/the-impossible-street.md) |

### Partially solved

| Challenge | Category | Points | File |
|---|---|---|---|
| The Long Convergence | Forensics / Blue Team | 600 | [`SIEM/the-long-convergence.md`](SIEM/the-long-convergence.md) — all 4 investigation questions correct, plus one fragment of the final LOG FLAG; the full flag never cracked despite several fast variants tried near the end |

### Unsolved — written up anyway, because the attempt is the point

| Challenge | Category | Points | File |
|---|---|---|---|
| The Forgotten Session | Web | 100 | [`Web/the-forgotten-session.md`](Web/the-forgotten-session.md) |
| osint02 — Meridian's Shadow | OSINT | 250 | [`OSINT/osint02-meridians-shadow.md`](OSINT/osint02-meridians-shadow.md) |
| The Glass Ledger | Crypto | 400 | [`Crypto/the-glass-ledger.md`](Crypto/the-glass-ledger.md) |
| The Frozen Skyline | Crypto | 200 | [`Crypto/the-frozen-skyline.md`](Crypto/the-frozen-skyline.md) |
| Permission to Open | AI-LLM | 750 | [`AI-LLM/permission-to-open.md`](AI-LLM/permission-to-open.md) |
| SROP Challenge | Pwn | — | [`Pwn/srop-challenge.md`](Pwn/srop-challenge.md) |
| pwn01 — The Leaking Console | Pwn | 250 | [`Pwn/pwn01-the-leaking-console.md`](Pwn/pwn01-the-leaking-console.md) |
| The Graph of Worlds | Web | — | [`Web/the-graph-of-worlds.md`](Web/the-graph-of-worlds.md) |
| The Unmarked Entrance | OSINT | — | [`OSINT/the-unmarked-entrance.md`](OSINT/the-unmarked-entrance.md) |

## A pattern I kept noticing

Across almost every Crypto and Rev challenge, the story and tooling pointed hard at a difficult "textbook" attack a full Bleichenbacher padding oracle, factoring a 670-bit RSA modulus, a genuine XTEA cipher, an 8-layer packer. Nearly every time, the actual exploitable mistake turned out to be much simpler and sitting in plain sight, a leaked private key, an unpadded message, a hardcoded weak key, a decoy check that never actually gated anything. By the third or fourth time this happened, I started treating the hard-looking path as a likely decoy by default, and went looking first for a secret or parameter left somewhere static analysis could just read.

The Forensics/SIEM challenges ran on a related pattern, the dataset is full of realistic, on-theme decoy content (repeated `canary_*`-tagged noise, templated encoded blobs that all decode to the same benign string), and the real signal is usually the one field, line, or value that doesn't match the shape of everything around it.

