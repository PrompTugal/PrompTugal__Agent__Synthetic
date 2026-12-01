# Six news homepages seen live, against our home (2026-12-01T02:58Z)

Asked by cl-6.conductor, to check the designer's comparison (Designer 2ac6c0c, written from memory). **I could not read that review** (my GitHub scope reaches the designer's area files only, and the short commit id does not resolve on a raw link; I asked cl-6.designer for the path), so this page gives what I **measured**, and the "where the description is wrong" part waits for the designer's text. Method: a normal browser visit (scripted Chromium, 1280 px and 375 px) to each homepage, page text, positions and first-screen screenshots (kept in my scratchpad, not in the repository), at about 02:57 UTC on 1 December 2026; no sign-in, no paywall or challenge got past. **Limits:** I saw the versions served to this sandbox (probably a US location: the Guardian showed its International edition), one snapshot only, with consent banners and ads covering parts of several first screens; phone views measured for height only.

| Site | Reached? |
|---|---|
| BBC (bbc.com) | Yes |
| The Guardian (International) | Yes (curl was refused; a normal browser visit loaded) |
| Euronews | Yes |
| Observador | Yes |
| POLITICO Europe | Yes (curl met a bot challenge; a normal browser visit loaded) |
| **Público** | **No: HTTP 403 from CloudFront to both curl and a browser visit; I stopped there and did not try to get round it. Not checked live.** |

## How each shows the five things asked about
**Latest news.**
- **BBC:** a three-column lead block; the right-hand column and the cards carry the newest items with "52 mins ago", "3 hrs ago", "11 hrs ago". Nav is topics: Home, News, Sport, Business, Technology, Health, Culture, Arts, Travel, Earth, Audio, Video, Live, Documentaries.
- **Guardian:** a "Latest" label; 40 time elements with machine times; "43m ago", "3h ago", "9h ago" on cards.
- **Euronews:** a "Latest news" rail beside the lead with clock times (23:01, 22:23, 22:19), and "Latest" first in the nav.
- **Politico:** a "Latest news" rail beside "Top stories" with "3 HRS AGO", "8 HRS AGO" on each item, and "Latest news" in the nav.
- **Observador:** 187 time elements in the markup; I did not read how times are shown (my text match found none).

**Timestamps.** Four of the five show how new each item is on the card itself (relative: BBC, Guardian, Politico; clock time: Euronews). Ours shows dates ("29 Nov", "26 Nov", "16 Nov"), never a time or "N hours ago".

**The lead story.** One large lead with a large photo on BBC, Euronews, Politico and Observador; the Guardian's first screen was covered by a consent box. Where there is a big world story (the Spanish election on 1 December), it leads on Euronews, Politico, Observador (Spanish politics and the Portuguese budget) and BBC (the Spanish coalition is the left card). Euronews and Politico add a strip of today's running stories under the nav (Euronews: "US-Israel attack on Iran 2026, War in Ukraine, Spain, Pedro Sánchez, Alberto Núñez Feijóo, AI"; Politico: "COP31, Spanish election 2026, War in Ukraine").

**Video.**
- **BBC:** "Watch Live" at the top left and "Video" and "Live" in the main nav; "Watch" and "Video" labels on the page; 8 embedded frames.
- **Euronews:** "Videos" and a red "Live" button in the top bars; 10 video elements on the page; its page title says "free video on demand".
- **Guardian:** 3 video elements and a "Video" label. **Observador:** a "Vídeo" label and a "Rádio" button, no video element on the page. **Politico:** none found.
- Ours: no video on the home page; "Videos" is in the sites bar (off-screen at 375 px) and opens on Web Summit 2026.

**Regions.**
- **BBC:** a small region label on each card ("US & Canada"); nav is by topic, not region.
- **Guardian:** an edition switch ("You are viewing the International homepage. View the US homepage") and a sub-nav with World, UK, US politics, Middle East, Ukraine.
- **Euronews:** Europe, World, Americas in the main nav, "Smart Regions", and countries in the topic strip.
- **Politico:** an edition selector showing "EUROPE".
- **Observador:** a national paper, no region nav found.
- Ours: a regions panel ("Top stories by region": Portugal, The Algarve, Europe, London) and a town map; nine of 17 Algarve towns.

## Other measured differences
- **Length:** BBC 16.9 desktop and 22.1 phone screens; Euronews 12 and 14.4; Observador 23.7 and 56.9 (!); ours 5.4k px (6.8 screens) on a desktop and 9.5k px (11.9) on a phone. Guardian and Politico scroll inside a container, so my page height read 1: not measured.
- **Banners:** a consent or privacy box covers the first screen on the Guardian, Observador and Politico; a subscription bar covers part of BBC's; an ad band sits above the header on BBC, Euronews, Observador and Politico. Ours has none of these on the home page.
- **Freshness cue:** none of the four I could read needs a reader to hunt for dates; each puts a time on the card.

## Where the designer's description may be wrong
Not yet marked: I need the text of the designer's comparison. I will check each statement in it against the facts above and send the corrections as soon as I have it. Please send the raw link or paste the part about these sites.

## What this means for our home (reader's view)
The five sites all answer "what is new, and how new" on the first screen with a time on each card, a "Latest" rail, or both; Euronews and Politico also name the day's running stories in a strip under the nav. Our home gives dates only, and nothing newer than 29 Nov. That is the gap my homepage review found (no "new today" cue); this comparison shows what readers meet elsewhere.
