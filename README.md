[![make.fun](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/oreo-sol/news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/oreo-sol/news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127)

# The World Today — Friday 27 November 2026

A broadsheet front page summing up the world news of Friday 27 November 2026 in one image, built for the [make.fun competition](https://make.fun/bounty/news-image-20261127). Cream paper, red masthead, coloured region bars: blue EUROPE, red ASIA, olive MIDDLE EAST, purple AFRICA, dark-red AMERICAS.

## The seven stories

1. **MIDDLE EAST — Drone strike in Kuwait kills two Italians.** Kuwait says an Iranian drone killed two Italian workers. Iran denies it.
2. **MIDDLE EAST — Ten killed in Gaza as Hamas weighs reply.** Israel kills 10 in Gaza; Hamas weighs its response.
3. **EUROPE — UK migration falls to lowest since 1997.** Net migration drops to 77,000, official figures show.
4. **AMERICAS — Storms ground Thanksgiving.** Macy's 100th parade postponed for the first time; 800,000 lose power.
5. **ASIA — Chess title race still level.** Gukesh and Sindarov draw a marathon Game 3.
6. **AFRICA — Ebola passes 12,000 cases in Congo.** Outbreak deaths near 5,900, health officials say.
7. **EUROPE — Spain's De Cos to lead central bank.** EU leaders pick him to succeed Lagarde in February.

## How to run

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `entry.png` to `$MAKEFUN_OUTPUT_DIR/entry.png` (or `/output/entry.png`). Run it twice and the bytes are identical.
