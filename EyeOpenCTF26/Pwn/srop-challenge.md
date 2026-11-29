# SROP Challenge ("SROP challenge. Overflow me.")

**CTF:** EyesOpenCTF26 ("The Convergence")
**Category:** Pwn
**Difficulty:** marked HARD in the challenge README
**Status:** Unsolved
## Challenge

I was given a stripped, statically-linked, non-PIE x86-64 ELF, delivered with the same bundle structure as [Dead Memory](dead-memory.md) (`README.md`, a `solve.py` skeleton, `docker-compose.yml`, `gateway.sh`, `Dockerfile`, and the binary), reachable live over TLS with a per-challenge token. One of the binary's own strings read, bluntly:

```
SROP challenge. Overflow me.
```

 about as direct a hint as I could ask for that the intended technique was **SROP: Sigreturn-Oriented Programming**.

## What SROP is, as I understand it

SROP abuses the x86-64 Linux `rt_sigreturn` syscall (number 15), which exists so the kernel can restore a process's full register state after a signal handler returns. The classic move is  if I can get the kernel to invoke `rt_sigreturn` with a stack frame I control, I can craft a fake register-state structure specifying arbitrary values for every register, and a single `syscall; ...; ret` gadget lets me set up a complete, fully-controlled syscall like `execve("/bin/sh", NULL, NULL)` in one shot. That's especially powerful on a small, statically-linked binary with almost no other usable gadgets. A classic companion trick, since `read()` returns the number of bytes read in `rax`, sending exactly 15 bytes leaves `rax = 15` right after which happens to be the syscall number for `rt_sigreturn` so a bare `syscall` instruction reached right after such a `read()` performs the sigreturn on its own, no explicit `mov eax, 15` needed.

## Disassembly, and the problem I ran into

Using `objdump -d -M intel`, `readelf -h/-S`, `file`, and `strings`:

```
file:    ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked, stripped
readelf -h: Type = EXEC, Entry point address = 0x401023
```

Sections: `.text` (0x401000, size 0x9b), `.rodata` (0x402000), `.eh_frame`, `.data` (0x403000), `.comment`, `.shstrtab` — no dynamic section, as I'd expect from a static binary.

Two functions make up the entire `.text`:

**`write_wrapper`** at `0x401000`:
```asm
push rbp
mov  rbp, rsp
mov  [rbp-8], rdi
mov  [rbp-0x10], rsi
mov  eax, 1        ; __NR_write
mov  edi, 1        ; fd = 1 (stdout)
mov  rsi, [rbp-8]
mov  rdx, [rbp-0x10]
syscall
nop
pop  rbp
ret                 ; <-- the ONLY ret instruction in the whole binary
```
Just `write(1, buf, len)`.

**`main`** at `0x401023` — which is also the ELF's entry point. Nothing calls it; the loader jumps straight into it.
```asm
push rbp
mov  rbp, rsp
sub  rsp, 0x30      ; 48-byte local buffer
```
It builds a 29-byte output message starting at buffer offset 16, not offset 0  meaning the first 16 bytes of that write are whatever uninitialized stack memory happens to be sitting there. I noted this as a genuine, if minor, info leak, but never got to actually use it. The rest is literal text, `"flag @ 0x"` followed by 16 `?` placeholders, truncated by the write length. It calls `write_wrapper`, then:
```asm
mov  eax, 0        ; __NR_read
mov  edi, 0        ; fd = 0 (stdin)
lea  rsi, [rbp-0x30]
mov  edx, 0x200     ; 512 bytes
syscall
```
This is the vulnerability: `read(0, buf, 0x200)` reads up to 512 bytes into a 48-byte stack buffer, with no bounds check and no check on `read()`'s return value. Immediately after, unconditionally:
```asm
mov  eax, 0x3c      ; __NR_exit
mov  edx, 0
mov  rdi, rdx
syscall             ; exit(0)
```
There are no branch instructions anywhere in the binary it always falls straight through from the vulnerable `read()` into a hardcoded `exit(0)`.

## Why this didn't fit the pattern I was expecting

The textbook SROP setup overwrites a return address so that when the vulnerable function hits its own `ret`, control redirects to a `syscall; ...; ret` gadget, which performs the sigreturn using a crafted frame right after it on the stack.

My problem: `main` is the ELF entry point itself. Nothing ever `call`'d it, so there's no caller frame and no return address on the stack for it to `ret` into. After the vulnerable `read()`, execution always falls through unconditionally to `exit(0)` no branch, no conditional, and I checked specifically no `ret` instruction anywhere downstream of the overflow to hijack. The only `ret` in the entire binary belongs to `write_wrapper`, which runs *before* the vulnerable read, not after.

That directly contradicts the "overwrite return address, then ret into a sigreturn gadget" pattern SROP normally relies on, and I couldn't find an alternative hijack point through static analysis alone. I flagged this as a real gap in my own analysis rather than a confirmed "this binary is unexploitable," but given how close the competition was to closing, I made the call to abandon this binary rather than keep reasoning about it with no clock left.

## Why I think I didn't get this one

I never found a reachable `ret` after the vulnerable `read()`, which blocked the standard SROP technique entirely. I raised, but never resolved, the possibility that I was missing something maybe the overflow reaches far enough up the stack to hit a saved return address from an even earlier frame the loader set up before jumping to the entry point, which wouldn't be visible just from disassembling `main` on its own. And I never actually followed up on that uninitialized-stack leak in the banner message it might have been meant to leak something useful for building a chain, and I just ran out of time to find out.

## What I'd try next time

- When "no reachable `ret`" blocks the classic technique, I'd look one level up the entry point is typically reached via the kernel setting up an initial stack frame, not a `call`, so there may genuinely be no return address to hijack there, but a full disassembly of every byte in `.text` (not just the two obviously-relevant functions) and a check of the `.eh_frame` unwind info might turn up more than I found.
- I'd actually chase down what that uninitialized-stack leak reveals before giving up on the binary is it a stack address? Something useful for a chain? 
- A "HARD"-labeled challenge with a thematic hint this direct ("SROP challenge. Overflow me.") doesn't necessarily mean it only supports the most textbook form of the technique. The binary's unusual structure no return address anywhere near the vulnerable function might itself be the actual puzzle, needing either a non-standard sigreturn trigger or a hijack vector I haven't thought of yet.


**Thank you for reading, hope you learned something,** 
**Please if yo have any suggestions or ideas or anything to add, drop it in the comments, I will be glad to here your pov and learn too.**
**Happy hacking!**