# ClaudeDebug スナップショット

## 🔴 現状: RED

**生成**: 2026-12-31T11:10:01.452972+09:00

### 次に取るべきアクション
> RED最優先: PSI_DRIFT_DETECTED×21 (24h) → ログ/DB確認

### 検出された問題
- 🟡 FINAL_MISSING×85 (24h)
- 🔴 PSI_DRIFT_DETECTED×21 (24h)
- 🔴 STRATEGY_CI_FAIL×17 (24h)
- 🟡 LARGE_ODDS_DRIFT×1 (24h)
- 🔴 alert_manager dispatch 失敗確定 1件（手動確認必要）

---

## 🔧 AI デバッグキュー（このClaudeが対処）

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-31T11:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 10 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_SCRAPER_FAILURE_BURST  ×6  [2026-12-31T10:32:51]
- key: `ANOMALY_SCRAPER_FAILURE_BURST|`
- **FIX**: 直近1h でscraper 3-retry 全敗多発。boatrace.jp 側timeout / IP ban / DDoS

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-31T10:30:10]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 9 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_SCAN_FINAL_RATIO  ×7  [2026-12-31T10:13:11]
- key: `ANOMALY_SCAN_FINAL_RATIO|`
- **FIX**: scan→final成立率が7日baselineから2σ逸脱。scan/final window設定・odds取得タイミング

### 🔴 PSI_DRIFT_DETECTED  ×11  [2026-12-31T10:07:47]
- key: `PSI_DRIFT_DETECTED|`
- **FIX**: ml_prob 分布の PSI>0.25→モデル入力の分布シフト。校正テーブル再生成 or モデル再学習を検討

### 🔴 STRATEGY_CI_FAIL  ×11  [2026-12-31T10:07:47]
- key: `STRATEGY_CI_FAIL|`
- **FIX**: grid戦略のOOS CI下限<1.0→論文基準で赤字リスク。strategies.json確認

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-31T09:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 7 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-31T09:00:04]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 5 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-31T06:00:08]
- key: `INSUFFICIENT_SAMPLE|S02_TETSUBAN: n=40<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### 🟡 ORPHAN_SCAN  ×1  [2026-12-31T06:00:08]
- key: `ORPHAN_SCAN|296 件の scan に final/retreat 追従無し`
- **FIX**: scan 後 final も retreat も無い→当該レースの final 窓が短すぎ/fetch 失敗

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-31T06:00:08]
- key: `INSUFFICIENT_SAMPLE|S00: n=39<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ DRIFT_BUCKET  ×1  [2026-12-31T06:00:08]
- key: `DRIFT_BUCKET|drift -10%〜+10%: n=25 hit%=20.0% ROI=0.31 (コスト 5,500/回収 1,720)`
- **FIX**: ドリフト帯別 ROI 分析の情報。対策検討の材料

### ℹ️ ROI_STAT  ×1  [2026-12-31T06:00:08]
- key: `ROI_STAT|S00: n=39 hit%=23.1% hit_CI[Bonf]=[9.5,46.1]% ROI=0.59 ROI_boot95=[0.24,1.01]`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-31T06:00:08]
- key: `ROI_STAT|S01_NAKAANA1: n=61 hit%=19.7% hit_CI[Bonf]=[9.1,37.6]% ROI=0.36 ROI_boot95=[0.17`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-31T06:00:08]
- key: `INSUFFICIENT_SAMPLE|S01_NAKAANA1: n=61<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ ROI_STAT  ×1  [2026-12-31T06:00:08]
- key: `ROI_STAT|S02_TETSUBAN: n=40 hit%=72.5% hit_CI[Bonf]=[49.7,87.6]% ROI=1.14 ROI_boot95=[0.8`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-31T06:00:08]
- key: `CALIBRATION_LIVE|bt=win: n=140 pred=0.4954 actual=0.3571 error=+0.1382 (+28%) brier=0.2361 [OVERC`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-31T06:00:08]
- key: `CALIBRATION_LIVE|S00(win): n=39 pred=0.4317 hit=0.2308 cal_err=+0.2009 brier=0.2326 BSS=-0.31 ROI`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-31T06:00:08]
- key: `CALIBRATION_LIVE|S01_NAKAANA1(win): n=61 pred=0.4998 hit=0.1967 cal_err=+0.3031 brier=0.2395 BSS=`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### 🟡 BRIER_SCORE_HIGH  ×1  [2026-12-31T06:00:08]
- key: `BRIER_SCORE_HIGH|S01_NAKAANA1: Brier=0.2395 BSS=-0.52 (n=61). Worse than naive forecast. Calibrat`
- **FIX**: Brier score が基準値超過→予測確率の精度が低い。校正テーブル・モデル精度を総合見直し


以下、詳細セクション（通常読み飛ばし可）

## 環境・コード状態
- git_sha: `<error: Command '['git', '-C', '/opt/boa` dirty=True
- config.json md5: `eb532e851a30cd2f7e69bdf0dfca3f2b`
- strategies.json md5: `06b22dd935785e7947bf9c0f170b69a3`
- numpy=2.4.4 lightgbm=4.6.0 scipy=1.17.1
- **calibration_applied**: True ← predictor.py が校正を呼んでるか
- DB: 20.67MB / last modified 2026-12-31T11:06:36.875118+09:00

### データファイル存在確認
| file | exists | md5 | size |
|---|---|---|---|
| lgbm_model_top1.txt | True | `5b55d55bdb59df95ccfd1745d4e9b469` | 769682 |
| lgbm_model_top3.txt | True | `d5fd8d8393fd859ed913813abbf60084` | 969111 |
| calibration_v7.json | True | `1c04ab3c1a1f074da889e6f5f06adbf3` | 1450 |
| pl_corr_v8_final.json | True | `8727224dfcc3d7548845e2e41caef7be` | 1209 |

### crontab
```
# boatrace_v2 - managed by めう/Claude
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

# 1分毎: 統合サイクル (run_cycle.py, flock で並行実行防止)
* 8-23 * * * cd /opt/boatrace_v2 && flock -n /var/lock/run_cycle.lock /opt/boatrace/venv/bin/python3 run_cycle.py >> logs/run_cycle.log 2>&1

# 10分毎: pending alert flush
*/10 * * * * cd /opt/boatrace_v2 && /opt/boatrace/venv/bin/python3 dispatch_pending.py >> logs/dispatch.log 2>&1

# 10分毎: snapshot 生成 + GitHub 同期 (Claude 次セッション用)
*/10 * * * * cd /opt/boatrace_v2 && bash sync_snapshot_to_github.sh >> logs/sync_snapshot.log 2>&1

# 5分毎: 結果取得
*/5 * * * * cd /opt/boatrace_v2 && /opt/boatrace/venv/bin/python3 record_results.py >> logs/results.log 2>&1

# 30分毎: health check
*/30 * * * * cd /opt/boatrace_v2 && /opt/boatrace/venv/bin/python3 health.py >> logs/health.log 2>&1

# 6時: 日次総合検査
0 6 * * *  cd /opt/boatrace_v2 && /opt/boatrace/venv/bin/python3 verify_all.py >> logs/verify_all.log 2>&1

# 0時: 日次集計
5 0 * * *  cd /opt/boatrace_v2 && /opt/boatrace/venv/bin/python3 daily_summary.py >> logs/daily.log 2>&1
0 3 * * * find /opt -maxdepth 1 -name "boatrace_v2.bak_*" -mtime +7 -exec rm -rf {} \; # backup cleanup

# 30分毎: コード/DB a
```

### 直近 run_cycle ログ (末尾)
```
0 [INFO] scraper: odds2t: 30/30 parsed
2026-12-31 11:07:47,681 [INFO] scraper: odds2f: 12/15 parsed
2026-12-31 11:07:58,693 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/oddstf?rno=3&jcd=08&hd=20261231: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-31 11:08:07,844 [INFO] scraper: odds_win: 6/6 parsed
2026-12-31 11:08:07,844 [INFO] scraper: fetch_race 08/3: boats=6 odds=188/191
2026-12-31 11:08:07,846 [INFO] predictor: CALIBRATION_MODE=on
2026-12-31 11:08:07,847 [INFO] predictor: combos: {'win': 6, '2t': 30, '3t': 120}
2026-12-31 11:08:07,851 [INFO] run_cycle: fetched 08/3 [scan]: 156 combos
2026-12-31 11:08:37,370 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/odds3t?rno=2&jcd=16&hd=20261231: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-31 11:08:48,445 [WARNING] scraper: fetch error (2/3): https://www.boatrace.jp/owpc/pc/race/odds3t?rno=2&jcd=16&hd=20261231: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 3s
2026-12-31 11:09:00,768 [INFO] scraper: odds3t: 120/120 parsed
2026-12-31 11:09:09,901 [INFO] scraper: odds3f: 20/20 parsed
2026-12-31 11:09:19,015 [INFO] scraper: odds2t: 30/30 parsed
2026-12-31 11:09:19,017 [INFO] scraper: odds2f: 15/15 parsed
2026-12-31 11:09:28,090 [INFO] scraper: odds_win: 4/6 parsed
2026-12-31 11:09:28,090 [INFO] scraper: fetch_race 16/2: boats=6 odds=189/191
2026-12-31 11:09:28,092 [INFO] predictor: CALIBRATION_MODE=on
2026-12-31 11:09:28,092 [INFO] predictor: combos: {'win': 4, '2t': 30, '3t': 120}
2026-12-31 11:09:28,096 [INFO] run_cycle: fetched 16/2 [scan]: 154 combos
2026-12-31 11:09:49,373 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/beforeinfo?rno=2&jcd=04&hd=20261231: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s

```

## 戦略有効/無効一覧
| id | trust | bt | ev_th | pmin | enabled |
|---|---|---|---|---|---|
| S00 | S | win | 4.0 | 0.0 | True |
| S01_NAKAANA1 | A | win | 1.5 | 0.0 | True |
| S02_TETSUBAN | A | win | 1.0 | 0.0 | True |
| S03_NAKAANA4 | B | win | 1.0 | 0.0 | False |
| S04_SELL_3T | B | 3t | 1.0 | 0.0 | False |
| S05_2T_MANKEN | B | 2t | 1.0 | 0.0 | False |
| S06_2F_AXIS1 | B | 2f | 1.0 | 0.0 | False |
| S07_2T_HONMEI | B | 2t | 1.0 | 0.0 | False |

## Webhook送信 (24h)
```
[
  {
    "target": "mirror",
    "ok": 1,
    "c": 28
  },
  {
    "target": "primary",
    "ok": 1,
    "c": 28
  }
]
```

## Phase別通知記録 (24h)
{'final': 10, 'result': 3, 'scan': 15}

## アラート件数 (24h・種類別)
```
  ANOMALY_SCRAPER_FAILURE_BURST: 232
  FINAL_MISSING: 85
  PSI_DRIFT_DETECTED: 21
  STRATEGY_CI_FAIL: 17
  ANOMALY_SCAN_FINAL_RATIO: 11
  LARGE_ODDS_DRIFT: 1
```

## 戦略別 ROI (7日)
| sid | n | hits | cost | payout | PL | ROI |
|---|---|---|---|---|---|---|
| S00 | 11 | 2 | 3,300 | 1,110 | -2,190 | 0.336 |
| S01_NAKAANA1 | 14 | 3 | 2,800 | 1,180 | -1,620 | 0.421 |
| S02_TETSUBAN | 6 | 5 | 1,200 | 2,020 | +820 | 1.683 |

## 直近アラート (24h・新しい順)
```
[11:04:49] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 9, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 494}
[10:58:06] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 10, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 487}
[10:48:10] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 9, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 504}
[10:43:03] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 8, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 495}
[10:36:09] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 7, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 493}
[10:27:02] PSI_DRIFT_DETECTED: {"bt": "win", "kind": "PSI_DRIFT_DETECTED", "n_baseline": 110, "n_recent": 30, "psi": 0.931}
[10:20:04] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 9, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 487}
[10:13:11] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 9, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 483}
[10:13:11] ANOMALY_SCAN_FINAL_RATIO: {"abs_drop": -0.607, "baseline_mean": 0.393, "baseline_stdev": 0.209, "kind": "ANOMALY_SCAN_FINAL_RATIO", "today_ratio": 1.0, "today_scan_count": 3, "z_score": 2.9}
[10:07:47] STRATEGY_CI_FAIL: {"ci_lo": null, "kind": "STRATEGY_CI_FAIL", "sid": "S02_TETSUBAN"}
```

## 本日残レース: 168件

## 本日nidレジャー（ID単位完遂突合せ）
- race_schedule: 204件 登録 / 36件 締切済
- 通知発射: scan=4 nid / final=4 nid / result=1 nid
- predictions: 2 / うち結果DB記録済: 1
- ✅ 結果DBあるが通知未発射: 0件 `tools/backfill_result_notifications.py` で救済可
- 🔴 scan後final無しのまま締切: 1件（FINAL_MISSING の温床）

## 直近送信失敗 (24h)
```
```

## 最新 predictions サンプル (計算spot-check用)
| sid | race | bt | combo | p | odds | ev | bet | at |
|---|---|---|---|---|---|---|---|---|
| S00 | 216R | win | 1 | 0.1964 | 10.9 | 2.14 | 300 | scan=- drift=- | 11:06:36 |
| S01_NAKAANA1 | 234R | win | 1 | 0.5123 | 3.6 | 1.84 | 200 | scan=3.0 drift=+20.0% | 09:57:13 |
| S00 | 037R | win | 1 | 0.2290 | 4.1 | 0.94 | 300 | scan=- drift=- | 13:34:24 |
| S02_TETSUBAN | 053R | win | 1 | 0.5334 | 2.0 | 1.07 | 200 | scan=- drift=- | 11:23:48 |
| S00 | 234R | win | 1 | 0.5020 | 5.5 | 2.76 | 300 | scan=- drift=- | 09:59:02 |
| S00 | 197R | win | 1 | 0.4111 | 4.8 | 1.97 | 300 | scan=5.4 drift=-11.1% | 17:56:11 |
| S02_TETSUBAN | 204R | win | 1 | 0.4989 | 2.9 | 1.45 | 200 | scan=- drift=- | 16:55:01 |
| S01_NAKAANA1 | 0210R | win | 1 | 0.4989 | 4.8 | 2.39 | 200 | scan=3.2 drift=+50.0% | 14:50:38 |
| S01_NAKAANA1 | 1410R | win | 1 | 0.5123 | 3.7 | 1.90 | 200 | scan=3.4 drift=+8.8% | 12:53:37 |
| S01_NAKAANA1 | 033R | win | 1 | 0.4111 | 3.4 | 1.40 | 200 | scan=- drift=- | 11:49:22 |

## オッズドリフト統計 (7日)

| bt | n | avg | min | max | down10 | collapse(≤-30%) | any_large(≥10%) |
|---|---|---|---|---|---|---|---|
| win | 8 | -0.8% | -42.6% | +50.0% | 3 | 1 | 5 |

## 校正テーブル合格状況

- total: 27 グループ
- passed: 19
- failed: 8 — `2f|4, 2f|5, 3f|2, 3f|3, 3f|4, 3t|1, 3t|4, 3t|5`
- 主力グループ状態: ✅ (全12グループ合格)

## SRE Golden Signals (24h)

| Signal | Value |
|---|---|
| **Latency** (scan→final avg) | 337.5s |
| **Latency** (scan→final max) | 561.3s |
| **Traffic** (notifications 24h) | 28 |
| **Errors** (send fail rate) | ✅ 0.0% |
| **Saturation** (S00) | 300円 used |
| **Saturation** (S01_NAKAANA1) | 200円 used |

## 信ぴょう性メトリクス（予測精度の証拠）

### bt別: 予測確率 vs 実的中率
| bt | n | 予測avg | 実的中率 | 校正誤差 | 過信度 | Brier |
|---|---|---|---|---|---|---|
| win | 140 | 0.4951 | 0.3643 | +0.1308 | 🟡+26% | 0.2356 |

### 戦略別: 校正精度 + Brier Skill Score
| sid | bt | n | pred | actual | Brier | BSS | ROI |
|---|---|---|---|---|---|---|---|
| S00 | win | 38 | 0.4286 | 0.2368 | 0.2308 | 🔴-0.28 | 0.605 |
| S01_NAKAANA1 | win | 62 | 0.5000 | 0.2097 | 0.2395 | 🔴-0.45 | 0.389 |
| S02_TETSUBAN | win | 40 | 0.5506 | 0.7250 | 0.2343 | 🔴-0.17 | 1.14 |

### 確率デシル別: 校正カーブ
| 確率帯 | n | 予測avg | 実的中率 | gap |
|---|---|---|---|---|
| 0.30-0.50 | 34 | 0.4259 | 0.1471 | 🔴+0.2789 |
| 0.50+ | 97 | 0.5503 | 0.4536 | 🔴+0.0967 |

## Settlement Ratio データ品質

- 学習済み: 4バンド / fallback: 13バンド
| bt | odds帯 | source | n | ratio |
|---|---|---|---|---|
| win | <3.0 | ✅learned | 242 | 0.801 |
| win | <5.0 | ✅learned | 409 | 0.73 |
| win | <10.0 | ✅learned | 162 | 0.449 |
| win | <20.0 | ✅learned | 50 | 0.252 |
| win | <50.0 | ⚠️fallback | 8 | 0.1 |
| win | ∞ | ⚠️fallback | 0 | 0.1 |
| 2t | <10.0 | ⚠️fallback | 0 | 0.5 |
| 2t | <30.0 | ⚠️fallback | 0 | 0.35 |
| 2t | ∞ | ⚠️fallback | 0 | 0.25 |
| 3t | <10.0 | ⚠️fallback | 1 | 0.4 |
| 3t | <50.0 | ⚠️fallback | 0 | 0.4 |
| 3t | <200.0 | ⚠️fallback | 0 | 0.3 |
| 3t | ∞ | ⚠️fallback | 0 | 0.2 |
| 2f | <10.0 | ⚠️fallback | 0 | 0.45 |
| 2f | ∞ | ⚠️fallback | 0 | 0.3 |
| 3f | <50.0 | ⚠️fallback | 0 | 0.4 |
| 3f | ∞ | ⚠️fallback | 0 | 0.25 |

---
_auto-generated by claude_snapshot.py at 2026-12-31T11:10:01.452972+09:00_