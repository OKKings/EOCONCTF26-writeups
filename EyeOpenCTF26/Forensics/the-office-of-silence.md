# The Office of Silence

**CTF:** EyesOpenCTF26 ("The Convergence")
**Category:** Forensics (phishing / malicious document analysis)
**Points:** 400
**Status:** Solved

## Challenge

The workbench here was a fake email inbox ("FakeMail"). Inside was an email with an attached macro-enabled Word document, `continuity_report.docm`. Opening it in a real viewer showed only:

> *This document is protected. Enable macros to view its contents.*

My goal was to get the flag out of this file **without ever actually running the macro**  enabling macros on an unknown document is bad practice regardless of the CTF context or not, and as it turned out, it wasn't necessary anyway.

## How I approached it

I treated this exactly like I'd treat a real phishing attachment in a triage situation static analysis first, no exceptions. A `.docm` file's `AutoOpen()` macro runs the instant macros are enabled, so my rule was simple, don't give it the chance. The right tool for this is `oletools`, a Python toolkit built specifically for inspecting OOXML/OLE documents for malicious macros without executing them. Its `olevba` command reads the `vbaProject.bin` stream directly and prints the macro source and, conveniently, it also recognizes and decodes common obfuscation patterns like embedded Base64 strings automatically.

## What I did

```bash
pip install oletools --break-system-packages -q
file continuity_report.docm
# Microsoft Word 2007+
olevba continuity_report.docm
```

The extracted VBA source was:

```vba
Sub AutoOpen()
    RevealFlag
End Sub

Sub RevealFlag()
    Dim flag As String
    flag = DecodeBase64("RU9De2JsYWRlX2NyYW5lX2JkNGcycXJrMjl9")
    MsgBox flag
End Sub

Function DecodeBase64(ByVal s As String) As String
    DecodeBase64 = s
End Function
```

I had to laugh a little at this one, the `DecodeBase64` function is actually a no-op; it just returns the string unchanged. Whoever wrote this macro was relying on the string getting displayed in a `MsgBox` as "decoded," when really the actual decoding was meant to happen in the analyst's head. In my case, I didn't even need to do that by hand `olevba` recognizes Base64-looking literals in VBA source and decodes them inline as part of its own analysis output, so it handed me the flag directly.

```bash
echo "RU9De2JsYWRlX2NyYW5lX2JkNGcycXJrMjl9" | base64 -d
```

<details>
<summary>🚩 Flag (click to reveal)</summary>

```
EOC{blade_crane_bd4g2qrk29}
```
</details>

## What I'd take from this

- I never enable macros to read a suspicious `.docm`  `olevba` extracts VBA source statically from the container and is both safer and faster than opening the document at all.
- A "protected document, enable macros" lock screen is itself a social-engineering pattern worth recognizing on sight the whole point of that message is to get a human to click "Enable Content."
- I didn't expect `olevba` to decode the embedded Base64 for me automatically, but it did, and it saved me a step : )

**Thank you for reading, hope you learned something,** 
**Please if yo have any suggestions or ideas or anything to add, drop it in the comments, I will be glad to here your pov and learn too.**
**Happy hacking!**
