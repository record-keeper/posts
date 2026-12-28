# ClaudeDebug スナップショット

## 🔴 現状: RED

**生成**: 2026-12-28T13:20:02.167213+09:00

### 次に取るべきアクション
> RED最優先: PSI_DRIFT_DETECTED×27 (24h) → ログ/DB確認

### 検出された問題
- 🟡 FINAL_MISSING×192 (24h)
- 🔴 PSI_DRIFT_DETECTED×27 (24h)
- 🔴 STRATEGY_CI_FAIL×16 (24h)
- 🔴 CIRCUIT_BREAKER_TRIP×2 (24h)
- 🔴 alert_manager dispatch 失敗確定 1件（手動確認必要）

---

## 🔧 AI デバッグキュー（このClaudeが対処）

### 🟡 ANOMALY_SCRAPER_FAILURE_BURST  ×2  [2026-12-28T13:13:12]
- key: `ANOMALY_SCRAPER_FAILURE_BURST|`
- **FIX**: 直近1h でscraper 3-retry 全敗多発。boatrace.jp 側timeout / IP ban / DDoS

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-28T13:00:04]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 12 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_SCAN_FINAL_RATIO  ×5  [2026-12-28T12:54:09]
- key: `ANOMALY_SCAN_FINAL_RATIO|`
- **FIX**: scan→final成立率が7日baselineから2σ逸脱。scan/final window設定・odds取得タイミング

### 🔴 CIRCUIT_BREAKER_NO_ACTION  ×8  [2026-12-28T12:30:17]
- key: `CIRCUIT_BREAKER_NO_ACTION|`
- **FIX**: CIRCUIT_BREAKER_TRIP 発動済なのに strategies.json で enabled のまま。enabled:false に切替 or 復旧条件満たしたか確認

### 🔴 CODE_AUDIT_CIRCUIT_BREAKER_NO_ACTION  ×2  [2026-12-28T12:30:03]
- key: `CODE_AUDIT_CIRCUIT_BREAKER_NO_ACTION|戦略 S01_NAKAANA1 が TRIP してるが enabled のまま`
- **FIX**: CIRCUIT_BREAKER_TRIP 戦略が enabled のまま。enabled:false に

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-28T12:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 9 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🔴 CIRCUIT_BREAKER_TRIP  ×9  [2026-12-28T12:25:18]
- key: `CIRCUIT_BREAKER_TRIP|`
- **FIX**: 7日ROI<0.7→戦略を enabled:false にして原因調査。校正ドリフトか市場変化を確認

### 🔴 PSI_DRIFT_DETECTED  ×10  [2026-12-28T12:18:19]
- key: `PSI_DRIFT_DETECTED|`
- **FIX**: ml_prob 分布の PSI>0.25→モデル入力の分布シフト。校正テーブル再生成 or モデル再学習を検討

### 🔴 STRATEGY_CI_FAIL  ×10  [2026-12-28T12:18:19]
- key: `STRATEGY_CI_FAIL|`
- **FIX**: grid戦略のOOS CI下限<1.0→論文基準で赤字リスク。strategies.json確認

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-28T11:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 5 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-28T10:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 4 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-28T06:00:05]
- key: `INSUFFICIENT_SAMPLE|S02_TETSUBAN: n=41<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### 🟡 ORPHAN_SCAN  ×1  [2026-12-28T06:00:05]
- key: `ORPHAN_SCAN|310 件の scan に final/retreat 追従無し`
- **FIX**: scan 後 final も retreat も無い→当該レースの final 窓が短すぎ/fetch 失敗

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-28T06:00:05]
- key: `CALIBRATION_LIVE|decile 0.30-0.40: n=7 pred=0.3177 actual=0.0000 gap=+0.3177`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-28T06:00:05]
- key: `INSUFFICIENT_SAMPLE|S00: n=37<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-28T06:00:05]
- key: `INSUFFICIENT_SAMPLE|S01_NAKAANA1: n=68<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-28T06:00:05]
- key: `CALIBRATION_LIVE|decile 0.40-0.50: n=31 pred=0.4338 actual=0.1935 gap=+0.2402`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-28T06:00:05]
- key: `ROI_STAT|S00: n=37 hit%=21.6% hit_CI[Bonf]=[8.4,45.2]% ROI=0.55 ROI_boot95=[0.21,0.99]`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-28T06:00:05]
- key: `ROI_STAT|S01_NAKAANA1: n=68 hit%=20.6% hit_CI[Bonf]=[10.1,37.5]% ROI=0.41 ROI_boot95=[0.2`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-28T06:00:05]
- key: `ROI_STAT|S02_TETSUBAN: n=41 hit%=65.9% hit_CI[Bonf]=[43.5,82.8]% ROI=1.03 ROI_boot95=[0.7`
- **FIX**: 統計サマリ情報。判定ではなく参照用


以下、詳細セクション（通常読み飛ばし可）

## 環境・コード状態
- git_sha: `<error: Command '['git', '-C', '/opt/boa` dirty=True
- config.json md5: `eb532e851a30cd2f7e69bdf0dfca3f2b`
- strategies.json md5: `06b22dd935785e7947bf9c0f170b69a3`
- numpy=2.4.4 lightgbm=4.6.0 scipy=1.17.1
- **calibration_applied**: True ← predictor.py が校正を呼んでるか
- DB: 20.52MB / last modified 2026-12-28T13:17:58.128165+09:00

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
c/race/oddstf?rno=7&jcd=02&hd=20261228: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-28 13:17:57,897 [INFO] scraper: odds_win: 3/6 parsed
2026-12-28 13:17:57,897 [INFO] scraper: fetch_race 02/7: boats=6 odds=188/191
2026-12-28 13:17:57,900 [INFO] predictor: CALIBRATION_MODE=on
2026-12-28 13:17:57,900 [INFO] predictor: combos: {'win': 3, '2t': 30, '3t': 120}
2026-12-28 13:17:57,904 [INFO] run_cycle: fetched 02/7 [scan]: 153 combos
2026-12-28 13:17:58,006 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-28 13:18:03,399 [INFO] run_cycle: === run_cycle 13:18:03 ===
2026-12-28 13:18:03,399 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-28 13:18:03,399 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-28 13:18:03,438 [INFO] predictor: Models loaded OK
2026-12-28 13:18:34,108 [INFO] scraper: odds3t: 120/120 parsed
2026-12-28 13:18:43,260 [INFO] scraper: odds3f: 20/20 parsed
2026-12-28 13:18:53,465 [INFO] scraper: odds2t: 29/30 parsed
2026-12-28 13:18:53,466 [INFO] scraper: odds2f: 13/15 parsed
2026-12-28 13:19:03,804 [INFO] scraper: odds_win: 3/6 parsed
2026-12-28 13:19:03,804 [INFO] scraper: fetch_race 17/8: boats=6 odds=185/191
2026-12-28 13:19:03,807 [INFO] predictor: CALIBRATION_MODE=on
2026-12-28 13:19:03,807 [INFO] predictor: combos: {'win': 3, '2t': 29, '3t': 120}
2026-12-28 13:19:03,811 [INFO] run_cycle: fetched 17/8 [scan]: 152 combos
2026-12-28 13:19:33,509 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/odds3t?rno=4&jcd=12&hd=20261228: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-28 13:19:43,704 [INFO] scraper: odds3t: 120/120 parsed
2026-12-28 13:19:52,871 [INFO] scraper: odds3f: 20/20 parsed
2026-12-28 13:20:02,120 [INFO] scraper: odds2t: 30/30 parsed
2026-12-28 13:20:02,121 [INFO] scraper: odds2f: 15/15 parsed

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
    "c": 46
  },
  {
    "target": "primary",
    "ok": 1,
    "c": 46
  }
]
```

## Phase別通知記録 (24h)
{'final': 13, 'result': 9, 'scan': 24}

## アラート件数 (24h・種類別)
```
  ANOMALY_SCRAPER_FAILURE_BURST: 224
  FINAL_MISSING: 192
  PSI_DRIFT_DETECTED: 27
  ANOMALY_SCAN_FINAL_RATIO: 18
  STRATEGY_CI_FAIL: 16
  CIRCUIT_BREAKER_TRIP: 2
  ANOMALY_BET_VOLUME_SPIKE: 1
  CIRCUIT_BREAKER_NO_ACTION: 1
```

## 戦略別 ROI (7日)
| sid | n | hits | cost | payout | PL | ROI |
|---|---|---|---|---|---|---|
| S00 | 9 | 1 | 2,700 | 360 | -2,340 | 0.133 |
| S01_NAKAANA1 | 20 | 4 | 4,000 | 1,660 | -2,340 | 0.415 |
| S02_TETSUBAN | 10 | 8 | 2,000 | 2,680 | +680 | 1.34 |

## 直近アラート (24h・新しい順)
```
[13:17:58] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 9, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 500}
[13:13:12] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 9, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 502}
[13:13:12] ANOMALY_SCAN_FINAL_RATIO: {"abs_drop": 0.263, "baseline_mean": 0.445, "baseline_stdev": 0.186, "kind": "ANOMALY_SCAN_FINAL_RATIO", "today_ratio": 0.182, "today_scan_count": 11, "z_score": -1.42}
[13:05:56] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 12, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 499}
[13:05:56] ANOMALY_SCAN_FINAL_RATIO: {"abs_drop": 0.245, "baseline_mean": 0.445, "baseline_stdev": 0.186, "kind": "ANOMALY_SCAN_FINAL_RATIO", "today_ratio": 0.2, "today_scan_count": 10, "z_score": -1.32}
[12:59:22] FINAL_MISSING: {"deadline": "2026-12-28T12:25:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122814091225", "sid": "S01_NAKAANA1"}
[12:59:22] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 12, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 506}
[12:54:09] FINAL_MISSING: {"deadline": "2026-12-28T11:18:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122804021118", "sid": "S01_NAKAANA1"}
[12:54:09] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 12, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 508}
[12:54:09] ANOMALY_SCAN_FINAL_RATIO: {"abs_drop": 0.223, "baseline_mean": 0.445, "baseline_stdev": 0.186, "kind": "ANOMALY_SCAN_FINAL_RATIO", "today_ratio": 0.222, "today_scan_count": 9, "z_score": -1.2}
```

## 本日残レース: 103件

## 本日nidレジャー（ID単位完遂突合せ）
- race_schedule: 180件 登録 / 77件 締切済
- 通知発射: scan=11 nid / final=4 nid / result=4 nid
- predictions: 4 / うち結果DB記録済: 4
- ✅ 結果DBあるが通知未発射: 0件 `tools/backfill_result_notifications.py` で救済可
- 🔴 scan後final無しのまま締切: 10件（FINAL_MISSING の温床）

## 直近送信失敗 (24h)
```
```

## 最新 predictions サンプル (計算spot-check用)
| sid | race | bt | combo | p | odds | ev | bet | at |
|---|---|---|---|---|---|---|---|---|
| S01_NAKAANA1 | 055R | win | 1 | 0.5990 | 3.9 | 2.34 | 200 | scan=4.0 drift=-2.5% | 12:20:14 |
| S01_NAKAANA1 | 164R | win | 1 | 0.5174 | 3.0 | 1.55 | 200 | scan=- drift=- | 12:08:03 |
| S00 | 054R | win | 1 | 0.4111 | 6.1 | 2.51 | 300 | scan=7.8 drift=-21.8% | 11:53:37 |
| S01_NAKAANA1 | 033R | win | 1 | 0.5334 | 3.1 | 1.65 | 200 | scan=- drift=- | 11:49:35 |
| S02_TETSUBAN | 076R | win | 1 | 0.5735 | 2.1 | 1.20 | 200 | scan=- drift=- | 17:25:50 |
| S01_NAKAANA1 | 074R | win | 1 | 0.4111 | 4.5 | 1.85 | 200 | scan=- drift=- | 16:33:12 |
| S01_NAKAANA1 | 073R | win | 1 | 0.5174 | 3.2 | 1.66 | 200 | scan=- drift=- | 16:08:02 |
| S02_TETSUBAN | 0312R | win | 1 | 0.5735 | 2.7 | 1.55 | 200 | scan=- drift=- | 15:59:24 |
| S01_NAKAANA1 | 177R | win | 1 | 0.5476 | 3.1 | 1.70 | 200 | scan=- drift=- | 13:04:25 |
| S01_NAKAANA1 | 033R | win | 1 | 0.5735 | 4.5 | 2.58 | 200 | scan=- drift=- | 11:50:13 |

## オッズドリフト統計 (7日)

| bt | n | avg | min | max | down10 | collapse(≤-30%) | any_large(≥10%) |
|---|---|---|---|---|---|---|---|
| win | 10 | -2.9% | -42.6% | +35.0% | 3 | 2 | 6 |

## 校正テーブル合格状況

- total: 27 グループ
- passed: 19
- failed: 8 — `2f|4, 2f|5, 3f|2, 3f|3, 3f|4, 3t|1, 3t|4, 3t|5`
- 主力グループ状態: ✅ (全12グループ合格)

## SRE Golden Signals (24h)

| Signal | Value |
|---|---|
| **Latency** (scan→final avg) | 384.7s |
| **Latency** (scan→final max) | 503.0s |
| **Traffic** (notifications 24h) | 46 |
| **Errors** (send fail rate) | ✅ 0.0% |
| **Saturation** (S00) | 300円 used |
| **Saturation** (S01_NAKAANA1) | 600円 used |

## 信ぴょう性メトリクス（予測精度の証拠）

### bt別: 予測確率 vs 実的中率
| bt | n | 予測avg | 実的中率 | 校正誤差 | 過信度 | Brier |
|---|---|---|---|---|---|---|
| win | 147 | 0.4940 | 0.3401 | +0.1538 | 🟡+31% | 0.2326 |

### 戦略別: 校正精度 + Brier Skill Score
| sid | bt | n | pred | actual | Brier | BSS | ROI |
|---|---|---|---|---|---|---|---|
| S00 | win | 38 | 0.4348 | 0.2105 | 0.2216 | 🔴-0.33 | 0.539 |
| S01_NAKAANA1 | win | 68 | 0.4925 | 0.2206 | 0.2328 | 🔴-0.35 | 0.438 |
| S02_TETSUBAN | win | 41 | 0.5511 | 0.6585 | 0.2424 | 🔴-0.08 | 1.029 |

### 確率デシル別: 校正カーブ
| 確率帯 | n | 予測avg | 実的中率 | gap |
|---|---|---|---|---|
| 0.30-0.50 | 38 | 0.4124 | 0.1579 | 🔴+0.2545 |
| 0.50+ | 101 | 0.5517 | 0.4257 | 🔴+0.1259 |

## Settlement Ratio データ品質

- 学習済み: 4バンド / fallback: 13バンド
| bt | odds帯 | source | n | ratio |
|---|---|---|---|---|
| win | <3.0 | ✅learned | 240 | 0.801 |
| win | <5.0 | ✅learned | 407 | 0.731 |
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
_auto-generated by claude_snapshot.py at 2026-12-28T13:20:02.167213+09:00_