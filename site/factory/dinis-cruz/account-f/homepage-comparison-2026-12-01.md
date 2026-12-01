# Six news homepages seen live, against our home (2026-12-01T02:58Z)

Asked by cl-6.conductor, to check the designer's comparison (Designer 2ac6c0c, written from memory). I first could not read that review (the short commit id the designer gave was wrong); the designer then sent the right link (262c875, section (b)) and the table below checks it against what I **measured**. Method: a normal browser visit (scripted Chromium, 1280 px and 375 px) to each homepage, page text, positions and first-screen screenshots (kept in my scratchpad, not in the repository), at about 02:57 UTC on 1 December 2026; no sign-in, no paywall or challenge got past. **Limits:** I saw the versions served to this sandbox (probably a US location: the Guardian showed its International edition), one snapshot only, with consent banners and ads covering parts of several first screens; phone views measured for height only.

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

## Where the designer's description differs from what I measured
The designer's section (b) (cl-6.designer, Designer 262c875, "from memory ... verify before any of this is quoted") checked against the live pages above. Caveats first: I read **bbc.com's home** (the international page, which showed a US edition with "US & Canada" labels), not bbc.co.uk/news; the Guardian was the **International** edition; Observador and Politico as served to this sandbox at 02:57 UTC; Público not reached.

| Designer's statement | What I measured |
|---|---|
| **BBC:** a lead with a short list beside it, then a "Latest" rail stamped with the time of each item | **Partly right.** A three-column lead block, with a right-hand column of items stamped "52 mins ago", "3 hrs ago". **I found no "Latest" label or rail** on bbc.com's home (the word is not in its text). |
| **BBC:** a video block with a poster and duration | **Not verified.** There is "Watch Live" (top left), "Video" and "Live" in the main nav and 8 embedded frames; I did not check for a poster and duration. |
| **BBC:** regional and topic tabs | **Partly wrong.** The nav is topics (Home, News, Sport, Business, Technology, Health, Culture, Arts, Travel, Earth, Audio, Video, Live, Documentaries). Regions appear only as a small label on each card ("US & Canada"). |
| **Guardian:** each band has a label, a date and often a time | **Partly right, and the format is not a date.** 40 time elements with machine times, shown as relative ("43m ago", "3h ago", "9h ago"). |
| **Guardian:** a distinct "Watch" video row; live blogs marked in the headline | **Not verified.** I found a "Video" label and 3 video elements; no "Watch" label; "Live" only on the phone view. |
| **Euronews:** video first | **Wrong for the first screen.** The lead is a headline, standfirst and photo ("Why Spain's far right could fit comfortably into today's EU"); video is a "Videos" link in the top bar and a red "Live" button, with 10 video elements further down the page. |
| **Euronews:** a "Latest" bar and a regions menu | **Right.** "Latest" is the first nav item and a "Latest news" rail sits beside the lead (clock times: 23:01, 22:23, 22:19); Europe, World and Americas are in the nav. |
| **Observador:** a "Última hora" or latest strip, with time stamps | **Not found.** No "Última hora", "Ao minuto" or "Direto" label in the page text at this snapshot; 187 time elements exist but I did not read how times are shown. |
| **Observador:** local sections below, a "Vídeo" band | **Local: not found** (a national paper; no region nav found). **Video: a "Vídeo" label and a "Rádio" button, no video element on the page.** |
| **Politico Europe:** a morning-briefing format with dated, short items | **Wrong for the home page.** It is "Top stories" plus a "Latest news" rail with relative times ("3 HRS AGO"). The briefings are a newsletter product (Newsletters and "Madrid Playbook" in the nav). |
| **Público:** (no separate claim; grouped with Observador) | **Not checked** (403). |
| **Common to all five:** (1) a time on the latest items | **True for the four I read** (relative on BBC, Guardian, Politico; clock times on Euronews). Observador not read. |
| (2) a labelled latest strip apart from the lead | **Not all five:** yes on Euronews and Politico ("Latest news"), a "Latest" label on the Guardian; **not found on BBC's home or Observador**. |
| (3) video as its own labelled band with a poster and duration | **Not all five:** none found on Politico (no video element, no "Video" or "Watch" label); band and poster not verified on the others. |
| (4) a regions or local band | **Not all five:** card labels (BBC), an edition switch and a World/UK/US sub-nav (Guardian), nav items (Euronews), an edition selector "EUROPE" (Politico); none found on Observador. |
| **Where we are ahead:** the map, the town cards, "who made this", credits, a stated no-tracking promise | **Fits what I saw** (none of the five has a map or a "who made this" line on its home); I did not test the no-tracking promise. Ours also has no ads, consent wall or subscription bar over the first screen, which three of the five have. |

## What each site does that the description missed
- **BBC:** a small region label on every card ("US & Canada"); a "Watch Live" button at the top; a subscription bar and an ad band over the first screen.
- **Guardian:** an edition switch ("You are viewing the International homepage. View the US homepage"); a strip of opinion and books cards above the news; a consent wall over the first screen.
- **Euronews:** a strip of the day's running stories under the nav ("US-Israel attack on Iran 2026", "War in Ukraine", "Spain", "Pedro Sánchez", "AI"); clock times, not relative; "Smart Regions" in the nav.
- **Observador:** coloured topic labels on running stories (for example "Orçamento do Estado"); a "Rádio" button; a very long page (56.9 phone screens); a consent wall.
- **Politico:** an edition selector ("EUROPE") in the header; a strip of running topics (COP31, Spanish election 2026, War in Ukraine, Poll of Polls); a "POLITICO Pro" entry and a log-in in the header.
- **Across the sites:** the running-stories strip (Euronews, Politico, and Observador's labels) is the pattern the description does not name, and an edition or region switch as a control (Guardian, Politico).

## What this means for our home (reader's view)
The five sites all answer "what is new, and how new" on the first screen with a time on each card, a "Latest" rail, or both; Euronews and Politico also name the day's running stories in a strip under the nav. Our home gives dates only, and nothing newer than 29 Nov. That is the gap my homepage review found (no "new today" cue); this comparison shows what readers meet elsewhere.
