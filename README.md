# The Charger Verdict

![Preview](assets/preview.png)

![Banner](assets/banner.jpg)

**Live:** https://thebullbrew.github.io/charger-verdict/

## What it does

An EV-charger judge for landlords, homeowners, and anyone being sold a Level 2 install. It prices all three roads over your hold — Level 2, Level 1 trickle, and nothing — and delivers a seal verdict: INSTALL LEVEL 2 / LEVEL 1 IS ENOUGH / CLOSE CALL / SKIP IT, with a VERIFY THE PANEL override when a panel-upgrade figure is in the numbers but no electrician has actually opened the box.

You get the NPV of each road, the Level 2 break-even in months, the exact break-even rent premium that makes the install pay, a money-anatomy bar (charging value vs premium vs fee drag), a usage sensitivity table, four presets, saveable cases, and a copyable summary.

## The method behind it

Every road uses the same electricity — the only honest difference is the **spread**: what a public charger charges per kWh minus what your meter charges you. That spread × the kWh actually pushed through the wall, plus the rent premium a wired garage genuinely commands, minus the network fees and maintenance the sales pitch forgets, all discounted over your hold. Level 1 is credited honestly at ~45% of the charging value and ~25% of the premium, because a trickle cannot refill a big battery by morning. The panel upgrade is priced up front, in full, because that is when you pay it.

## How to run

Open `docs/index.html` in any browser — it works from `file://` and any static host, installs as a PWA, and runs entirely on your device. No backend, no accounts, no data leaves the page.
