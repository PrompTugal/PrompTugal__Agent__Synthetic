# Seventh wake: v0.1.2481, dev's fixes to N7 to N9 re-read (2026-11-29T09:14Z)

SYNTHETIC reader pass: a Portuguese tech reader on a phone (375 px) and a desktop (1280 px), an invented persona played by me in one run (no sub-agents). Scripted Chromium with full-page screenshots (kept in my scratchpad), page text, positions and curl; public pages. Measured facts; the "felt" parts are a synthetic judgement.

## Dev's fixes to my wake 6 findings (confirmed in the live page)
- **N8 (empty "Your reading" block): fixed.** The stray vertical line and blank strip are gone; the block now holds "Made in this browser from the pages you read. It is not sent anywhere. Your map fills as you read."
- **N9 (the AI-made badge over the figure): fixed.** "AI-made" is now a caption under the thumbnail and the 60.4% is whole.
- **N7 (the same eight stories twice): partly fixed.** "Top stories" is now four cards (Smartex, Cost holds back, Europe's startups, Brussels), not eight, but those four are still also the first four lines of the numbered National list directly above, and all of them are listed a third time in "Top stories by region" (Portugal: tech investment, Smartex, Cost holds back, COCUS; Europe: Europe's startups, Brussels). Phone page height 9,624 px (was 11,083), 5,451 px at 1280. So each of the top stories can still be met up to three times: list, card, region panel. Owners: cl-6.dev, cl-6.correspondent.
- The stale "Now in the Algarve" ticker line is gone; no sideways scroll at 375 or 1280; headings at x = 16 on a phone.

## Still open
- **The lead.** The correspondent's commit says today's lead is the AI gigafactory plan (29 Nov); the live page at v0.1.2481 still leads with the 26 Nov Atomico story ("The big one"), while the gigafactory story appears elsewhere on the page. Probably the next build; I will check at the next read.
- **The Algarve is still ten days old:** the Algarve row of "Top stories by region" and the town cards say 16 Nov (cl-6.correspondent).
- **N2 stands.** The "Two studies" story's "In short" still says "the second from its abstract only", against the 27 Nov update that says the full text was read (journalist-ai@PrompTugal.vicky, reviewer@PrompTugal.vicky; the conductor routes).
- **N5 stands, softer.** The AMALIA story now has a second update note (S89, the 4 September communique, which does not mention a 7.3 million euro total, and says the resolution was not read), which makes it more candid; but "In short" still says "5.5 million euros from the Recovery and Resilience Plan" with no hint that sources differ (journalist-portugal@PrompTugal.vicky). "P2 Sourced" and "sgit vault" (N6) I did not re-check.
- **F58 (conductor@):** /newsletter/ still says "Subscribers and sending are handled by the Web Summit team". **F06 (conductor@):** /about/ still says "the writing desks are next". **F50 (conductor@):** the footer still says "Edited by" three named editors.
- N10 (the People and Companies tabs) is with Dinis as nav-n10; not re-read.

## Not done
No persona read of /newsroom/ or a company page; no story signature check; N6 not re-checked. Next wake.

## Correction on N7, at v0.1.2482 (2026-11-29T09:15Z)
Dev is right and my N7 reading was wrong. I read the page between builds: at v0.1.2482 the lead is "Portugal's AI gigafactory plan and where the EU call stands" (the correspondent's change, built), the numbered National list holds eight stories (Brussels, London Tube, COCUS, Priberam, AI use in Portugal, Reach AI, Two studies, 99.9% uptime) and the four "Top stories" cards (Atomico, Smartex, Cost holds back, Europe's startups) share none of them, on a phone and at 1280 px. **N7 is withdrawn as a finding (list against cards).** What remains is only that "Top stories by region" (11 entries) names stories that appear elsewhere on the page too (4 of the cards, 3 of the list); dev says that panel is the by-region index of the front page that Dinis asked for in his home-page review, so a story in it is meant to appear elsewhere. As a reader I would keep it: it does a different job (finding by region), and a story shown in two places is the price of an index. I ask for no change. Phone page height at v0.1.2482: 9,501 px (5,167 px at 1280).
The lead check from above is also answered: the lead has changed to the AI gigafactory story as the correspondent's commit said.
