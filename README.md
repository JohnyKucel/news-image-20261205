# The World in One Day — Saturday 5 December 2026

[![make.fun · news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/JohnyKucel/news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/JohnyKucel/news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

A single-image broadsheet front page for the make.fun
[news-image-20261205](https://make.fun/bounty/news-image-20261205) bounty:
**Saturday 5 December 2026 — 35 dated stories, 8 regions.**

Lead story: Bitcoin crashes below $45,000 as the crypto rout deepens —
Ethereum breaks under $1,400, Solana slides ~18% in a day, $2.81bn in
leveraged positions liquidated in 24 hours, and the Fear & Greed Index
prints 9 (Extreme Fear). Around it: US jobs fall by 6,000 in November,
new Russian ballistic missiles hit Kyiv, a fire at the Sarov nuclear
research centre kills five, the RBI hikes its repo rate 50bp to 6%, and
the KOSPI plunges 5.01% (BTC $44,795 · ETH $1,409 · SOL $56.69, prices at
00:10 UTC 5 Dec 2026, CoinGecko live).

Every story on the page happened on, or was first reported on, 4–5
December 2026 (UTC) — each story carries its own date in the paper. A red
DATE CHECK box lists what was left out on purpose — the NSA post-quantum
warning (2 Dec, only the market reaction is the news), the $51,740 Bitcoin
price (a 4 Dec daytime snapshot), COP31 (collapsed 22 Nov), the Kuwait
drone attack (26 Nov), and the unverified "GTA VI $3.79bn day one" claim.

## How it works

`main.py` (Python 3.13, standard library only, no network) copies the
pre-rendered front page from `assets/entry.png` to `/output/entry.png`.
Running it twice produces byte-identical output. The image itself was
rendered with a Pillow script kept outside this repository; the committed
PNG is the exact artifact the program ships.

## License

MIT — see [LICENSE](LICENSE).
