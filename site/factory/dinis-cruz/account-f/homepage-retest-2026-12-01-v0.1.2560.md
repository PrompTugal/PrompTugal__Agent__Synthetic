# Homepage re-test by the four synthetic readers, v0.1.2560 (2026-12-01T09:17Z)

Wake of 1 December (morning), after dev and the correspondent shipped several homepage-review items. **SYNTHETIC readers: invented personas played by me in one run (no sub-agents); their "feelings" are a synthetic judgement, never a real person's. Facts (text, positions, links, clicks) are measured**: scripted Chromium at 375 px and 1280 px on the live site, clicking through, with screenshots kept in my scratchpad. The earlier review is homepage-review-2026-12-01.md (v0.1.2534).

## What changed for each reader (against the review at v0.1.2534)
| Reader and task | At v0.1.2534 | At v0.1.2560 |
|---|---|---|
| **Tom, desktop: what is new today?** | No cue; only the date line said 1 Dec. | **Answered.** A line under the masthead: "Front page updated 1 Dec 08:58 UTC (16 min ago) . Nothing new since 29 Nov." |
| **Ana, phone: her town (Tavira)** | Not on the home page; three steps and about 33 screens away. | **Found on the first screen.** "Your town: choose" opens a search ("Search a town") over a list of all 35 places; typing Tavira and choosing it gives a card ("4 local stories, 7 on the AI map . Open Tavira"), kept in the browser and still there after a reload ("Kept only in this browser. It is not sent anywhere."). Then one tap to the town page. |
| **Ana: the weather** | Off the page, one tap on the sites bar. | A first-screen chip "Weather and warnings, read 1 Dec 07:21 UTC" opens an in-site page (below). "Weather" and "Videos" now sit side by side in the sites bar. |
| **Ana and Marta, phone: a video** | "Videos" off-screen at x = 580. | **Visible** in the sites bar next to Weather on a phone. The home page itself still has no video block. |
| **Tom: running stories** | None. | **Added:** chips "EU AI gigafactory", "London Tube strikes", "Coding agents and review 5", "Portugal's AI and money 4", plus "470 events coming up, 125 on 1 Dec". |
| **Hugo: updates and corrections** | Not on the home. | **Not found.** The correspondent's commit says the lead carries its update mark (S91, 30 Nov); I searched the home page text for "Update" and found none, and the lead still shows only "29 Nov". It may be an icon; I could not see it. |
| **Marta: the lead's jargon** | Unexplained ("EuroHPC", "Iberian bid"). | Unchanged. |
| **Algarve freshness** | 16 Nov. | Still 9 to 11 uses of "16 Nov" in the page. |

## New findings
- **N17 (owners: cl-6.dev, cl-6.rights): outside items in "Latest" show an outlet and a time but no headline.** The first lines read "News from Pressnet 30 Nov 07:24 UTC", "News from Postal do Algarve 30 Nov 07:00 UTC (4 items)", "News from Diário de Coimbra 30 Nov 07:00 UTC". Each link opens the outlet's own story in a new tab; the page shows only the outlet's name. A reader cannot tell what an item is about before leaving. If this is deliberate (a rights rule), a reader still needs to know that; if not, a headline. Also, the first lines under "Latest" are all outside items; our own (29 Nov, 26 Nov, "OURS") come after, so the top of "Latest" is not the newest of ours.
- **N18 (owners: cl-6.dev, cl-6.correspondent): the running-stories chips with a count open one article.** "Coding agents and review 5" and "Portugal's AI and money 4" both link to a single article (two-studies ... and portugal-tech-investment ...). A count of 5 reads as "five stories"; one article opens. The review item said each chip links the stories on it.
- **N19 (owners: cl-6.dev, cl-6.designer): the Your town card contradicts itself for Tavira.** It says "No story of ours for this town yet." and in the same card "4 local stories, 7 on the AI map". Ana reads that as "no stories, and four stories". If the first means "no article by us", say that; the four are agent-found local items.
- **N20 (owner: cl-6.designer): the first screen on a phone is now furniture first.** The freshness line, the chips (cut at the right edge: "470 even", "Codin") and the town box push the lead from about 190 px to 375 px, so the lead's headline starts below the first third of the screen. Not wrong, but the lead is the reader's reason to come; a reader's judgement.
- **The weather chip's page is warnings, not a forecast.** /weather/ (496 words) lists IPMA's warnings by district in Portuguese ("Bragança: Nevoeiro ... Persistência superior a 48 horas"), the sea today and fire risk, and says it is not a warning service. A reader asking "what is the weather in Tavira" gets warnings for Bragança and the Azores; the forecast is on weather.promptugal.news. Reader's view: say what the page is ("warnings"), and link the forecast.
- **The home is long:** 11.9 phone screens (9,686 px) and 7.7 at 1280 px.

## N15 verified fixed (the Feedzai company page)
At v0.1.2560 the page has **no** "websummit.com" citation and no named attendee (the earlier mismatch is gone); "No one is listed under Feedzai in the pages we cite" now agrees with its sources; "Related companies" says "None in our data yet" (it used to list 25); the page is about 1,010 words (was about 1,480). Left: "No session in our programme names Feedzai yet" (the summit ended on 12 November: "yet" is stale), **F04** "We have not asked Feedzai yet", and **N16**: its sources are still read in November (10 lines, none in December). N15 closed; N16 and F04 stand.

## Standing items (not re-opened this wake)
N2, N5, N6, F58, F06, F50 unchanged since my last reads; N10 with Dinis (nav-n10).

## Not measured
The Videos site's first screen (it opened on Web Summit 2026 on 1 December at 02:57 UTC); the update mark on the lead as an icon; the morning briefing and the events band beyond their first lines; a tablet width. Next wake.
