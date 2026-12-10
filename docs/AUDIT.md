# Repo audit and cleanup (branch `cleanup/audit`)

## Done in this branch
- Removed committed Python venv (773 files) plus `__pycache__`.
- Removed committed env files: `.env. local`, `apps/backend/.env`, `apps/backend/.env.production`, `apps/frontend/.env.production`, `apps/frontend/.env.development`. The last one exposed `NEXT_PUBLIC_ADMIN_PASSWORD` to every browser. `.env.production.vercel` is now `.env.production.vercel.example`.
- Removed `attached_assets/` (27 MB of image scratch, referenced nowhere).
- Removed stray `apps/backend/src/package-lock.json`.
- `.gitignore`: stopped ignoring `pnpm-lock.yaml` (builds must be reproducible), ignore venv/pycache/real env files.
- `partner-access` route: removed hardcoded partner API keys; now reads `PARTNERS_JSON` and fails closed.

## Still open (not fixed here, needs your decision)
1. Rotate anything that was ever real. Git history still contains the removed env files and keys. Placeholders looked fake, but verify MongoDB, JWT and Pi keys in your dashboards.
2. `apps/backend/ml/model_data.pkl` (7 MB) and `pickle.load` / `joblib.load` in the ML code: loading a tampered pickle is code execution. Keep it out of user-writable paths, or move to a safe format.
3. `SKIP_AUTH_IN_DEV` / `ENABLE_DEV_ROUTES` flags: confirm they are impossible to enable in production.
4. No lockfile exists. Run `pnpm install` once and commit `pnpm-lock.yaml`.
5. Three names for one product (flashscore--study-app, Sports Central, magajico). Pick one.
6. Pi withdrawals + Kids Mode + betting predictions: legal exposure. Needs a decision before launch, not code.
7. Fastify migration was done through auto-checkpoints with no tests proving parity. 58 `: any` usages, 9 `console.log` files.
8. `git gc` / history rewrite (221 MB .git) only after rotating secrets.

## What your sheets say the product actually is
Daily slip: pick sources (Statarea, Mybet, Clevertips, Forebet, Soccer Vista, Soccer Predict), grade by claimed % (home win/draw 68%+, away 65%+ over 0.5), assemble sections A/B/C plus correct score / HT-FT / Big GG / handicap 1.25, record odds and result, then roll the stake forward day by day (about 1.18 to 1.5 odds per leg, stake compounding week by week).

### The math that has to be in the app
- A leg at odds 1.18 breaks even at 1/1.18 = 84.7% win rate, before bookmaker margin. Your own sample (7 wins, 1 loss) is 87.5% on 8 picks: statistically indistinguishable from luck.
- Compounding the whole stake means one loss erases every prior win. Five legs at 90% each wins only 59% of the time.
- The honest feature is a ledger: log each pick with source, claimed %, odds, stake and result; compute per-source hit rate and calibration (does "93%" really win 93%?), and show whether any source beats breakeven over 200+ picks. If none does, the app should say so.

### Proposed schema
Pick { date, source, market, home, away, claimedProb, odds, stake, result } and Slip { date, picks[], stakeIn, payout }. Reports: hit rate by source and market, calibration curve, drawdown, longest losing run.
