# Seven Missing Minutes

**CTF:** EyesOpenCTF26 ("The Convergence")
**Category:** Forensics (SIEM log investigation)
**Points:** 400
**Status:** Solved

## Challenge

A fake SIEM web application presents a dataset of logs from a compromised environment. The form asks three "Investigation Questions" (MITRE ATT&CK technique IDs for two phases of the intrusion, plus a source IP for a forensics question) and a final "LOG FLAG" box wanting a raw decoded string pulled out of the log data itself.

The SIEM's Hunt tab supports a small query language: `field:value` for exact match, `field~value` for fuzzy/substring match, and `AND`/`OR`/`NOT` for combining terms. Event sources include `auth` (SSH logs), `sysmon` (Windows process/DNS/network events), `windows_event` (Security log EventIDs like 4624, 4769, 7045), `zeek_conn`, and `netflow`.

## My first read

I didn't treat this as a real vulnerability to exploit  it's a log-hunting puzzle which i enjoyed doing. I went in expecting the dataset to be deliberately noisy, full of decoy detection rules and template text designed to look suspicious while decoding to nothing. My working theory was that the real signal would be hiding in a small number of fields that don't match the shape of their siblings something like a field that's supposed to hold a short technical value instead holding a long, structured string.

## Working through the MITRE questions

For the two MITRE technique questions, I worked from the evidence I'd already gathered for the relevant intrusion phases discovery activity against domain accounts, and credential-access activity consistent with Kerberoasting (RC4-encrypted etype `0x17` Kerberos service-ticket requests, EventID `4769`, standing out against the normal AES etype `0x12` traffic) and submitted the technique IDs that matched.

For the forensics source IP, my first guess was `10.40.12.77` it looked internal enough to be a decoy, which in hindsight was exactly why I shouldn't have trusted it. It got rejected. The actual answer turned out to be `203.0.113.77`, an IP from the IANA TEST-NET-3 documentation range  I'd already started recognizing that range as this CTF's go-to stand-in for "the external attacker," and it held up here.

## Finding the LOG FLAG

The breakthrough came from querying Kerberos ticket activity (`EventID=4769`) across the whole dataset. One entry jumped out immediately, its **Service Name** field held a long Base64-looking blob instead of a normal SPN-style name  way too long and the wrong shape for what that field should contain:

```
YwBvAG0AZQB0AF8AZgBvAHIAZwBlAF8AeQAyADQAcwB0AGUAaABwAHAAOQA=
```

I recognized the pattern on sight every other byte decoding to something printable, with `0x00` bytes alternating in between, is the signature of UTF-16LE text that's been Base64-encoded exactly how `powershell -EncodedCommand` blobs are built. I decoded it:

```bash
echo "YwBvAG0AZQB0AF8AZgBvAHIAZwBlAF8AeQAyADQAcwB0AGUAaABwAHAAOQA=" | base64 -d | iconv -f UTF-16LE -t UTF-8
```

That gave me `comet_forge_y24stehpp9`, and I submitted it raw, without an `EOC{}` wrapper, since the form was asking for the decoded value itself.

Submitting this right amongst other questions  gave me the actual flag which solved the challenge
## My final answers

| Question                             | Answer                                            |
| ------------------------------------ | ------------------------------------------------- |
| Discovery MITRE technique ID         | `T1087.002`                                       |
| Credential Access MITRE technique ID | `T1558.003`                                       |
| Forensics: source IP                 | `203.0.113.77` (after `10.40.12.77` got rejected) |
| LOG FLAG                             | `comet_forge_y24stehpp9`                          |
## What I'd take from this

- Any field in these SIEM challenges that's the wrong shape for what it's supposed to hold a Service Name that's 40+ characters of mixed-case Base64, for instance  is worth decoding on sight.
- Base64 wrapped around UTF-16LE text turned out to be a recurring pattern across several challenges in this CTF, which makes sense given the whole scenario is framed around a Windows attacker and `-EncodedCommand`-style encoding.


**Thank you for reading, hope you learned something,** 
**Please if yo have any suggestions or ideas or anything to add, drop it in the comments, I will be glad to here your pov and learn too.**
**Happy hacking!**