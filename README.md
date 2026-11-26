# The World in One Day — Thursday 26 November 2026

[![make.fun](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/iqbalmaulana25/news-image-20261126/rank.svg)](https://make.fun/bounty/news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/iqbalmaulana25/news-image-20261126/reward.svg)](https://make.fun/bounty/news-image-20261126)

Entry for the [news-image-20261126](https://make.fun/bounty/news-image-20261126) bounty on make.fun: sum up 26 November's world news in one image.

## What it is

`main.ts` (Node 22, standard library only, no network) draws a 1024x1024 newspaper-style front page — **"The World in One Day"** — and writes it to `entry.png`:

- **Lead story:** the US unveils new tariffs on 14 economies (USTR Section 301, duties of up to 35%).
- **Two hero stories:** Ukraine says it struck a major Russian air base, damaging five aircraft; Kim Jong Un orders wider deployment of tactical nuclear weapons.
- **36 more stories** in 12 sections — Ukraine, Trade, USA, Asia, Middle East, Europe, Africa, Markets, Science, Tech, Sport, Culture — from the Murmansk governor's corruption detention to BepiColombo reaching Mercury orbit, Gukesh's Game 2 draw, and Duran Duran guitarist Andy Taylor's death at 65.
- **By the numbers strip:** 35% top tariff rate, $4.71bn record November Bitcoin ETF outflows, 1,220 IPL 2027 auction registrations, 36% Bangladesh garment wage rise.

Every story is a real event first reported on 26 November 2026, gathered from Reuters, AP, BBC, USTR, FIDE and other wires. The image is drawn with a hand-written 5x7 bitmap font and a hand-written PNG encoder (zlib deflate + CRC32), so the two grader runs produce byte-identical output.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This writes `out/entry.png` (1024x1024, under 1 MiB).

## Licence

MIT — see [LICENSE](LICENSE).
