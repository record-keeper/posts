# ClaudeDebug スナップショット

## 🔴 現状: RED

**生成**: 2026-12-05T23:30:01.441375+09:00

### 次に取るべきアクション
> RED最優先: PSI_DRIFT_DETECTED×24 (24h) → ログ/DB確認

### 検出された問題
- 🟡 FINAL_MISSING×140 (24h)
- 🔴 PSI_DRIFT_DETECTED×24 (24h)
- 🔴 CALIBRATION_DRIFT×21 (24h)
- 🔴 STRATEGY_CI_FAIL×16 (24h)
- 🔴 alert_manager dispatch 失敗確定 1件（手動確認必要）

---

## 🔧 AI デバッグキュー（このClaudeが対処）

### 🟡 ANOMALY_SCAN_FINAL_RATIO  ×51  [2026-12-05T22:39:03]
- key: `ANOMALY_SCAN_FINAL_RATIO|`
- **FIX**: scan→final成立率が7日baselineから2σ逸脱。scan/final window設定・odds取得タイミング

### 🔴 CIRCUIT_BREAKER_NO_ACTION  ×51  [2026-12-05T22:39:03]
- key: `CIRCUIT_BREAKER_NO_ACTION|`
- **FIX**: CIRCUIT_BREAKER_TRIP 発動済なのに strategies.json で enabled のまま。enabled:false に切替 or 復旧条件満たしたか確認

### 🔴 PSI_DRIFT_DETECTED  ×51  [2026-12-05T22:39:03]
- key: `PSI_DRIFT_DETECTED|`
- **FIX**: ml_prob 分布の PSI>0.25→モデル入力の分布シフト。校正テーブル再生成 or モデル再学習を検討

### 🔴 STRATEGY_CI_FAIL  ×51  [2026-12-05T22:39:03]
- key: `STRATEGY_CI_FAIL|`
- **FIX**: grid戦略のOOS CI下限<1.0→論文基準で赤字リスク。strategies.json確認

### 🔴 CODE_AUDIT_CIRCUIT_BREAKER_NO_ACTION  ×3  [2026-12-05T22:30:04]
- key: `CODE_AUDIT_CIRCUIT_BREAKER_NO_ACTION|戦略 S01_NAKAANA1 が TRIP してるが enabled のまま`
- **FIX**: CIRCUIT_BREAKER_TRIP 戦略が enabled のまま。enabled:false に

### 🟡 ANOMALY_SCRAPER_FAILURE_BURST  ×1  [2026-12-05T22:17:53]
- key: `ANOMALY_SCRAPER_FAILURE_BURST|`
- **FIX**: 直近1h でscraper 3-retry 全敗多発。boatrace.jp 側timeout / IP ban / DDoS

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-05T21:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 4 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-05T21:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 5 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🔴 CALIBRATION_DRIFT  ×15  [2026-12-05T20:38:03]
- key: `CALIBRATION_DRIFT|`
- **FIX**: 予測確率が実的中率から50%以上乖離→isotonic_calibration.json 再生成 or モデル再学習が必要。EV計算が膨張中

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-05T20:30:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 8 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-05T19:00:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 9 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-05T18:30:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 12 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-05T17:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 6 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-05T15:00:05]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 11 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-05T14:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 10 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-05T12:00:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 7 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-05T06:00:08]
- key: `INSUFFICIENT_SAMPLE|S02_TETSUBAN: n=40<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-05T06:00:08]
- key: `INSUFFICIENT_SAMPLE|S01_NAKAANA1: n=77<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-05T06:00:08]
- key: `INSUFFICIENT_SAMPLE|S00: n=43<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ DRIFT_BUCKET  ×1  [2026-12-05T06:00:08]
- key: `DRIFT_BUCKET|drift +10%〜+30%: n=21 hit%=19.0% ROI=0.51 (コスト 4,500/回収 2,280)`
- **FIX**: ドリフト帯別 ROI 分析の情報。対策検討の材料


以下、詳細セクション（通常読み飛ばし可）

## 環境・コード状態
- git_sha: `<error: Command '['git', '-C', '/opt/boa` dirty=True
- config.json md5: `eb532e851a30cd2f7e69bdf0dfca3f2b`
- strategies.json md5: `06b22dd935785e7947bf9c0f170b69a3`
- numpy=2.4.4 lightgbm=4.6.0 scipy=1.17.1
- **calibration_applied**: True ← predictor.py が校正を呼んでるか
- DB: 19.27MB / last modified 2026-12-05T23:29:03.628663+09:00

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
72 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-05 23:25:04,172 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-05 23:25:04,201 [INFO] predictor: Models loaded OK
2026-12-05 23:25:04,203 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-05 23:26:04,055 [INFO] run_cycle: === run_cycle 23:26:04 ===
2026-12-05 23:26:04,055 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-05 23:26:04,055 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-05 23:26:04,087 [INFO] predictor: Models loaded OK
2026-12-05 23:26:04,089 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-05 23:27:03,973 [INFO] run_cycle: === run_cycle 23:27:03 ===
2026-12-05 23:27:03,973 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-05 23:27:03,973 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-05 23:27:04,017 [INFO] predictor: Models loaded OK
2026-12-05 23:27:04,020 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-05 23:28:03,994 [INFO] run_cycle: === run_cycle 23:28:03 ===
2026-12-05 23:28:03,994 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-05 23:28:03,994 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-05 23:28:04,026 [INFO] predictor: Models loaded OK
2026-12-05 23:28:04,029 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-05 23:29:03,274 [INFO] run_cycle: === run_cycle 23:29:03 ===
2026-12-05 23:29:03,275 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-05 23:29:03,275 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-05 23:29:03,305 [INFO] predictor: Models loaded OK
2026-12-05 23:29:03,307 [INFO] run_cycle: run_cycle done: 0 notifications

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
    "c": 32
  },
  {
    "target": "primary",
    "ok": 1,
    "c": 32
  }
]
```

## Phase別通知記録 (24h)
{'final': 9, 'result': 6, 'scan': 17}

## アラート件数 (24h・種類別)
```
  ANOMALY_SCRAPER_FAILURE_BURST: 204
  FINAL_MISSING: 140
  PSI_DRIFT_DETECTED: 24
  CALIBRATION_DRIFT: 21
  ANOMALY_SCAN_FINAL_RATIO: 19
  CIRCUIT_BREAKER_NO_ACTION: 16
  STRATEGY_CI_FAIL: 16
```

## 戦略別 ROI (7日)
| sid | n | hits | cost | payout | PL | ROI |
|---|---|---|---|---|---|---|
| S00 | 8 | 0 | 2,400 | 0 | -2,400 | 0.0 |
| S01_NAKAANA1 | 14 | 4 | 2,800 | 1,900 | -900 | 0.679 |
| S02_TETSUBAN | 12 | 5 | 2,400 | 1,460 | -940 | 0.608 |

## 直近アラート (24h・新しい順)
```
[23:11:04] FINAL_MISSING: {"deadline": "2026-12-05T12:24:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120517061224", "sid": "S00"}
[23:11:04] FINAL_MISSING: {"deadline": "2026-12-05T12:25:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120511051225", "sid": "S02_TETSUBAN"}
[23:11:04] FINAL_MISSING: {"deadline": "2026-12-05T12:17:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120503041217", "sid": "S01_NAKAANA1"}
[23:11:04] FINAL_MISSING: {"deadline": "2026-12-05T11:25:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120503021125", "sid": "S01_NAKAANA1"}
[23:11:04] ANOMALY_SCAN_FINAL_RATIO: {"abs_drop": 0.245, "baseline_mean": 0.445, "baseline_stdev": 0.115, "kind": "ANOMALY_SCAN_FINAL_RATIO", "today_ratio": 0.2, "today_scan_count": 15, "z_score": -2.14}
[22:56:03] FINAL_MISSING: {"deadline": "2026-12-05T14:15:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120522081415", "sid": "S01_NAKAANA1"}
[22:56:03] FINAL_MISSING: {"deadline": "2026-12-05T14:15:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120522081415", "sid": "S00"}
[22:56:03] FINAL_MISSING: {"deadline": "2026-12-05T13:17:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120522061317", "sid": "S01_NAKAANA1"}
[22:56:03] FINAL_MISSING: {"deadline": "2026-12-05T12:13:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120522041213", "sid": "S00"}
[22:51:04] FINAL_MISSING: {"deadline": "2026-12-05T11:02:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120521061102", "sid": "S00"}
```

## 本日残レース: 0件

## 本日nidレジャー（ID単位完遂突合せ）
- race_schedule: 168件 登録 / 168件 締切済
- 通知発射: scan=15 nid / final=9 nid / result=6 nid
- predictions: 6 / うち結果DB記録済: 6
- ✅ 結果DBあるが通知未発射: 0件 `tools/backfill_result_notifications.py` で救済可
- 🔴 scan後final無しのまま締切: 14件（FINAL_MISSING の温床）

## 直近送信失敗 (24h)
```
```

## 最新 predictions サンプル (計算spot-check用)
| sid | race | bt | combo | p | odds | ev | bet | at |
|---|---|---|---|---|---|---|---|---|
| S02_TETSUBAN | 2012R | win | 1 | 0.5719 | 2.4 | 1.37 | 200 | scan=- drift=- | 20:29:02 |
| S02_TETSUBAN | 204R | win | 1 | 0.5891 | 2.0 | 1.18 | 200 | scan=- drift=- | 16:33:47 |
| S02_TETSUBAN | 039R | win | 1 | 0.5990 | 2.1 | 1.26 | 200 | scan=- drift=- | 14:28:27 |
| S00 | 028R | win | 1 | 0.5735 | 4.0 | 2.29 | 300 | scan=- drift=- | 13:54:49 |
| S01_NAKAANA1 | 172R | win | 1 | 0.3177 | 3.1 | 0.98 | 200 | scan=- drift=- | 10:40:14 |
| S02_TETSUBAN | 213R | win | 1 | 0.5990 | 2.3 | 1.38 | 200 | scan=- drift=- | 09:37:14 |
| S02_TETSUBAN | 2012R | win | 1 | 0.5891 | 2.1 | 1.24 | 200 | scan=- drift=- | 20:30:47 |
| S01_NAKAANA1 | 193R | win | 1 | 0.4111 | 3.9 | 1.60 | 200 | scan=- drift=- | 18:33:13 |
| S02_TETSUBAN | 055R | win | 1 | 0.5334 | 2.1 | 1.12 | 200 | scan=- drift=- | 12:25:39 |
| S00 | 082R | win | 1 | 0.5174 | 4.5 | 2.33 | 300 | scan=- drift=- | 10:48:00 |

## オッズドリフト統計 (7日)

| bt | n | avg | min | max | down10 | collapse(≤-30%) | any_large(≥10%) |
|---|---|---|---|---|---|---|---|
| win | 12 | +29.0% | -38.1% | +273.0% | 3 | 1 | 10 |

## 校正テーブル合格状況

- total: 27 グループ
- passed: 19
- failed: 8 — `2f|4, 2f|5, 3f|2, 3f|3, 3f|4, 3t|1, 3t|4, 3t|5`
- 主力グループ状態: ✅ (全12グループ合格)

## SRE Golden Signals (24h)

| Signal | Value |
|---|---|
| **Latency** (scan→final avg) | 394.7s |
| **Latency** (scan→final max) | 527.5s |
| **Traffic** (notifications 24h) | 32 |
| **Errors** (send fail rate) | ✅ 0.0% |
| **Saturation** (S00) | 300円 used |
| **Saturation** (S01_NAKAANA1) | 200円 used |
| **Saturation** (S02_TETSUBAN) | 800円 used |

## 信ぴょう性メトリクス（予測精度の証拠）

### bt別: 予測確率 vs 実的中率
| bt | n | 予測avg | 実的中率 | 校正誤差 | 過信度 | Brier |
|---|---|---|---|---|---|---|
| win | 164 | 0.4838 | 0.3171 | +0.1667 | 🟡+34% | 0.2340 |

### 戦略別: 校正精度 + Brier Skill Score
| sid | bt | n | pred | actual | Brier | BSS | ROI |
|---|---|---|---|---|---|---|---|
| S00 | win | 44 | 0.4318 | 0.1591 | 0.2098 | 🔴-0.57 | 0.411 |
| S01_NAKAANA1 | win | 78 | 0.4766 | 0.3205 | 0.2311 | 🔴-0.06 | 0.856 |
| S02_TETSUBAN | win | 42 | 0.5517 | 0.4762 | 0.2649 | 🔴-0.06 | 0.979 |

### 確率デシル別: 校正カーブ
| 確率帯 | n | 予測avg | 実的中率 | gap |
|---|---|---|---|---|
| 0.30-0.50 | 57 | 0.3986 | 0.2456 | 🔴+0.1529 |
| 0.50+ | 103 | 0.5462 | 0.3689 | 🔴+0.1773 |

## Settlement Ratio データ品質

- 学習済み: 4バンド / fallback: 13バンド
| bt | odds帯 | source | n | ratio |
|---|---|---|---|---|
| win | <3.0 | ✅learned | 218 | 0.814 |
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
_auto-generated by claude_snapshot.py at 2026-12-05T23:30:01.441375+09:00_