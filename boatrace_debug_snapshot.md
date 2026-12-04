# ClaudeDebug スナップショット

## 🔴 現状: RED

**生成**: 2026-12-04T22:20:02.115900+09:00

### 次に取るべきアクション
> RED最優先: PSI_DRIFT_DETECTED×27 (24h) → ログ/DB確認

### 検出された問題
- 🟡 FINAL_MISSING×71 (24h)
- 🔴 PSI_DRIFT_DETECTED×27 (24h)
- 🔴 CALIBRATION_DRIFT×22 (24h)
- 🔴 STRATEGY_CI_FAIL×17 (24h)
- 🔴 CIRCUIT_BREAKER_TRIP×11 (24h)
- 🔴 alert_manager dispatch 失敗確定 1件（手動確認必要）

---

## 🔧 AI デバッグキュー（このClaudeが対処）

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-04T21:30:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 4 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🔴 CODE_AUDIT_CIRCUIT_BREAKER_NO_ACTION  ×2  [2026-12-04T21:30:02]
- key: `CODE_AUDIT_CIRCUIT_BREAKER_NO_ACTION|戦略 S01_NAKAANA1 が TRIP してるが enabled のまま`
- **FIX**: CIRCUIT_BREAKER_TRIP 戦略が enabled のまま。enabled:false に

### 🔴 CALIBRATION_DRIFT  ×50  [2026-12-04T21:24:04]
- key: `CALIBRATION_DRIFT|`
- **FIX**: 予測確率が実的中率から50%以上乖離→isotonic_calibration.json 再生成 or モデル再学習が必要。EV計算が膨張中

### 🔴 CIRCUIT_BREAKER_NO_ACTION  ×50  [2026-12-04T21:24:04]
- key: `CIRCUIT_BREAKER_NO_ACTION|`
- **FIX**: CIRCUIT_BREAKER_TRIP 発動済なのに strategies.json で enabled のまま。enabled:false に切替 or 復旧条件満たしたか確認

### 🔴 PSI_DRIFT_DETECTED  ×50  [2026-12-04T21:24:04]
- key: `PSI_DRIFT_DETECTED|`
- **FIX**: ml_prob 分布の PSI>0.25→モデル入力の分布シフト。校正テーブル再生成 or モデル再学習を検討

### 🔴 STRATEGY_CI_FAIL  ×50  [2026-12-04T21:24:04]
- key: `STRATEGY_CI_FAIL|`
- **FIX**: grid戦略のOOS CI下限<1.0→論文基準で赤字リスク。strategies.json確認

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-04T21:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 5 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_SCRAPER_FAILURE_BURST  ×40  [2026-12-04T20:39:58]
- key: `ANOMALY_SCRAPER_FAILURE_BURST|`
- **FIX**: 直近1h でscraper 3-retry 全敗多発。boatrace.jp 側timeout / IP ban / DDoS

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-04T20:00:04]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 7 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_SCAN_FINAL_RATIO  ×8  [2026-12-04T18:44:08]
- key: `ANOMALY_SCAN_FINAL_RATIO|`
- **FIX**: scan→final成立率が7日baselineから2σ逸脱。scan/final window設定・odds取得タイミング

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-04T17:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 6 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-04T16:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 10 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🔴 CIRCUIT_BREAKER_TRIP  ×8  [2026-12-04T15:20:55]
- key: `CIRCUIT_BREAKER_TRIP|`
- **FIX**: 7日ROI<0.7→戦略を enabled:false にして原因調査。校正ドリフトか市場変化を確認

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-04T14:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 8 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_BET_VOLUME_DROP  ×17  [2026-12-04T10:00:06]
- key: `ANOMALY_BET_VOLUME_DROP|`
- **FIX**: 本日のbet数が7日baselineから2σ低下。戦略filter/ scan fix/run_cycle停止を疑え

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-04T06:00:09]
- key: `INSUFFICIENT_SAMPLE|S02_TETSUBAN: n=41<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-04T06:00:09]
- key: `INSUFFICIENT_SAMPLE|S01_NAKAANA1: n=79<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ ROI_STAT  ×1  [2026-12-04T06:00:09]
- key: `ROI_STAT|S00: n=44 hit%=15.9% hit_CI[Bonf]=[5.8,36.9]% ROI=0.41 ROI_boot95=[0.14,0.79]`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-04T06:00:09]
- key: `INSUFFICIENT_SAMPLE|S00: n=44<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ ROI_STAT  ×1  [2026-12-04T06:00:09]
- key: `ROI_STAT|S01_NAKAANA1: n=79 hit%=32.9% hit_CI[Bonf]=[19.9,49.1]% ROI=0.87 ROI_boot95=[0.5`
- **FIX**: 統計サマリ情報。判定ではなく参照用


以下、詳細セクション（通常読み飛ばし可）

## 環境・コード状態
- git_sha: `<error: Command '['git', '-C', '/opt/boa` dirty=True
- config.json md5: `eb532e851a30cd2f7e69bdf0dfca3f2b`
- strategies.json md5: `06b22dd935785e7947bf9c0f170b69a3`
- numpy=2.4.4 lightgbm=4.6.0 scipy=1.17.1
- **calibration_applied**: True ← predictor.py が校正を呼んでるか
- DB: 19.2MB / last modified 2026-12-04T22:19:03.997403+09:00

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
O] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-04 22:16:03,932 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-04 22:16:03,983 [INFO] predictor: Models loaded OK
2026-12-04 22:16:03,985 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-04 22:17:04,686 [INFO] run_cycle: === run_cycle 22:17:04 ===
2026-12-04 22:17:04,686 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-04 22:17:04,686 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-04 22:17:04,716 [INFO] predictor: Models loaded OK
2026-12-04 22:17:15,768 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/racelist?rno=11&jcd=19&hd=20261204: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-04 22:17:44,239 [INFO] scraper: odds3t: 120/120 parsed
2026-12-04 22:17:54,311 [INFO] scraper: odds3f: 20/20 parsed
2026-12-04 22:18:04,425 [INFO] scraper: odds2t: 30/30 parsed
2026-12-04 22:18:04,426 [INFO] scraper: odds2f: 15/15 parsed
2026-12-04 22:18:14,508 [INFO] scraper: odds_win: 6/6 parsed
2026-12-04 22:18:14,508 [INFO] scraper: fetch_race 19/11: boats=6 odds=191/191
2026-12-04 22:18:14,773 [INFO] predictor: CALIBRATION_MODE=on
2026-12-04 22:18:14,773 [INFO] predictor: combos: {'win': 6, '2t': 30, '3t': 120}
2026-12-04 22:18:14,777 [INFO] run_cycle: fetched 19/11 [final]: 156 combos
2026-12-04 22:18:14,879 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-04 22:19:03,720 [INFO] run_cycle: === run_cycle 22:19:03 ===
2026-12-04 22:19:03,720 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-04 22:19:03,720 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-04 22:19:03,751 [INFO] predictor: Models loaded OK
2026-12-04 22:19:03,753 [INFO] run_cycle: run_cycle done: 0 notifications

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
    "c": 20
  },
  {
    "target": "primary",
    "ok": 1,
    "c": 20
  }
]
```

## Phase別通知記録 (24h)
{'final': 7, 'result': 4, 'scan': 9}

## アラート件数 (24h・種類別)
```
  ANOMALY_SCRAPER_FAILURE_BURST: 231
  FINAL_MISSING: 71
  PSI_DRIFT_DETECTED: 27
  CALIBRATION_DRIFT: 22
  CIRCUIT_BREAKER_NO_ACTION: 17
  STRATEGY_CI_FAIL: 17
  ANOMALY_SCAN_FINAL_RATIO: 15
  CIRCUIT_BREAKER_TRIP: 11
  ANOMALY_BET_VOLUME_DROP: 1
```

## 戦略別 ROI (7日)
| sid | n | hits | cost | payout | PL | ROI |
|---|---|---|---|---|---|---|
| S00 | 7 | 0 | 2,100 | 0 | -2,100 | 0.0 |
| S01_NAKAANA1 | 18 | 5 | 3,600 | 2,320 | -1,280 | 0.644 |
| S02_TETSUBAN | 10 | 2 | 2,000 | 780 | -1,220 | 0.39 |

## 直近アラート (24h・新しい順)
```
[22:13:35] FINAL_MISSING: {"deadline": "2026-12-04T11:30:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120405031130", "sid": "S00"}
[22:03:04] CALIBRATION_DRIFT: {"avg_actual": 0.2, "avg_pred": 0.496, "bt": "win", "kind": "CALIBRATION_DRIFT", "n": 35, "overconf_pct": 59.7}
[22:00:06] FINAL_MISSING: {"deadline": "2026-12-04T13:15:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120422061315", "sid": "S00"}
[21:52:04] FINAL_MISSING: {"deadline": "2026-12-04T16:15:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120412031615", "sid": "S00"}
[21:49:24] FINAL_MISSING: {"deadline": "2026-12-04T11:01:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120405021101", "sid": "S00"}
[21:39:35] FINAL_MISSING: {"deadline": "2026-12-04T11:46:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120422031146", "sid": "S00"}
[21:39:35] FINAL_MISSING: {"deadline": "2026-12-04T11:42:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120408041142", "sid": "S00"}
[21:31:03] PSI_DRIFT_DETECTED: {"bt": "win", "kind": "PSI_DRIFT_DETECTED", "n_baseline": 125, "n_recent": 35, "psi": 0.328}
[21:26:03] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 3, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 415}
[21:25:04] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 3, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 418}
```

## 本日残レース: 1件

## 本日nidレジャー（ID単位完遂突合せ）
- race_schedule: 156件 登録 / 155件 締切済
- 通知発射: scan=9 nid / final=7 nid / result=4 nid
- predictions: 4 / うち結果DB記録済: 4
- ✅ 結果DBあるが通知未発射: 0件 `tools/backfill_result_notifications.py` で救済可
- 🔴 scan後final無しのまま締切: 6件（FINAL_MISSING の温床）

## 直近送信失敗 (24h)
```
```

## 最新 predictions サンプル (計算spot-check用)
| sid | race | bt | combo | p | odds | ev | bet | at |
|---|---|---|---|---|---|---|---|---|
| S02_TETSUBAN | 2012R | win | 1 | 0.5891 | 2.1 | 1.24 | 200 | scan=- drift=- | 20:30:47 |
| S01_NAKAANA1 | 193R | win | 1 | 0.4111 | 3.9 | 1.60 | 200 | scan=- drift=- | 18:33:13 |
| S02_TETSUBAN | 055R | win | 1 | 0.5334 | 2.1 | 1.12 | 200 | scan=- drift=- | 12:25:39 |
| S00 | 082R | win | 1 | 0.5174 | 4.5 | 2.33 | 300 | scan=- drift=- | 10:48:00 |
| S01_NAKAANA1 | 204R | win | 1 | 0.4989 | 3.4 | 1.70 | 200 | scan=- drift=- | 16:33:25 |
| S00 | 024R | win | 1 | 0.5891 | 12.0 | 7.07 | 300 | scan=- drift=- | 12:05:26 |
| S00 | 023R | win | 1 | 0.5123 | 5.1 | 2.61 | 300 | scan=4.2 drift=+21.4% | 11:38:02 |
| S02_TETSUBAN | 212R | win | 1 | 0.5735 | 2.0 | 1.15 | 200 | scan=2.4 drift=-16.7% | 09:12:27 |
| S01_NAKAANA1 | 192R | win | 1 | 0.4111 | 4.5 | 1.85 | 200 | scan=3.9 drift=+15.4% | 18:06:13 |
| S02_TETSUBAN | 052R | win | 1 | 0.4989 | 2.0 | 1.00 | 200 | scan=- drift=- | 10:56:25 |

## オッズドリフト統計 (7日)

| bt | n | avg | min | max | down10 | collapse(≤-30%) | any_large(≥10%) |
|---|---|---|---|---|---|---|---|
| win | 17 | +24.3% | -38.1% | +273.0% | 3 | 1 | 13 |

## 校正テーブル合格状況

- total: 27 グループ
- passed: 19
- failed: 8 — `2f|4, 2f|5, 3f|2, 3f|3, 3f|4, 3t|1, 3t|4, 3t|5`
- 主力グループ状態: ✅ (全12グループ合格)

## SRE Golden Signals (24h)

| Signal | Value |
|---|---|
| **Latency** (scan→final avg) | 467.1s |
| **Latency** (scan→final max) | 555.8s |
| **Traffic** (notifications 24h) | 20 |
| **Errors** (send fail rate) | ✅ 0.0% |
| **Saturation** (S00) | 300円 used |
| **Saturation** (S01_NAKAANA1) | 200円 used |
| **Saturation** (S02_TETSUBAN) | 400円 used |

## 信ぴょう性メトリクス（予測精度の証拠）

### bt別: 予測確率 vs 実的中率
| bt | n | 予測avg | 実的中率 | 校正誤差 | 過信度 | Brier |
|---|---|---|---|---|---|---|
| win | 160 | 0.4828 | 0.3125 | +0.1703 | 🟡+35% | 0.2353 |

### 戦略別: 校正精度 + Brier Skill Score
| sid | bt | n | pred | actual | Brier | BSS | ROI |
|---|---|---|---|---|---|---|---|
| S00 | win | 43 | 0.4285 | 0.1628 | 0.2070 | 🔴-0.52 | 0.421 |
| S01_NAKAANA1 | win | 77 | 0.4786 | 0.3247 | 0.2327 | 🔴-0.06 | 0.868 |
| S02_TETSUBAN | win | 40 | 0.5490 | 0.4500 | 0.2705 | 🔴-0.09 | 0.97 |

### 確率デシル別: 校正カーブ
| 確率帯 | n | 予測avg | 実的中率 | gap |
|---|---|---|---|---|
| 0.30-0.50 | 56 | 0.4000 | 0.2500 | 🔴+0.1500 |
| 0.50+ | 100 | 0.5448 | 0.3600 | 🔴+0.1848 |

## Settlement Ratio データ品質

- 学習済み: 4バンド / fallback: 13バンド
| bt | odds帯 | source | n | ratio |
|---|---|---|---|---|
| win | <3.0 | ✅learned | 215 | 0.818 |
| win | <5.0 | ✅learned | 393 | 0.738 |
| win | <10.0 | ✅learned | 160 | 0.449 |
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
_auto-generated by claude_snapshot.py at 2026-12-04T22:20:02.115900+09:00_