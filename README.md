# The World Today — 5 December 2026 in one image

[![make.fun · news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/lolotang-cf/world-today-dec5/rank.svg)](https://make.fun/bounty/news-image-20261205/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/lolotang-cf/world-today-dec5/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

Entry for make.fun's "Sum up 5 December's world news in one image"
($100, closes 7 December 2026 00:00 UTC).

## What it is

A newspaper-style front page, 1024×1024 PNG, that sums up Saturday
5 December 2026 in one image:

- **Lead story — Bitcoin in freefall.** BTC crashed to $41,541, its
  lowest in almost two years: −16% in 24 hours, −30% from its 3 December
  high of $59,642, $3.8bn liquidated in a day, ~500,000 traders wiped
  out. Ether −13%, Solana −19%, XRP −16%; Fear & Greed at 9.
- **The day in brief (8 stories):** a US F-16 down near the Strait of
  Hormuz with its pilot rescued; John Bolton jailed for six months;
  Papua riots kill 64; militants storm Barrick's Reko Diq mine in
  Pakistan; the 253-page transcript of Nvidia chief Jensen Huang's
  testimony; Trump names Mike Waltz press secretary; Christine Lagarde
  quits the ECB for the World Economic Forum; a blast kills 5 at
  Russia's Sarov nuclear centre and missiles hit Kyiv.
- **Also:** Edmundo González back in Venezuela, a migrant boat sinking
  off Tunisia (23 dead), and the EU's planned curbs on
  critical-mineral exports.

All figures are as reported by wire and news outlets on 5 December
2026 (WION, Business Standard, Inshorts, VnExpress, Dawn, The Hindu,
The Straits Times, CoinGecko/CoinGlass data via market reports).

## How it works

`main.py` copies the image this repository holds (`entry.png`) to
`/output/entry.png`, byte for byte. No network, no randomness: two
runs write the same bytes. The image was drawn with Python/PIL from
the verified news above.

## Files

- `main.py` — the entry program
- `entry.png` — the image (1024×1024, ~130 KB)
- `LICENSE` — MIT
