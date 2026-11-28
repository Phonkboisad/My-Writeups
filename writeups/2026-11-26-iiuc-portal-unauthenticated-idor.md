# Unauthenticated IDOR — student photos exposed on the IIUC student portal

> **Status: FIXED.** Reported privately to IIUC on 27 November 2026 and remediated the same day —
> within hours, before I had to follow up even once. This write-up is published only because the
> issue is closed. It documents the finding and the lessons; it is not a live how-to.

| | |
|---|---|
| **Target** | `portal.iiuc.ac.bd` — IIUC student portal |
| **Endpoint** | /home/show-image/~~sttudent4dsomething~~yourbatchnumber~~somethingsomethingsomething~~yourstudentidinplaintextlol~~somethingsomthing~~ |
| **Class** | Broken access control — missing authentication + IDOR (OWASP A01:2021, CWE-306, CWE-639) |
| **Severity (reported)** | Critical |
| **Reported** | 2026-11-26 — privately, to ICT / Information Security |
| **Fixed** | 2026-11-27 —  within hours of the report |
| **Reporter** | Sadman Bin Morshed · ID C253125 · Batch Autumn-2025 |
| **Tooling** | None — a browser and an incognito window and good use of ai  |

---

## Summary

The portal's image endpoint returned a student's photo based on an identifier that sat in plain,
readable text inside the URL. The endpoint checked nothing: not whether the requester was logged in,
and not whether the photo belonged to them. A request from a browser with no session still returned
the image, and altering the identifier returned a *different* student's photo.

In short: the thing that was supposed to gate access to a student's photo was the URL itself, and the
URL was neither secret nor unguessable.

---

## The honest version of how I found it

I wasn't threat-modelling anything. I opened my own profile, noticed my photo was loading from a URL
that recited my own student ID and batch back to me in readable text, and had the reflexive thought
any curious person has: *does this URL actually check who I am?*

It did not. That was the whole finding. There was no exploit chain, no clever bypass, nothing I can
dress up as difficult. An endpoint that should have required a logged-in session and an ownership
check performed neither. Finding it took a couple of minutes; the hard part of the work was writing
it up responsibly, not discovering it.

I'm saying this plainly because security write-ups often inflate trivial findings into heroics. This
was a trivial finding. What makes it worth documenting is not the difficulty — it's the impact and
how cleanly the university handled it.

---

## Why the "random-looking" URL wasn't protection

The identifier in the URL *looked* like it carried a secret token — it included long
alphanumeric strings. It didn't. The long strings behaved as fixed delimiters and a constant tail,
identical across students; the only parts that varied from one student to the next were the ones a
human can read and predict: role, batch, and student ID.

Student IDs at a university are close to the least-secret data there is. They're sequential, printed
on ID cards, written on cover sheets, and shared in group chats daily. Guarding a resource with a
value that is effectively public knowledge is the same as not guarding it.

A URL that looks unguessable is not an access control. Authentication and authorization are access
controls, and both were absent here.

> I have deliberately **not** published the literal URL, the delimiter strings, or a copy-paste
> request. They're in the private report sent to IIUC. With the bug fixed there is no reason to put a
> ready-made recipe on the internet, even for a closed issue.

---

## Reproduction (conceptual)

At the level that matters for understanding the bug, not for re-running it:

1. Observe that a logged-in user's own photo is served from a URL containing a readable student ID.
2. Request that same URL from a session that is not authenticated → the image is still returned.
3. Substitute a different, equally guessable student ID → that student's photo is returned.

Two of those three steps should have failed with an authentication or authorization error. Neither
did. (Testing scope and consent are documented below.)

---

## Impact

Because the endpoint required no authentication and the identifier was predictable, **anyone on the
internet** — not just other students, not even an account holder — could retrieve any student's photo
by constructing the URL. No portal login was needed at all.

The more serious implication is the pattern rather than the single endpoint. If the same
"the-URL-is-the-authorization" assumption existed on *other* ID-bearing endpoints — profiles,
documents, payment slips, results — then far more sensitive personal data could be exposed the same
way. One missing check is a bug; the same missing check as a *habit* is a systemic access-control
problem. That is the real reason I rated it Critical in the report: not the sensitivity of a photo,
but what a photo this easy to pull implied about everything else.

This also sits squarely in student-privacy and data-protection territory, which raises the stakes
beyond "an image leaked."

---

## How bad was it, really?

Keeping myself honest:

- **On data sensitivity alone** — a photo — this is a **Medium**. Embarrassing and privacy-violating
  at scale, but not a password dump or financial data.
- **On what it signalled** about the portal's access-control model, it's a **High / Critical**,
  because the fix for *this* endpoint doesn't automatically fix the assumption behind it.

So "Critical" in the report was a deliberate call to get attention on the *class* of issue, and I'd
make that call again. But I won't pretend a leaked photo is equivalent to a leaked transcript — the
severity is in the precedent.

---

## Secondary observation (low severity)

The same endpoint also served images without a correct `Content-Type: image/jpeg` response header,
so browsers rendered the bytes as text and threw a "Quirks Mode" warning. Cosmetic next to the access
issue, but worth correcting in the same pass.

---

## Suggested remediation (as reported)

1. Require a valid authenticated session on the image endpoint.
2. Enforce a **server-side** ownership/authorization check — return a photo only to its owner or to
   staff with a legitimate need.
3. Replace the predictable identifier with an unguessable, per-user or session-scoped reference, so
   the URL stops doubling as the access decision.
4. Audit every other endpoint that takes an ID in the URL for the same missing checks.
5. Set the correct `Content-Type` header on image responses.

---

## Responsible-testing note

My testing was limited to **my own account**, requested both while logged in and while logged out.
I confirmed the identifier could be altered exactly **once**, using a single classmate's ID with that
classmate's explicit consent. No third-party images were downloaded, retained, or shared, and no
account other than my own was ever logged into. The report was sent privately and I committed to not
disclosing publicly until the issue was resolved.

---

## Timeline

| When | What |
|---|---|
| 2026-11-26 | Noticed the readable identifier in my own photo URL; confirmed the missing checks |
| 2026-11-27 | Wrote up and sent the report privately to IIUC ICT / Information Security |
| 2026-11-27 | **Fixed** by the university — within hours, next day day |

---

## Credit where it's due

The part of this story worth copying is not the bug — it's the response. **IIUC fixed this
essentially as soon as it was reported**,  without argument, without the stonewalling
or legal-threat reflex that student researchers so often run into when they report something to their
own institution. I never had to follow up. That is exactly how a disclosure is supposed to go, and it
deserves to be said as plainly as the criticism of the bug.

Bugs like this one are embarrassing but ordinary. Handling them this quickly and cleanly is the part
that's actually rare.
