# The Unmarked Entrance

**CTF:** EyesOpenCTF26 ("The Convergence")
**Category:** OSINT
**Points:** 325
**Status:** Unsolved


## Challenge

> **Context:** Dr Assa Abene follows a Codex lead in Douala: a contractor's red scooter photo, fourteen years after leaving a maintenance site. Caption: before the service; no address; over his right shoulder, a gate, new intercom on an old wall, clear drain amid rubbish. The still-used entrance may hold a Reality Fragment.
>
> Follow the persona's trail each account they touch points to the next and find the flag hidden within their digital footprint.
>
> **Objective:** Follow EyesOpen Codex's lead to recover the hidden record tied to Dr Assa Abene's digital trail.

The entry point was a fake corporate website, "Meridian Dynamics."

## The chain I built

This turned into the longest investigation I ran in the whole CTF and I could not still ge the flag. Here's the full trail, in the order I actually walked it:

1. **Company site recon.** The "Meridian Dynamics" Team page named one employee, Dr Assa Abene, with a "Staff ref" (`d57dc10aa7acfb71`) and a planted credential via an "IT reminder" banner on a separate login page: `samuel.mboa` / `Samuel2026!`. I later realized this particular login wall belonged to a *different* challenge entirely  [The Graph of Worlds](../Web/the-graph-of-worlds.md)  not this one, which cost me a bit of time before I figured out it was a dead end specific to this challenge.

2. **The About page** turned up a second, real set of credentials, this time explicitly labeled "legacy webmail": `assa.abene@corp.local` / `Thistle55*`. There was also a "Media & Press" link pointing at a separate live subdomain, which I filed away for later.

3. **Webmail access.** I logged into the webmail inbox with the About-page credentials and found several emails worth reading closely:
   - A DevOps email containing OAuth integration credentials (`client_id: meridian-records`, `client_secret: md_sandbox_client_7Qv3mP9xL2`, a token endpoint at `/oauth/token`).
   - An email from "Mina" (`operator.operator@meridian-corp.local`) describing a mailbox-routing quirk password-reset emails for the "administrator login" land in the same mailbox as Assa's own recovery messages. That felt like the single most important clue in the whole inbox.
   - A self-addressed note from Assa with a second, unexplained hex string (`8e039068ec3d1c84`) and background on the red-scooter photo I read this as OSINT flavor for a *different* challenge about geolocating the photo, not this one.
   - A sent email from Assa to Mina: "Approved: release the entrance records (authorization attached)," saying to "leave my attached authorization on the administrator account." 

4. **The "Media & Press" link** turned out to be a full FakeOAuth / OpenID Connect identity provider, styled like Okta, fronting a client app called "Meridian Dynamics Records."

5. **Account takeover via password reset.** I triggered a password-reset email for Assa's FakeOAuth account. As expected from Mina's email, it landed in the same webmail inbox. I reset the password and signed in.

6. **Finding the real username.** The FakeOAuth reset-confirmation page told me: *"Password updated for **aabene**"*  which is when I realized the actual login username was the short form `aabene`, 

7. **The OAuth authorization code flow.** I logged into the Okta-style sign-in page with `aabene` and the new password, completed the OAuth consent step for the "Meridian Dynamics Records" client, and got redirected to `https://records.corp.local/oauth/callback?code=...`  a domain that doesn't actually resolve (`DNS_PROBE_FINISHED_NXDOMAIN`). I treated this as expected it's just the registered redirect URI for the OAuth client, not meant to be a real, reachable host.

8. **Exchanging the authorization code myself**, since it was sitting right there in the dead page's URL, using the DevOps credentials from step 3:
   ```
   POST /oauth/token
   grant_type=authorization_code
   code=<code>
   redirect_uri=https://records.corp.local/oauth/callback
   client_id=meridian-records
   client_secret=md_sandbox_client_7Qv3mP9xL2
   ```
   This actually worked and returned a valid `access_token` and `id_token` (a JWT, signed HS256). Decoding the `id_token` payload gave me:
   ```json
   { "name": "aabene", "email": "assa.abene@corp.local", "role": "admin", ... }
   ```
    confirming I now had an admin-scoped identity token. At this point I felt like I was genuinely close.

9. **Enumerating the API via `/openapi.json`**, which the FakeOAuth server exposed completely unauthenticated. It revealed real endpoints: `/oauth/userinfo`, `/oauth/users` (its own docstring literally said *"Intentionally exposed  simulates a misconfigured admin endpoint... until a seed declares an access_gate"*), `/oauth/mfa`, and two admin-only endpoints gated by an `x-admin-key` header: `/admin/seed` and `/admin/scenarios/{id}`.

10. **A real backend flaw  that still didn't unlock the data.** I checked `/.well-known/jwks.json`, which is only ever supposed to publish *public* keys for asymmetric signing algorithms and instead it leaked the raw symmetric HMAC secret used to sign tokens (`"kty": "oct"`, `alg: HS256`). I recognized this immediately as a real, well-known JWT vulnerability class with the HMAC secret exposed, anyone can forge arbitrary valid tokens with whatever claims they like. I decoded the secret and forged several JWTs with different claim combinations different `aud`, extra `scope`/`provider`/`type` fields and tried each one against `/oauth/users`.

11. **Still blocked.** Every attempt against `/oauth/users` and `/oauth/userinfo` the real token, my forged tokens, token as a query param, token as a cookie, different header names came back with the identical `401 {"detail":"access token required for this provider"}`. I never figured out what that endpoint actually wanted. It's possible it needed a session mechanism entirely separate from the Bearer token, or a specific claim or header name I never guessed.

## Where it stalled

With time running out, I made two calls:
- I stopped pursuing the JWKS-forgery/API-enumeration path, because it had already eaten a lot of time without result, and I was worried I was effectively solving a different, harder challenge rather than this one.

## Why I still think this is worth writing up

Even without a flag, I came away with a few things I'm confident are real and reusable:

- The mailbox-routing confusion (an admin account's reset emails landing in a lower-privileged user's inbox) is a realistic account-takeover primitive, even though I couldn't get the exact routing to trigger for an actual `admin@*` address during this run.
- Finding the real username (`aabene`) came from reading a UI confirmation message closely, not from guessing a good reminder to myself to read every page's exact wording rather than skimming past it.

## What I'd take from this

- A long token/API-exploration chain can turn up real, legitimate findings (the JWKS leak, here) without ever producing the actual flag. Worth documenting honestly, but I'd timebox this kind of rabbit hole much more aggressively against the clock next time.
- When I'm working through timing-sensitive flows, expiring auth codes, one-minute password-reset links with any back-and-forth in the loop, I am guessing several of my attempts failed purely because a code or link or token expired while I was composing the next step, not because my logic was wrong (maybe!).

**Thank you for reading, hope you learned something,** 
**Please if yo have any suggestions or ideas or anything to add, drop it in the comments, I will be glad to here your pov and learn too.**
**Happy hacking!**
