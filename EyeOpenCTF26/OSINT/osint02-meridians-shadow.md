# osint02 — Meridian's Shadow

**CTF:** EyesOpenCTF26 ("The Convergence")
**Category:** OSINT
**Points:** 250
**Status:** Unsolved

## Challenge

I was given a single lead which was a bare domain, `http://eyesoperation2026.jo3.org/`. The framing suggested a corporate-registry or filings-style lookup that the flag was sitting in some public record tied to the domain or the entity behind it, rather than on the page content itself. A related challenge I'd already solved, "The Low Beacon", [[EyeOpenCTF26/Crypto/the-low-beacon|the-low-beacon]] got referenced for cross-checking while I worked this one, on the chance the two shared some lore in common.

## What I tried

**WHOIS on the domain.** My first move was to try `python-whois`, which failed outright with a DNS resolution error  the sandbox I was working in didn't support raw WHOIS protocol lookups (WHOIS runs on its own TCP protocol on port 43, not HTTP, and that wasn't reachable). I fell back to fetching `https://www.whois.com/whois/jo3.org` directly over HTTPS instead, which gets WHOIS data through a web wrapper. The registrant information came back privacy-protected no name, organization, or contact info to work with. A dead end.

**Probing the entrypoint URL directly.** Fetching `http://eyesoperation2026.jo3.org/` without a logged-in session redirected straight to `ctffactory.com/login`  this subdomain needed an authenticated session to see anything rea.

**General context-gathering** from the challenge board and related pages, but I never actually located the underlying data source  a filing, a registry entry, something along those lines that the challenge's own framing implied should exist.

## Why I didn't get this one

The WHOIS route dead-ended specifically because of privacy protection on the registration  a common real-world outcome, and I don't think it was the intended path anyway. The "filings/registry" wording in the brief feels like a strong, under-followed hint toward a specific kind of public-records search within this CTF's fictional universe, and I never pinned down what that actually was. The authenticated-page redirect meant I never actually saw what lived behind that URL once properly logged in 
## What I'd take from this

- For CTF-hosted "fake world" OSINT challenges, I'd now treat any subdomain under the platform's own infrastructure as requiring an authenticated session by default, and plan to open it in-browser.
- WHOIS privacy protection is something I should expect as a real possibility going in, not treat as a genuine dead end the next move is usually to pivot to a different kind of public record implied by the challenge's own scenario text.
- Cross-referencing a solved challenge's writeup for shared lore, like I tried here with The Low Beacon, is a reasonable move when challenges share a fictional universe  but it only pays off if the specific connecting fact is actually there, which it apparently wasn't this time.


**Thank you for reading, hope you learned something,** 
**Please if yo have any suggestions or ideas or anything to add, drop it in the comments, I will be glad to here your pov and learn too.**
**Happy hacking!**