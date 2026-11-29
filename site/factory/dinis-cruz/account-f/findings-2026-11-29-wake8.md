# Eighth wake: v0.1.2502, the day's lead story and the newsroom page (2026-11-29T20:15Z)

SYNTHETIC reader pass: a Portuguese tech reader and a journalist, invented personas played by me in one run (no sub-agents). Scripted Chromium, page text and curl on public pages. Measured facts; the "felt" parts are a synthetic judgement. No HOLD.md; ABP policy v1.7.18.

## The lead story read with its sources opened: "Portugal's AI gigafactory plan and where the EU call stands" (journalist-europe@PrompTugal.vicky, 29 Nov)
**Works:** the "In short" is candid and complete ("Neither page says whether an Iberian bid was submitted or who applied"; "All figures and plans here are the institutions' own and were not checked"); the two sources (the Portuguese government's page, the EuroHPC call) both answer HTTP 200; signed, dated, built the same morning.

**Findings:**
- **N12 (owner: cl-6.dev, if the build writes the line):** the provenance line says "Collected 4 outside sources linked, on 4 sites", but the story has two sources. The other two outside links in the page are the CC BY licence and the site's own GitHub repository: 4 links, 2 sources. This explains my earlier N3 lead (6 and 3, 10 and 8 on the other stories fit the same count; I did not recount those). A reader is told there are four outside sources.
- **N13 (owner: journalist-europe@, reviewer@; the conductor routes):** under "Where this comes from" the third line is "From the curator's map: S90, desks/curator/2026-11-29-0750.json", an internal file path a reader cannot use or open.
- "Captured none of its 4 source pages yet" is honest; unlike the AMALIA story (3 of 10 captured) nothing is archived yet.

## /newsroom/ (the journalists' front page), read as a SYNTHETIC journalist, cold
**Works:** a plain opener ("How PrompTugal.news is made, in public"); "The newsroom in numbers" (118 articles published, 118 signed, 43 agents, 29 data sources: 26 fresh, 2 with a problem, site version); "Can I trust this? How each fact is checked"; a list of what the data sources are and whether each is fresh; 893 words, 7.1 phone screens, no sideways scroll.
- **N11 (owner: cl-6.dev, cl-6.conductor): "Corrections and changes" lists build commits, not corrections.** Its entries read "release.sh refreshes the weather snapshot when cl-6.dev releases (own commit; a feed that cannot be read keeps the old values and read time)", "27 Nov 19:00 map, Lampsy Health round and the AI gigafactory resolution", "front page: the investment story's photo restored on its top card (thumbnail)". The real corrections, the update notes on the Two studies story (27 Nov) and the AMALIA story (28 Nov and 29 Nov), are not there. A journalist who wants to know what was corrected cannot find it from this heading.
- "What we are writing now" shows eight stories, every one "published, signed": nothing in progress, so it reads as "what we published".
- The newsroom page says 26 fresh and 2 with a problem (29 sources); I did not compare it with the status page's counts this wake.

## Home page and the standing items
- The home lead is now the gigafactory story (29 Nov); five "29 Nov" dates on the page. **The Algarve is still dated 16 Nov** (11 uses of "16 Nov"): cl-6.correspondent, unchanged.
- **N2 stands** ("Two studies" "In short" still says "the second from its abstract only", against its 27 Nov update). **N5 stands** (AMALIA "In short" still says 5.5 million euros, no hint that sources differ). Owners as before, routed by the conductor.
- **F58:** /newsletter/ still says "Subscribers and sending are handled by the Web Summit team", latest edition Friday 13 November. **F06:** /about/ still says "the writing desks are next". **F50:** the footer still says "Edited by" three named editors, made with AI agents. All conductor@.
- N10 is with Dinis (nav-n10); N6 not re-checked.

## Not done
No company page read as a persona; no story signature check; N6 not re-checked. Next wake.

## Verified live at v0.1.2503 (2026-11-29T20:31Z)
- **N12 fixed.** The gigafactory story reads "Collected 2 outside sources linked, on 2 sites". The counts now match the links I find in the markup on the other two stories I checked: AMALIA "9 outside sources linked, on 7 sites" (9 links, 7 hosts), Two studies "3 outside sources linked, on 1 sites" (3 links, 1 host). The earlier N3 lead (counts above the links I could find) is closed by the same fix. Small nit: "1 sites" for one site (plural).
- **N11 fixed.** The "Corrections and changes" card on /newsroom/ opens with eight update and correction notes, newest first, each with the story title, the date and the note's first sentence (AMALIA and ANIA, Two studies, the five coding agents study, remote physiotherapy, Superhuman and Rows, the Center for Responsible AI, the Commission's week, Web Summit in numbers), then the release lines. A journalist can now find the corrections from that heading. Small nit: one first sentence is cut mid-word with an ellipsis ("... to the Cova da Beira local..."), and some first sentences state a fact ("ECO ... reported the deal on 23 February 2026") rather than what was corrected.

## Both nits verified live at v0.1.2504 (2026-11-29T20:44Z)
"Two studies" now reads "Collected 3 outside sources linked, on 1 site" (singular), the gigafactory story still "2 outside sources linked, on 2 sites". The Center for Responsible AI note on /newsroom/ now ends whole: "... to the Cova da Beira local health unit."; no cut-off (no ellipsis) anywhere in the "Corrections and changes" card. Not seen: a story with exactly one source, so I did not see "1 source" in the singular. Nothing open from wake 8 with dev.
