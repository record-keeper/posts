# ClaudeDebug スナップショット

## 🔴 現状: RED

**生成**: 2026-12-27T22:00:02.313108+09:00

### 次に取るべきアクション
> RED最優先: CRITICAL_ODDS_COLLAPSE×1 (24h) → ログ/DB確認

### 検出された問題
- 🟡 FINAL_MISSING×165 (24h)
- 🔴 PSI_DRIFT_DETECTED×28 (24h)
- 🔴 STRATEGY_CI_FAIL×17 (24h)
- 🔴 CRITICAL_ODDS_COLLAPSE×1 (24h)
- 🔴 alert_manager dispatch 失敗確定 1件（手動確認必要）

---

## 🔧 AI デバッグキュー（このClaudeが対処）

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-27T21:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 4 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🔴 PSI_DRIFT_DETECTED  ×41  [2026-12-27T21:19:03]
- key: `PSI_DRIFT_DETECTED|`
- **FIX**: ml_prob 分布の PSI>0.25→モデル入力の分布シフト。校正テーブル再生成 or モデル再学習を検討

### 🔴 STRATEGY_CI_FAIL  ×41  [2026-12-27T21:19:03]
- key: `STRATEGY_CI_FAIL|`
- **FIX**: grid戦略のOOS CI下限<1.0→論文基準で赤字リスク。strategies.json確認

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-27T21:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 6 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_SCRAPER_FAILURE_BURST  ×48  [2026-12-27T20:44:03]
- key: `ANOMALY_SCRAPER_FAILURE_BURST|`
- **FIX**: 直近1h でscraper 3-retry 全敗多発。boatrace.jp 側timeout / IP ban / DDoS

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-27T20:00:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 5 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-27T19:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 9 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-27T18:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 11 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_SCAN_FINAL_RATIO  ×14  [2026-12-27T18:07:14]
- key: `ANOMALY_SCAN_FINAL_RATIO|`
- **FIX**: scan→final成立率が7日baselineから2σ逸脱。scan/final window設定・odds取得タイミング

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-27T18:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 10 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-27T17:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 8 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_BET_VOLUME_SPIKE  ×10  [2026-12-27T16:34:45]
- key: `ANOMALY_BET_VOLUME_SPIKE|`
- **FIX**: 本日のbet数が2σ急増。filter logic緩み・戦略追加・race_schedule異常

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-27T16:00:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 7 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-27T14:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 13 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-27T06:00:10]
- key: `INSUFFICIENT_SAMPLE|S02_TETSUBAN: n=41<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### 🟡 ORPHAN_SCAN  ×1  [2026-12-27T06:00:10]
- key: `ORPHAN_SCAN|303 件の scan に final/retreat 追従無し`
- **FIX**: scan 後 final も retreat も無い→当該レースの final 窓が短すぎ/fetch 失敗

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-27T06:00:10]
- key: `CALIBRATION_LIVE|decile 0.30-0.40: n=7 pred=0.3177 actual=0.0000 gap=+0.3177`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-27T06:00:10]
- key: `ROI_STAT|S00: n=37 hit%=24.3% hit_CI[Bonf]=[10.1,48.0]% ROI=0.63 ROI_boot95=[0.25,1.06]`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-27T06:00:10]
- key: `INSUFFICIENT_SAMPLE|S00: n=37<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ ROI_STAT  ×1  [2026-12-27T06:00:10]
- key: `ROI_STAT|S01_NAKAANA1: n=68 hit%=20.6% hit_CI[Bonf]=[10.1,37.5]% ROI=0.43 ROI_boot95=[0.2`
- **FIX**: 統計サマリ情報。判定ではなく参照用


以下、詳細セクション（通常読み飛ばし可）

## 環境・コード状態
- git_sha: `<error: Command '['git', '-C', '/opt/boa` dirty=True
- config.json md5: `eb532e851a30cd2f7e69bdf0dfca3f2b`
- strategies.json md5: `06b22dd935785e7947bf9c0f170b69a3`
- numpy=2.4.4 lightgbm=4.6.0 scipy=1.17.1
- **calibration_applied**: True ← predictor.py が校正を呼んでるか
- DB: 20.48MB / last modified 2026-12-27T22:00:03.761208+09:00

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
70 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-27 21:55:03,470 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-27 21:55:03,512 [INFO] predictor: Models loaded OK
2026-12-27 21:55:03,519 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-27 21:56:02,848 [INFO] run_cycle: === run_cycle 21:56:02 ===
2026-12-27 21:56:02,849 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-27 21:56:02,849 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-27 21:56:02,875 [INFO] predictor: Models loaded OK
2026-12-27 21:56:02,878 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-27 21:57:03,529 [INFO] run_cycle: === run_cycle 21:57:03 ===
2026-12-27 21:57:03,529 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-27 21:57:03,530 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-27 21:57:03,557 [INFO] predictor: Models loaded OK
2026-12-27 21:57:03,559 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-27 21:58:03,855 [INFO] run_cycle: === run_cycle 21:58:03 ===
2026-12-27 21:58:03,856 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-27 21:58:03,856 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-27 21:58:03,883 [INFO] predictor: Models loaded OK
2026-12-27 21:58:03,885 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-27 21:59:03,380 [INFO] run_cycle: === run_cycle 21:59:03 ===
2026-12-27 21:59:03,380 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-27 21:59:03,380 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-27 21:59:03,411 [INFO] predictor: Models loaded OK
2026-12-27 21:59:03,413 [INFO] run_cycle: run_cycle done: 0 notifications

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
    "c": 50
  },
  {
    "target": "primary",
    "ok": 1,
    "c": 50
  }
]
```

## Phase別通知記録 (24h)
{'final': 15, 'result': 8, 'scan': 27}

## アラート件数 (24h・種類別)
```
  ANOMALY_SCRAPER_FAILURE_BURST: 219
  FINAL_MISSING: 165
  PSI_DRIFT_DETECTED: 28
  ANOMALY_SCAN_FINAL_RATIO: 23
  STRATEGY_CI_FAIL: 17
  ANOMALY_BET_VOLUME_SPIKE: 1
  CRITICAL_ODDS_COLLAPSE: 1
```

## 戦略別 ROI (7日)
| sid | n | hits | cost | payout | PL | ROI |
|---|---|---|---|---|---|---|
| S00 | 9 | 1 | 2,700 | 360 | -2,340 | 0.133 |
| S01_NAKAANA1 | 18 | 3 | 3,600 | 1,220 | -2,380 | 0.339 |
| S02_TETSUBAN | 10 | 8 | 2,000 | 2,680 | +680 | 1.34 |

## 直近アラート (24h・新しい順)
```
[21:57:03] FINAL_MISSING: {"deadline": "2026-12-27T16:20:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122720031620", "sid": "S01_NAKAANA1"}
[21:53:03] PSI_DRIFT_DETECTED: {"bt": "win", "kind": "PSI_DRIFT_DETECTED", "n_baseline": 109, "n_recent": 37, "psi": 1.217}
[21:53:03] FINAL_MISSING: {"deadline": "2026-12-27T11:05:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122710061105", "sid": "S01_NAKAANA1"}
[21:53:03] FINAL_MISSING: {"deadline": "2026-12-27T13:07:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122704061307", "sid": "S00"}
[21:53:03] FINAL_MISSING: {"deadline": "2026-12-27T16:15:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122701031615", "sid": "S01_NAKAANA1"}
[21:45:03] FINAL_MISSING: {"deadline": "2026-12-27T15:03:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122704101503", "sid": "S01_NAKAANA1"}
[21:45:03] FINAL_MISSING: {"deadline": "2026-12-27T15:03:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122704101503", "sid": "S00"}
[21:45:03] FINAL_MISSING: {"deadline": "2026-12-27T14:04:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122704081404", "sid": "S00"}
[21:45:03] FINAL_MISSING: {"deadline": "2026-12-27T10:51:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122704011051", "sid": "S00"}
[21:34:03] FINAL_MISSING: {"deadline": "2026-12-27T16:56:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122720041656", "sid": "S01_NAKAANA1"}
```

## 本日残レース: 0件

## 本日nidレジャー（ID単位完遂突合せ）
- race_schedule: 192件 登録 / 192件 締切済
- 通知発射: scan=26 nid / final=14 nid / result=7 nid
- predictions: 8 / うち結果DB記録済: 8
- ✅ 結果DBあるが通知未発射: 0件 `tools/backfill_result_notifications.py` で救済可
- 🔴 scan後final無しのまま締切: 19件（FINAL_MISSING の温床）

## 直近送信失敗 (24h)
```
```

## 最新 predictions サンプル (計算spot-check用)
| sid | race | bt | combo | p | odds | ev | bet | at |
|---|---|---|---|---|---|---|---|---|
| S02_TETSUBAN | 076R | win | 1 | 0.5735 | 2.1 | 1.20 | 200 | scan=- drift=- | 17:25:50 |
| S01_NAKAANA1 | 074R | win | 1 | 0.4111 | 4.5 | 1.85 | 200 | scan=- drift=- | 16:33:12 |
| S01_NAKAANA1 | 073R | win | 1 | 0.5174 | 3.2 | 1.66 | 200 | scan=- drift=- | 16:08:02 |
| S02_TETSUBAN | 0312R | win | 1 | 0.5735 | 2.7 | 1.55 | 200 | scan=- drift=- | 15:59:24 |
| S01_NAKAANA1 | 177R | win | 1 | 0.5476 | 3.1 | 1.70 | 200 | scan=- drift=- | 13:04:25 |
| S01_NAKAANA1 | 033R | win | 1 | 0.5735 | 4.5 | 2.58 | 200 | scan=- drift=- | 11:50:13 |
| S00 | 033R | win | 1 | 0.5735 | 4.5 | 2.58 | 300 | scan=- drift=- | 11:50:11 |
| S00 | 032R | win | 1 | 0.5048 | 14.3 | 7.22 | 300 | scan=24.9 drift=-42.6% | 11:25:07 |
| S00 | 076R | win | 1 | 0.5123 | 5.2 | 2.66 | 300 | scan=- drift=- | 17:27:00 |
| S00 | 035R | win | 1 | 0.5719 | 6.3 | 3.60 | 300 | scan=- drift=- | 12:41:24 |

## オッズドリフト統計 (7日)

| bt | n | avg | min | max | down10 | collapse(≤-30%) | any_large(≥10%) |
|---|---|---|---|---|---|---|---|
| win | 10 | -3.2% | -42.6% | +35.0% | 3 | 2 | 6 |

## 校正テーブル合格状況

- total: 27 グループ
- passed: 19
- failed: 8 — `2f|4, 2f|5, 3f|2, 3f|3, 3f|4, 3t|1, 3t|4, 3t|5`
- 主力グループ状態: ✅ (全12グループ合格)

## SRE Golden Signals (24h)

| Signal | Value |
|---|---|
| **Latency** (scan→final avg) | 366.6s |
| **Latency** (scan→final max) | 503.0s |
| **Traffic** (notifications 24h) | 50 |
| **Errors** (send fail rate) | ✅ 0.0% |
| **Saturation** (S00) | 600円 used |
| **Saturation** (S01_NAKAANA1) | 800円 used |
| **Saturation** (S02_TETSUBAN) | 400円 used |

## 信ぴょう性メトリクス（予測精度の証拠）

### bt別: 予測確率 vs 実的中率
| bt | n | 予測avg | 実的中率 | 校正誤差 | 過信度 | Brier |
|---|---|---|---|---|---|---|
| win | 146 | 0.4931 | 0.3356 | +0.1574 | 🟡+32% | 0.2318 |

### 戦略別: 校正精度 + Brier Skill Score
| sid | bt | n | pred | actual | Brier | BSS | ROI |
|---|---|---|---|---|---|---|---|
| S00 | win | 37 | 0.4355 | 0.2162 | 0.2230 | 🔴-0.32 | 0.554 |
| S01_NAKAANA1 | win | 68 | 0.4894 | 0.2059 | 0.2302 | 🔴-0.41 | 0.406 |
| S02_TETSUBAN | win | 41 | 0.5511 | 0.6585 | 0.2424 | 🔴-0.08 | 1.029 |

### 確率デシル別: 校正カーブ
| 確率帯 | n | 予測avg | 実的中率 | gap |
|---|---|---|---|---|
| 0.30-0.50 | 38 | 0.4124 | 0.1579 | 🔴+0.2545 |
| 0.50+ | 100 | 0.5509 | 0.4200 | 🔴+0.1309 |

## Settlement Ratio データ品質

- 学習済み: 4バンド / fallback: 13バンド
| bt | odds帯 | source | n | ratio |
|---|---|---|---|---|
| win | <3.0 | ✅learned | 240 | 0.801 |
| win | <5.0 | ✅learned | 406 | 0.731 |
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
_auto-generated by claude_snapshot.py at 2026-12-27T22:00:02.313108+09:00_