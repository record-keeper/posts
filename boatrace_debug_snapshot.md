# ClaudeDebug スナップショット

## 🔴 現状: RED

**生成**: 2026-12-16T21:50:02.155288+09:00

### 次に取るべきアクション
> RED最優先: PSI_DRIFT_DETECTED×20 (24h) → ログ/DB確認

### 検出された問題
- 🟡 FINAL_MISSING×106 (24h)
- 🔴 PSI_DRIFT_DETECTED×20 (24h)
- 🔴 STRATEGY_CI_FAIL×17 (24h)
- 🔴 alert_manager dispatch 失敗確定 1件（手動確認必要）

---

## 🔧 AI デバッグキュー（このClaudeが対処）

### 🔴 PSI_DRIFT_DETECTED  ×18  [2026-12-16T21:32:04]
- key: `PSI_DRIFT_DETECTED|`
- **FIX**: ml_prob 分布の PSI>0.25→モデル入力の分布シフト。校正テーブル再生成 or モデル再学習を検討

### 🔴 STRATEGY_CI_FAIL  ×18  [2026-12-16T21:32:04]
- key: `STRATEGY_CI_FAIL|`
- **FIX**: grid戦略のOOS CI下限<1.0→論文基準で赤字リスク。strategies.json確認

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-16T20:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 4 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_SCRAPER_FAILURE_BURST  ×25  [2026-12-16T20:11:04]
- key: `ANOMALY_SCRAPER_FAILURE_BURST|`
- **FIX**: 直近1h でscraper 3-retry 全敗多発。boatrace.jp 側timeout / IP ban / DDoS

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-16T20:00:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 8 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-16T19:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 5 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-16T18:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 7 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-16T17:00:04]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 6 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-16T14:30:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 11 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-16T14:00:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 9 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_SCAN_FINAL_RATIO  ×5  [2026-12-16T11:14:29]
- key: `ANOMALY_SCAN_FINAL_RATIO|`
- **FIX**: scan→final成立率が7日baselineから2σ逸脱。scan/final window設定・odds取得タイミング

### 🟡 ANOMALY_BET_VOLUME_DROP  ×12  [2026-12-16T10:01:26]
- key: `ANOMALY_BET_VOLUME_DROP|`
- **FIX**: 本日のbet数が7日baselineから2σ低下。戦略filter/ scan fix/run_cycle停止を疑え

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-16T06:00:11]
- key: `INSUFFICIENT_SAMPLE|S01_NAKAANA1: n=79<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-16T06:00:11]
- key: `INSUFFICIENT_SAMPLE|S02_TETSUBAN: n=42<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### 🟡 ORPHAN_SCAN  ×1  [2026-12-16T06:00:11]
- key: `ORPHAN_SCAN|301 件の scan に final/retreat 追従無し`
- **FIX**: scan 後 final も retreat も無い→当該レースの final 窓が短すぎ/fetch 失敗

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-16T06:00:11]
- key: `INSUFFICIENT_SAMPLE|S00: n=39<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-16T06:00:11]
- key: `CALIBRATION_LIVE|decile 0.30-0.40: n=12 pred=0.3177 actual=0.0833 gap=+0.2344`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-16T06:00:11]
- key: `ROI_STAT|S00: n=39 hit%=20.5% hit_CI[Bonf]=[8.0,43.4]% ROI=0.41 ROI_boot95=[0.18,0.70]`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-16T06:00:11]
- key: `ROI_STAT|S01_NAKAANA1: n=79 hit%=31.6% hit_CI[Bonf]=[18.9,47.9]% ROI=0.76 ROI_boot95=[0.4`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-16T06:00:11]
- key: `ROI_STAT|S02_TETSUBAN: n=42 hit%=57.1% hit_CI[Bonf]=[35.8,76.1]% ROI=1.08 ROI_boot95=[0.6`
- **FIX**: 統計サマリ情報。判定ではなく参照用


以下、詳細セクション（通常読み飛ばし可）

## 環境・コード状態
- git_sha: `<error: Command '['git', '-C', '/opt/boa` dirty=True
- config.json md5: `eb532e851a30cd2f7e69bdf0dfca3f2b`
- strategies.json md5: `06b22dd935785e7947bf9c0f170b69a3`
- numpy=2.4.4 lightgbm=4.6.0 scipy=1.17.1
- **calibration_applied**: True ← predictor.py が校正を呼んでるか
- DB: 19.87MB / last modified 2026-12-16T21:49:03.815903+09:00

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
91 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-16 21:45:03,291 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-16 21:45:03,320 [INFO] predictor: Models loaded OK
2026-12-16 21:45:03,323 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-16 21:46:03,938 [INFO] run_cycle: === run_cycle 21:46:03 ===
2026-12-16 21:46:03,938 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-16 21:46:03,938 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-16 21:46:03,985 [INFO] predictor: Models loaded OK
2026-12-16 21:46:03,989 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-16 21:47:03,382 [INFO] run_cycle: === run_cycle 21:47:03 ===
2026-12-16 21:47:03,383 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-16 21:47:03,383 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-16 21:47:03,413 [INFO] predictor: Models loaded OK
2026-12-16 21:47:03,417 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-16 21:48:03,746 [INFO] run_cycle: === run_cycle 21:48:03 ===
2026-12-16 21:48:03,746 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-16 21:48:03,746 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-16 21:48:03,776 [INFO] predictor: Models loaded OK
2026-12-16 21:48:03,778 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-16 21:49:03,363 [INFO] run_cycle: === run_cycle 21:49:03 ===
2026-12-16 21:49:03,363 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-16 21:49:03,363 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-16 21:49:03,393 [INFO] predictor: Models loaded OK
2026-12-16 21:49:03,395 [INFO] run_cycle: run_cycle done: 0 notifications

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
    "c": 38
  },
  {
    "target": "primary",
    "ok": 1,
    "c": 38
  }
]
```

## Phase別通知記録 (24h)
{'final': 12, 'result': 6, 'scan': 20}

## アラート件数 (24h・種類別)
```
  ANOMALY_SCRAPER_FAILURE_BURST: 249
  FINAL_MISSING: 106
  PSI_DRIFT_DETECTED: 20
  STRATEGY_CI_FAIL: 17
  ANOMALY_BET_VOLUME_DROP: 1
  ANOMALY_SCAN_FINAL_RATIO: 1
```

## 戦略別 ROI (7日)
| sid | n | hits | cost | payout | PL | ROI |
|---|---|---|---|---|---|---|
| S00 | 12 | 2 | 3,600 | 1,050 | -2,550 | 0.292 |
| S01_NAKAANA1 | 16 | 4 | 3,200 | 1,220 | -1,980 | 0.381 |
| S02_TETSUBAN | 7 | 7 | 1,400 | 2,440 | +1,040 | 1.743 |

## 直近アラート (24h・新しい順)
```
[21:41:03] FINAL_MISSING: {"deadline": "2026-12-16T16:08:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121615031608", "sid": "S01_NAKAANA1"}
[21:41:03] FINAL_MISSING: {"deadline": "2026-12-16T14:02:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121603081402", "sid": "S00"}
[21:39:03] FINAL_MISSING: {"deadline": "2026-12-16T18:06:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121612081806", "sid": "S00"}
[21:37:03] FINAL_MISSING: {"deadline": "2026-12-16T16:04:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121611121604", "sid": "S02_TETSUBAN"}
[21:32:04] STRATEGY_CI_FAIL: {"ci_lo": null, "kind": "STRATEGY_CI_FAIL", "sid": "S02_TETSUBAN"}
[21:32:04] FINAL_MISSING: {"deadline": "2026-12-16T12:44:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121622051244", "sid": "S01_NAKAANA1"}
[21:32:04] FINAL_MISSING: {"deadline": "2026-12-16T11:40:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121610071140", "sid": "S00"}
[21:07:03] PSI_DRIFT_DETECTED: {"bt": "win", "kind": "PSI_DRIFT_DETECTED", "n_baseline": 123, "n_recent": 35, "psi": 0.568}
[21:03:03] FINAL_MISSING: {"deadline": "2026-12-16T16:28:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121612041628", "sid": "S00"}
[21:03:03] FINAL_MISSING: {"deadline": "2026-12-16T13:16:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121610101316", "sid": "S01_NAKAANA1"}
```

## 本日残レース: 0件

## 本日nidレジャー（ID単位完遂突合せ）
- race_schedule: 156件 登録 / 156件 締切済
- 通知発射: scan=18 nid / final=10 nid / result=6 nid
- predictions: 6 / うち結果DB記録済: 6
- ✅ 結果DBあるが通知未発射: 0件 `tools/backfill_result_notifications.py` で救済可
- 🔴 scan後final無しのまま締切: 10件（FINAL_MISSING の温床）

## 直近送信失敗 (24h)
```
```

## 最新 predictions サンプル (計算spot-check用)
| sid | race | bt | combo | p | odds | ev | bet | at |
|---|---|---|---|---|---|---|---|---|
| S01_NAKAANA1 | 128R | win | 1 | 0.4111 | 3.5 | 1.44 | 200 | scan=3.3 drift=+6.1% | 18:04:38 |
| S01_NAKAANA1 | 226R | win | 1 | 0.5123 | 3.2 | 1.64 | 200 | scan=- drift=- | 13:13:59 |
| S00 | 175R | win | 1 | 0.4989 | 6.0 | 2.99 | 300 | scan=4.1 drift=+46.3% | 12:01:26 |
| S00 | 032R | win | 1 | 0.1957 | 6.7 | 1.31 | 300 | scan=- drift=- | 11:24:23 |
| S00 | 106R | win | 1 | 0.2082 | 12.0 | 2.50 | 300 | scan=11.6 drift=+3.4% | 11:07:25 |
| S00 | 172R | win | 1 | 0.5123 | 9.0 | 4.61 | 300 | scan=6.7 drift=+34.3% | 10:40:11 |
| S01_NAKAANA1 | 155R | win | 1 | 0.4111 | 4.2 | 1.73 | 200 | scan=4.5 drift=-6.7% | 16:59:13 |
| S00 | 153R | win | 1 | 0.4111 | 9.7 | 3.99 | 300 | scan=4.5 drift=+115.6% | 16:06:59 |
| S02_TETSUBAN | 039R | win | 1 | 0.5476 | 2.8 | 1.53 | 200 | scan=- drift=- | 14:29:38 |
| S00 | 033R | win | 1 | 0.0295 | 4.8 | 0.14 | 300 | scan=5.3 drift=-9.4% | 11:51:00 |

## オッズドリフト統計 (7日)

| bt | n | avg | min | max | down10 | collapse(≤-30%) | any_large(≥10%) |
|---|---|---|---|---|---|---|---|
| win | 19 | +9.3% | -26.1% | +115.6% | 4 | 0 | 10 |

## 校正テーブル合格状況

- total: 27 グループ
- passed: 19
- failed: 8 — `2f|4, 2f|5, 3f|2, 3f|3, 3f|4, 3t|1, 3t|4, 3t|5`
- 主力グループ状態: ✅ (全12グループ合格)

## SRE Golden Signals (24h)

| Signal | Value |
|---|---|
| **Latency** (scan→final avg) | 351.1s |
| **Latency** (scan→final max) | 622.4s |
| **Traffic** (notifications 24h) | 38 |
| **Errors** (send fail rate) | ✅ 0.0% |
| **Saturation** (S00) | 1,200円 used |
| **Saturation** (S01_NAKAANA1) | 400円 used |

## 信ぴょう性メトリクス（予測精度の証拠）

### bt別: 予測確率 vs 実的中率
| bt | n | 予測avg | 実的中率 | 校正誤差 | 過信度 | Brier |
|---|---|---|---|---|---|---|
| win | 158 | 0.4865 | 0.3354 | +0.1510 | 🟡+31% | 0.2294 |

### 戦略別: 校正精度 + Brier Skill Score
| sid | bt | n | pred | actual | Brier | BSS | ROI |
|---|---|---|---|---|---|---|---|
| S00 | win | 41 | 0.4445 | 0.1707 | 0.2052 | 🔴-0.45 | 0.351 |
| S01_NAKAANA1 | win | 78 | 0.4787 | 0.3077 | 0.2285 | 🔴-0.07 | 0.699 |
| S02_TETSUBAN | win | 39 | 0.5462 | 0.5641 | 0.2567 | 🔴-0.04 | 1.092 |

### 確率デシル別: 校正カーブ
| 確率帯 | n | 予測avg | 実的中率 | gap |
|---|---|---|---|---|
| 0.30-0.50 | 52 | 0.4099 | 0.2115 | 🔴+0.1984 |
| 0.50+ | 100 | 0.5480 | 0.4200 | 🔴+0.1280 |

## Settlement Ratio データ品質

- 学習済み: 4バンド / fallback: 13バンド
| bt | odds帯 | source | n | ratio |
|---|---|---|---|---|
| win | <3.0 | ✅learned | 229 | 0.808 |
| win | <5.0 | ✅learned | 401 | 0.732 |
| win | <10.0 | ✅learned | 161 | 0.449 |
| win | <20.0 | ✅learned | 48 | 0.252 |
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
_auto-generated by claude_snapshot.py at 2026-12-16T21:50:02.155288+09:00_