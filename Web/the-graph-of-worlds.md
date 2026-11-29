# The Graph of Worlds

**CTF:** EyesOpenCTF26 ("The Convergence")
**Category:** Web
**Points:** 600
**Status:** Unsolved

## Challenge

> **Context:** In Douala, NORA-7 commits to opening the Directorate's continuity graph: thirty-nine Fragments authenticated, one left. Traverse the relationships the interface refuses to expose and reconstruct the complete Gate topology. Establish where every route ends, and in what order those routes were ever meant to be closed.
>
> **Objective:** Open the Directorate's Continuity Graph and recover the EyesOpen Codex so we know which gates to close and which history of Douala is the real one.

The entry point was a web app called "Continuity Graph Console," reached through a login page.

## My first read

"Traverse the relationships the interface refuses to expose" read to me like a pretty direct nod at **GraphQL**  a backend that models data as a graph of related objects, where introspection or specific fields are sometimes deliberately hidden from whatever UI sits in front of them. My plan going in was simple: get past the login wall, find the GraphQL endpoint, and either force introspection on it or walk the relationships field-by-field until I hit a terminal node holding the flag.

## What I tried

**The planted credential.** The login page displayed an "IT reminder" with a username and temporary password: `samuel.mboa` / `Samuel2026!`. So I tried logging in and every variation I tried with and without a domain suffix, different casing failed with "Invalid username or password," and the literal password as given failed too.

**Hidden characters.** Since the hint text was the one thing I was trusting at face value, I ran a DevTools console snippet to scan it for invisible or lookalike Unicode characters that might make what I was *reading* different from what the form actually expected. It came back clean ASCII no trick there.

**A timing check, to find out if I even had the right username.** I compared response times for a login attempt using `samuel.mboa` (787ms) against an obviously fake username (512ms). That consistent ~275ms gap told me something useful the backend only runs its (slower) password-hash comparison when the username actually exists. For a moment that convinced me `samuel.mboa` is a real account and the password is wrong

**Probing routes directly, without logging in.** I tried a batch of common paths by hand: `/dashboard`, `/gates`, `/fragments`, `/api/gates`, `/graph`, `/curator`, `/audit`, `/export`. Everything 404'd except `/dashboard`, which correctly redirected to `/login?next=/dashboard` so the route exists, and auth is properly enforced on it. No "forgot to protect this route" bug sitting there for me to find.

**Reading the static assets.** I pulled the full HTML source and `/static/app.js`. The JS turned out to be pure cosmetic/DOM logic  a logo fallback, some accordion toggles with no API calls or GraphQL query strings anywhere in it. My takeaway was whatever real API logic exists lives in a bundle behind the login wall that I never got to see.

**SQL injection, just to rule it out.** I tried `samuel.mboa' -- ` as a username and `' OR '1'='1` as a password. Both came back with the exact same "Invalid username or password" response, with no behavioral difference I could detect no evidence of SQL injection on this form.

## Where it stalled

I never found the real password, or a way around the login wall at all. Looking back, I think the most likely productive next steps I didn't get to were:

- Reading `/about` and other static pages more thoroughly for a second account or domain hint I did check `/about`, and it only gave company flavor text, no credentials, but I didn't go much further than that one page.
- Checking for a GraphQL endpoint directly (`/graphql`, `/api/graphql`) and trying an introspection query against it *independently* of the login wall. I actually discussed this early on, but got pulled toward the login-bypass angle instead and never circled back to test it on its own.
- The "thirty-nine Fragments authenticated, one left" line might have been meta/flavor text about the overall CTF rather than a literal clue specific to this challenge. I treated it as flavor and moved on  probably the right call under time pressure.

## What I'd take from this

- A convincing in-fiction credential hint doesn't guarantee it's the real one. Verifying with a side channel (the timing check, here) before sinking more time into password guessing was the right instinct, and it's one I'd reach for earlier next time.
- When a login wall is blocking a theorized backend (GraphQL, in my case), it's worth testing whether that backend even exists *independently* of the login  hitting `/graphql` unauthenticated before assuming the only way forward is through the form.
- I spent real time confirming negatives, no hidden characters, no SQL injection, no unprotected routes. That was useful for ruling things out, but it ate into the time I'd have needed to actually test the GraphQL theory directly, and I never got back to it before moving on to other challenges.
