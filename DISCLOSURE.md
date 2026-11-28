# Responsible disclosure — how I handle findings

These are the rules I hold myself to when I find a security issue, especially on systems I use as a
student or customer rather than ones running a formal bug-bounty program.

## Principles

1. **Report privately first.** The owner hears about it before anyone else. No public posts, no
   screenshots in group chats, no "look what I found" until it's fixed.
2. **Minimal testing.** I confirm a bug on **my own account**. If I need to prove an identifier can
   be changed to reach someone else's data, I do it **once**, with a **consenting** participant, and
   go no further.
3. **Retain nothing.** I don't download, keep, or share data that isn't mine. Evidence is limited to
   my own account and is redacted.
4. **No live recipes in public.** Once an issue is fixed, write-ups describe the *class* of bug and
   the lesson — not a copy-paste exploit. Literal URLs, tokens, and payloads stay in the private
   report.
5. **Reasonable time to fix.** I suggest up to 90 days and I'm available to help verify the fix.
6. **Good faith both ways.** I assume the team wants to fix it, and I credit teams that respond well.

## What a report contains

- A clear one-line title describing the issue and its class.
- Affected system and endpoint.
- Vulnerability type and severity (with honest calibration).
- Steps to reproduce — enough to verify, no more.
- Impact, including whether the pattern likely affects other endpoints.
- Redacted evidence from my own account only.
- Suggested remediation.
- Disclosure terms and contact details.

## Contact

Sadman Bin Morshed — sadmanmorshed401@gmail.com
