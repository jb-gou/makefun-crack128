# crack128 — fastest 128-bit integer factorization (Python)

[![make.fun · u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![rank](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/jb-gou/makefun-crack128/rank.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![reward](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/jb-gou/makefun-crack128/reward.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)

Entry for the make.fun bounty: https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb

Reads integers from `/input/<id>.in`, writes their prime factorizations to
`/output/<id>.out`.

Algorithm: small-prime stripping via primorial gcd batches, deterministic
Miller-Rabin (Sinclair bases, exact below 2^64), and Pollard-Brent rho with
batched gcd. Fully deterministic: identical output on repeated runs.

License: MIT (see LICENSE).
