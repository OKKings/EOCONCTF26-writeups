# The Forgotten Session

**CTF:** EyesOpenCTF26 ("The Convergence")
**Category:** Web
**Points:** 100
**Status:** Unsolved

## Challenge

I was given an entry point to a web application that issues Flask-style session cookies. The shape of it pointed clearly at a **Flask session-cookie forgery** challenge Flask's default session implementation (via `itsdangerous`) stores session data client-side as a cookie shaped like:

```
<base64url(payload)>.<base64url(timestamp)>.<base64url(signature)>
```

where the signature is an HMAC computed using the app's `SECRET_KEY`. If I could recover that key  say, because it's weak or guessable I could forge arbitrary session cookies myself, including one claiming to be an admin user.

## My approach

The web provided credentials to login but for some reasons, they weren't authentic and that was my biggest issue so I began looking for different ways to bypass the login and authentication form 
The standard tool for this is `flask-unsign`, which takes a captured session cookie and a wordlist, and brute-forces the `SECRET_KEY` by trying each wordlist entry as the HMAC key and checking whether it reproduces the cookie's signature.

```bash
flask-unsign --unsign --cookie '<captured_cookie>'
flask-unsign --wordlist rockyou.txt --cookie '<captured_cookie>'
```

## What went wrong

My crack attempt kept crashing partway through with:
```
FlaskUnsignException: Secret must be a string-type
```

Digging into it, I found the cause which was, `flask-unsign`'s wordlist loader runs Python's `literal_eval` on each line. A wordlist like `rockyou.txt` has plenty of purely numeric lines (`123456`, say), and `literal_eval("123456")` returns a Python **integer**, not a string. Once that integer hits the HMAC-signing code expecting a string, it throws  crashing the whole run partway through rather than just skipping that one line.

The fix was `--no-literal-eval`, forcing every wordlist line to be treated as a literal string:

```bash
flask-unsign --wordlist rockyou.txt --cookie '<captured_cookie>' --no-literal-eval
```

That stopped the crashes, but the crack itself still never succeeded after something like 56,000+ attempted keys from `rockyou.txt` with no hit, I gave up on that wordlist.

## Why I think I didn't get this one

Fixing the crash only got the wordlist attack to actually finish running it never guaranteed the real `SECRET_KEY` was in that particular list.  Given this was only a 100-point challenge, once the first full pass came back empty I moved on rather than sink more time into a bigger wordlist.

## What I'd take from this

- I'd pass `--no-literal-eval` to `flask-unsign` from the start whenever I'm using a general-purpose wordlist the numeric-line crash is a known footgun, not a sign the tool itself is broken.
- Next time I'd try `flask-unsign`'s own bundled wordlist (built specifically for common Flask `SECRET_KEY` patterns) before, or alongside, a general password list the key space for an app secret and the key space for a human password aren't the same distribution.
- If a challenge gives any hint about the key's structure a readme, a leaked config, a related repo in the fiction that's worth checking before brute-forcing blind.

**Thank you for reading, hope you learned something,** 
**Please if yo have any suggestions or ideas or anything to add, drop it in the comments, I will be glad to here your pov and learn too.**
**Happy hacking!**
