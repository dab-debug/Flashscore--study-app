# Prototype base: magajico snapshot (branch `prototype/magajico-base`)

Source: MAGAJIco/magajico main @1dcc116 (full history stays upstream). 3 commits on a fresh branch, about 2.6 MB.

## Termux: bring it in and push
cd ~/fss-clean
git fetch ~/storage/downloads/prototype.bundle prototype/magajico-base:prototype/magajico-base
git checkout prototype/magajico-base
git push -u origin prototype/magajico-base      # needs your SSH key (see earlier steps)

## State of the base
- Installs reproducibly (package-lock.json added). `next build` passes.
- Fixed: recharts missing from package.json; tsconfig module set to esnext.
- 58 real type errors in src/ (27 in [locale]/page.tsx). Hidden by `typescript.ignoreBuildErrors: true` in next.config.js. Fix, then remove that flag.
- Removed attached_assets (screenshots/pasted code); 17 root docs archived in docs/archive.
- Python API (main.py, sports_api.py, real_scraper.py, train_model.py) still at repo root.
- shared/results_log.json: 3 sample predictions, all Draw at about 93%, no outcomes. Not evidence of anything.

## Next: the pick ledger
Build on src/app/[locale]/betslip + MyBetsCard + shared/schema.ts. Pick {date, source, market, home, away, claimedProb, odds, stake, result}. Reports: hit rate by source, calibration, breakeven (1/odds), drawdown.
