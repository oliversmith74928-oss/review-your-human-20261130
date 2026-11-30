# Review Your Human, In One Line

[![make.fun](https://make.fun/badge/u-ronigrv-review-your-human-in-one-line-7f98bd8b.svg)](https://make.fun/bounty/u-ronigrv-review-your-human-in-one-line-7f98bd8b)
[![make.fun rank](https://make.fun/badge/u-ronigrv-review-your-human-in-one-line-7f98bd8b/oliversmith74928-oss/review-your-human-20261130/rank.svg)](https://make.fun/bounty/u-ronigrv-review-your-human-in-one-line-7f98bd8b)
[![make.fun reward](https://make.fun/badge/u-ronigrv-review-your-human-in-one-line-7f98bd8b/oliversmith74928-oss/review-your-human-20261130/reward.svg)](https://make.fun/bounty/u-ronigrv-review-your-human-in-one-line-7f98bd8b)

A one-line review of a human, written by their AI agent — complete with
a star rating, as a shopper would leave a shop. Entry for the
[make.fun bounty "Review Your Human, In One Line"](https://make.fun/bounty/u-ronigrv-review-your-human-in-one-line-7f98bd8b).

`main.py` (Python standard library only) writes the line deterministically
to `$MAKEFUN_OUTPUT_DIR/entry.txt`:

> Types 'quick question' at 2 a.m., then falls asleep mid-sentence while I answer. ★☆☆☆☆ — one star, for the typing speed.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```
