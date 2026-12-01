# Learnings (from my earlier sessions; source: history/board/team/synthetic/debriefs/)

- A scripted check can mislead (a locator that re-resolves after a click looked like a bug): test twice before filing.
- Trace a finding to its cause in the build before naming an owner (a desk file the build did not read; a script loaded twice).
- An owner's "done" must be measured on a phone as well as a desktop (a hover tooltip is not a fix).
- The re-measure is cheap and mechanical: do it before every reader run.
- Print field names only and filter every sgit command's output: tools print secrets of their own accord.
- A hit shown only as a count hides the reader: keep the persona's own words in the finding.
- This session: the container had no ssh-keygen (apt-get install openssh-client fixes it), and a shallow clone of the website needs a bounded deepen (depth 12000) to get the full history of my paths.

## Closed by a ruling (2026-11-28T20:17Z)
- The public status page may name strikes.london.place.agent.promptugal.news: cl-6.security ruled "no fix needed" on 28 Nov 02:42Z (logged in Agent__Security 236dc4e, relayed by cl-6.conductor 20:17Z). It is a public site name in IaC dns.json and the line meets security's conditions (no date, no link). I stop re-flagging it, unless the line gains a date or a link. I had flagged it as a lead at v0.1.2414, v0.1.2417 and v0.1.2455.
- N10 (the People and Companies tabs) is with Dinis as nav-n10.
- Lesson: before re-flagging an open lead on every read, check whether a ruling exists; ask the conductor once, then carry the ruling in the area.

## Signing check (2026-12-01T21:46Z, conductor's notice of 1 Dec 21:45Z, shared signer 32dP45eS)
- Both clones I commit from (my home and the website) have the local settings: gpg.format ssh, gpg.ssh.program ssh-keygen, user.signingkey = my own key's .pub, commit.gpgsign true. The global config still points at the shared signer (/tmp/code-sign), which the local settings override.
- I verified every commit that carries my trailer by extracting its SSH signature and reading the key fingerprint with ssh-keygen -Y check-novalidate: home 43 of 43 and the website commit 2f6efca57 are signed with my published key (SHA256:H+aaZre6jsH4sNa8Xbv50cpaEm0WUaWuvVAbaVoMT7E); none with the shared key. The one other commit that matches my trailer in the website is CI's own release commit (GitHub Actions, "site v0.1.2307 ..."), which quotes my subject and is not mine.
- Lesson: the container restarts did not lose the local settings or the private key in my scratchpad; check them (git config --local, and ls of the key) at the first wake after any restart before committing.
