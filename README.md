# ScamSense: an X-ray for scam messages

**Domains:** Cybersecurity & Digital Privacy (primary) · Education & Learning Innovation · Social Impact & Public Innovation

**Try it:** https://krrish-anand11.github.io/scamsense/
**Code:** https://github.com/krrish-anand11/scamsense

---

## The problem
Scam texts and emails are now the most common way people lose money online. In the US, the FTC reported more than $12.5 billion in fraud losses in 2024, and text messages and email were among the top ways scammers first reached people. Fake parcel notices, "your account is suspended" warnings, fake jobs and "buy gift cards for your boss" requests catch students, parents and grandparents alike.

Today's tools mostly fail people in one of two ways:
- **Black-box filters** block some messages silently and let others through, and they never explain *why*. People learn nothing.
- **Awareness posters** list tips in the abstract, and those tips are hard to apply to the actual message in your hand.

## Motivation
Most people who fall for a scam aren't careless. They're rushed, scared or excited, which is exactly the state scammers try to create. We wanted a tool that slows you down for ten seconds, shows you the tricks being used on you, and builds the instinct to spot the next one without help.

## Target users
- Older adults and their families (the "can you check this text for me?" moment)
- Students targeted by fake job and internship offers
- Anyone who gets a message and isn't sure about it

## The solution
ScamSense is a free web app that **explains** scam risk instead of just flagging it.

1. **Check a message.** Paste any text, email or DM. ScamSense highlights every suspicious phrase and link inside the message itself (the "X-ray"), gives a 0–100 risk score with a plain-language verdict, explains each red flag in one sentence, and tells you what to do next.
2. **Train your eye.** An 8-round "Scam or legit?" game with realistic messages. After each answer the red flags light up on the message, so users learn the patterns rather than memorising answers. Real messages are included too, so users also learn what *safe* looks like.
3. **Copy a summary for family.** One click copies a short, readable report to send to a relative: "Likely a scam, 94/100. Red flags: look-alike website, pressure to act fast…"

## Key features
- **Explainable detection:** 10 language-pattern categories (requests for private info, unusual payment methods, urgency, threats, prizes, job bait, secrecy, moving to another app, generic greetings, brand mentions)
- **Link forensics:** each URL is taken apart to catch look-alike brand domains (`netf1ix-billing.com`, `usps-redelivery.top`), raw IP addresses, URL shorteners, risky domain endings, hidden `@` tricks, punycode look-alike characters and non-HTTPS links
- **Combination scoring:** scams stack tactics, so certain combinations (brand name + fake link, urgency + credential request, gift cards + secrecy, job bait + Telegram) add a bonus
- **Fewer false alarms:** phrases real companies use ("we will never ask for your password", "don't share this code") cancel the credential flag, so a genuine bank alert or 2FA code scores low
- **Private by design:** 100% client-side. No server, no account, no tracking. Nothing you paste ever leaves your device.
- **Accessible:** large readable type, keyboard navigable, light and dark mode, works on phones

## Technologies
- HTML, CSS and vanilla JavaScript in a single self-contained file, with no framework and no backend
- A rule-based detection engine using weighted regular-expression patterns plus URL parsing and look-alike normalisation (0→o, 1→l, 3→e, 5→s, rn→m)
- Google Fonts (Figtree)

## How it differs from existing approaches
| | Spam filters | Awareness tips | **ScamSense** |
|---|---|---|---|
| Works on the exact message you have | Yes | No | **Yes** |
| Explains *why* | No | Generic | **Yes, highlighted in place** |
| Teaches you for next time | No | Somewhat | **Yes, with practice game** |
| Your data stays private | Often scanned server-side | Yes | **Yes, fully on-device** |

## Real-world applications
- Families checking messages for older relatives
- Schools and libraries teaching digital-safety lessons (the Train mode works as a classroom exercise)
- Banks, telecoms or community centres embedding it as a public scam-check tool

## Current status
A working prototype is live. The detection engine, link forensics, scoring, X-ray highlighting, training game and family-summary features are all functional.

## Future improvements
- Screenshot input (on-device OCR) so users can check images of texts
- A browser extension and mobile share-sheet ("Share → Check with ScamSense")
- Multilingual patterns (Spanish, Hindi and more)
- An optional on-device ML model to catch new phrasing, kept explainable by showing the words that drove its score
- A community-reported pattern library, reviewed before it's added

## Limitations
ScamSense is a rule-based helper, not a guarantee. New scam wording can slip through and some genuine messages may score high. The app always advises confirming through official channels.

## Credits
- Font: Figtree via Google Fonts (SIL Open Font License).
- The practice messages were written for this project. Brand names appear only to show how scammers imitate real companies.

---

## Demo video script (about 2 minutes)

**0:00 Hook.** "This text says my package is on hold. Real or fake? Most people have about three seconds to decide, and scammers count on that."

**0:15 Problem.** "Scam messages cost people billions every year. Spam filters don't tell you *why* something is dangerous, so nobody learns."

**0:30 Check demo.** Paste the parcel text. "ScamSense X-rays the message: urgency in amber, the fake 'usps-redelivery.top' link in red. 94 out of 100: likely a scam. Each flag is explained in plain English, followed by what to do."

**0:55 Contrast.** Click "Real bank alert." "A genuine bank alert scores low. It even recognises the safety line 'we will never ask for your password'."

**1:10 Train demo.** Play two rounds. "Train mode turns this into a game. After you answer, the red flags light up on the message, so you learn the pattern, not just the answer."

**1:30 Family + privacy.** Click "Copy a summary for family." "One click gives you a summary to send to a parent or grandparent. Everything runs in the browser, and nothing you paste leaves your device."

**1:45 Close.** "ScamSense: see the red flags before you click."
