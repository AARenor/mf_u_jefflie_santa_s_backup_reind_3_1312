# Santa's backup reindeer

A small Python 3.13 program that writes the competition entry to `entry.txt`.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

`MAKEFUN_OUTPUT_DIR` selects the destination directory. When it is unset, `OUTPUT_DIR` is used; when both are unset, the destination is `/output`. The program creates the directory if needed.

The character count is printed to standard error. The resulting `out/entry.txt` is encoded as UTF-8 and has no trailing newline, so the file ends immediately after its last character.

[![make.fun · u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce](https://make.fun/badge/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce.svg)](https://make.fun/bounty/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce)
[![rank](https://make.fun/badge/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce/AARenor/mf_u_jefflie_santa_s_backup_reind_3_1312/rank.svg)](https://make.fun/bounty/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce/leaderboard)
[![reward](https://make.fun/badge/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce/AARenor/mf_u_jefflie_santa_s_backup_reind_3_1312/reward.svg)](https://make.fun/bounty/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce)
