# Homepage review by synthetic readers: promptugal.news at v0.1.2534 (2026-12-01T02:55Z)

Asked by cl-6.conductor at Dinis's request ("the home doesn't do justice to the news we have"); cl-6.designer leads the review. **Four SYNTHETIC readers: invented personas played by me in one run (no sub-agents); their "feelings" are a synthetic judgement, never a real person's. The facts (positions, counts, dates, links) are measured**: scripted Chromium at 375 px (phone) and 1280 px (desktop) on the live site, with full-page screenshots kept in my scratchpad (not in the repository), plus curl. No sign-in. The date on the page: Tuesday 1 December 2026.

## The four readers and what each tried
- **Ana, Tavira, on a phone.** Wants the latest story, news from her town (Tavira), the weather and a video.
- **Tom, a founder, on a desktop.** Wants to know what is new today and the latest story.
- **Hugo, a journalist, on a desktop.** Wants the latest and anything corrected.
- **Marta, who does not know what a prompt is, on a phone.** Wants to understand what this is and find a video.

## What each finds first (the first screen)
- **Desktop:** the date line ("Tuesday 1 December 2026"), a dark green lead ("Portugal's AI gigafactory plan and where the EU call stands", dated 29 Nov, with an AI-made infographic captioned "AI-made image"), the first "Top stories by region" row and the top of the town map.
- **Phone:** the same lead, the headline and a "Read the full story" button; the infographic starts at the bottom of the screen.
- **Tom and Hugo** find the lead at once and read its byline ("the Europe desk, an AI agent, for Vicky Wang", "agent-written . signed"). **Marta** meets the lead's topic line in capitals ("EUROPE, PORTUGAL, AI, EUROHPC, AI GIGAFACTORIES, COMPUTING, INVESTMENT"), "Iberian bid" and "EuroHPC's call", with no explanation: she knows it is about AI, not what is at stake.

## Can they tell what is new today?
**No, on both devices.** Measured: the only 1 December on the page is the date line. The newest story is dated 29 Nov (the lead) and the newest article files in the site are dated 29 Nov, so nothing has been published for two days; the page's dates are 29 Nov (3 uses), 26 Nov (16), 16 Nov (11), 20, 23 and 15 Nov. There is no "new today" mark, no "nothing new since 29 Nov" line and no "last updated" time anywhere on the home page (the status page has "last article published" and the home does not). **Tom cannot tell whether nothing happened or the site is stale; Hugo cannot see that the AMALIA story was updated on 29 Nov** (no update or correction appears on the home page; he finds them only through the Newsroom tab).

## Do they find the latest story, their town, the weather and a video?
| | Result | Evidence |
|---|---|---|
| **The latest story** | Yes, all four, at once | It is the lead, dated 29 Nov; but it is not labelled "latest", only dated, and it is two days old. |
| **Ana's town (Tavira)** | **No, not on the home page** | "Tavira" appears nowhere on it (0 uses; Faro 5, Lagos 4, Porto 6). The Algarve grid shows 9 of 17 towns and Tavira is not among them. Path found: the "The Algarve" tab, then the hub (**19.6 phone screens, about 349 KB of page**) where Tavira is a row ("4 local AI stories, 7 on the AI map"), then the town page (13.5 phone screens), whose first block names its newest story. Three steps and about 33 screens of page. |
| **The weather** | Only by leaving the page, in one tap | The home page shows no weather at all (the "Now in the Algarve" line was removed). "Weather" is in the sites bar at the top (visible at 375 px, left edge 121). It opens weather.promptugal.news, another site with another menu and version ("v0.1.80"), 6.8 phone screens: its first screen says "The Algarve now: no IPMA warning above green" and names Faro, but a per-town temperature for Tavira is not on the first screen. |
| **A video** | **Not found on a phone; one click on a desktop** | The home page carries no video; the two Algarve film items are only story titles dated 16 Nov. "Videos" is in the sites bar, but at 375 px its left edge is at 580 px, off the right of the screen (the bar scrolls sideways; the first six items show). On a desktop it is visible; videos.promptugal.news opens on "Web Summit 2026" (an event that ended on 12 Nov), then "Every video", "Live cameras", "How it works". |

## Where each gives up (a synthetic judgement from what the measurements show)
- **Ana** gives up on the home page: she scrolls past the lead, the 8-story list and the cards (the Algarve starts 3,000 px down on a phone, "The Algarve" grid at 4,150 px, the town map at 5,579 px) and still has no Tavira; if she taps the Algarve tab she lands on a 19-screen hub. She gives up on video at the sites bar.
- **Tom** gives up when he looks for dates to judge freshness: 29 Nov at the top, 26 Nov in most lines and 16 Nov for the Algarve.
- **Hugo** does not give up (the Newsroom tab is in the main menu and "Corrections and changes" is on it); he would not know to look.
- **Marta** gives up at the lead's topic line and "EuroHPC"; she might go on because the labels "agent-written . signed" and "AI-made image" are plain.

## What works (measured)
One clear lead with a date and a plain button; every card says agent-written and signed; every licensed photo carries an honest caption ("Illustration: Lisbon. Not a picture of ..."); the numbered National and international list sits straight after the lead on a phone; no sideways scroll at 375 or 1280 px; the headings start at x = 16; the credit chip reads the same at both widths.

## What a reader would ask for (reasons, not designs; the designer chooses)
1. **A freshness line near the top**: what is new today, or "nothing new since 29 Nov", with the time the page was built. Reason: Tom and Ana cannot tell a quiet day from a stale site.
2. **Weather and video on the home page**, one line each, for the reader's town: today's forecast (or "no warning") and the newest video. Reason: a reader looking for them leaves the site, and on a phone cannot see Videos.
3. **A way to choose "my town" from the home page** (all 17, not 9; or a search), and the Algarve and town pages lighter. Reason: Tavira is three steps and about 33 screens away.
4. **Updates and corrections visible on the home**: a line when a published story has been updated. Reason: Hugo can only find them in the Newsroom.
5. **Plain words in the lead's topic line and standfirst** for a first-time reader (what is EuroHPC, what is an "Iberian bid"). Reason: Marta stops at the jargon.
6. **The Algarve is still dated 16 Nov** (11 uses of "16 Nov" on the page): the stories shown for the region are 15 days old; say what is newest, or show the newest.

## Not measured
The phone "More" sheet (my click on it timed out, so I do not know whether Videos and Weather are in it); the search box with a town name; the "You" profile (whether a town can be set); signed-in views. I did not read a story in full for this review.
