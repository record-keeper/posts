# ClaudeDebug スナップショット

## 🔴 現状: RED

**生成**: 2026-12-12T16:00:02.032591+09:00

### 次に取るべきアクション
> RED最優先: PSI_DRIFT_DETECTED×29 (24h) → ログ/DB確認

### 検出された問題
- 🟡 FINAL_MISSING×129 (24h)
- 🔴 PSI_DRIFT_DETECTED×29 (24h)
- 🔴 STRATEGY_CI_FAIL×17 (24h)
- 🔴 alert_manager dispatch 失敗確定 1件（手動確認必要）

---

## 🔧 AI デバッグキュー（このClaudeが対処）

### 🟡 ANOMALY_SCRAPER_FAILURE_BURST  ×2  [2026-12-12T15:56:26]
- key: `ANOMALY_SCRAPER_FAILURE_BURST|`
- **FIX**: 直近1h でscraper 3-retry 全敗多発。boatrace.jp 側timeout / IP ban / DDoS

### 🟡 ANOMALY_ODDS_SHIFT  ×4  [2026-12-12T15:50:23]
- key: `ANOMALY_ODDS_SHIFT|`
- **FIX**: odds 分布が2σシフト。scraper format変化・市場変動・戦略filterレンジ変更

### 🔴 PSI_DRIFT_DETECTED  ×10  [2026-12-12T15:26:40]
- key: `PSI_DRIFT_DETECTED|`
- **FIX**: ml_prob 分布の PSI>0.25→モデル入力の分布シフト。校正テーブル再生成 or モデル再学習を検討

### 🔴 STRATEGY_CI_FAIL  ×10  [2026-12-12T15:26:40]
- key: `STRATEGY_CI_FAIL|`
- **FIX**: grid戦略のOOS CI下限<1.0→論文基準で赤字リスク。strategies.json確認

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-12T15:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 12 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-12T14:30:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 11 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-12T13:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 8 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-12T13:00:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 7 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-12T12:30:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 9 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-12T12:00:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 10 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-12T11:30:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 13 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_SCAN_FINAL_RATIO  ×3  [2026-12-12T11:16:38]
- key: `ANOMALY_SCAN_FINAL_RATIO|`
- **FIX**: scan→final成立率が7日baselineから2σ逸脱。scan/final window設定・odds取得タイミング

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-12T10:00:07]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 5 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-12T06:00:12]
- key: `INSUFFICIENT_SAMPLE|S01_NAKAANA1: n=80<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-12T06:00:12]
- key: `INSUFFICIENT_SAMPLE|S02_TETSUBAN: n=43<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-12T06:00:12]
- key: `CALIBRATION_LIVE|decile 0.40-0.50: n=40 pred=0.4353 actual=0.3000 gap=+0.1353`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-12T06:00:12]
- key: `ROI_STAT|S01_NAKAANA1: n=80 hit%=31.2% hit_CI[Bonf]=[18.7,47.4]% ROI=0.76 ROI_boot95=[0.4`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-12T06:00:12]
- key: `ROI_STAT|S00: n=42 hit%=16.7% hit_CI[Bonf]=[6.0,38.3]% ROI=0.34 ROI_boot95=[0.12,0.61]`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-12T06:00:12]
- key: `ROI_STAT|S02_TETSUBAN: n=43 hit%=51.2% hit_CI[Bonf]=[30.8,71.1]% ROI=1.03 ROI_boot95=[0.6`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### 🟡 ORPHAN_SCAN  ×1  [2026-12-12T06:00:12]
- key: `ORPHAN_SCAN|304 件の scan に final/retreat 追従無し`
- **FIX**: scan 後 final も retreat も無い→当該レースの final 窓が短すぎ/fetch 失敗


以下、詳細セクション（通常読み飛ばし可）

## 環境・コード状態
- git_sha: `<error: Command '['git', '-C', '/opt/boa` dirty=True
- config.json md5: `eb532e851a30cd2f7e69bdf0dfca3f2b`
- strategies.json md5: `06b22dd935785e7947bf9c0f170b69a3`
- numpy=2.4.4 lightgbm=4.6.0 scipy=1.17.1
- **calibration_applied**: True ← predictor.py が校正を呼んでるか
- DB: 19.64MB / last modified 2026-12-12T15:59:34.349194+09:00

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
 OK
2026-12-12 15:57:25,084 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/beforeinfo?rno=12&jcd=06&hd=20261212: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-12 15:57:44,521 [INFO] scraper: odds3t: 120/120 parsed
2026-12-12 15:57:54,617 [INFO] scraper: odds3f: 20/20 parsed
2026-12-12 15:58:04,698 [INFO] scraper: odds2t: 30/30 parsed
2026-12-12 15:58:04,699 [INFO] scraper: odds2f: 15/15 parsed
2026-12-12 15:58:14,836 [INFO] scraper: odds_win: 6/6 parsed
2026-12-12 15:58:14,836 [INFO] scraper: fetch_race 06/12: boats=6 odds=191/191
2026-12-12 15:58:14,840 [INFO] predictor: CALIBRATION_MODE=on
2026-12-12 15:58:14,840 [INFO] predictor: combos: {'win': 6, '2t': 30, '3t': 120}
2026-12-12 15:58:14,843 [INFO] run_cycle: fetched 06/12 [final]: 156 combos
2026-12-12 15:58:26,047 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/racelist?rno=3&jcd=20&hd=20261212: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-12 15:58:47,302 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/beforeinfo?rno=3&jcd=20&hd=20261212: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-12 15:59:05,574 [INFO] scraper: odds3t: 120/120 parsed
2026-12-12 15:59:15,667 [INFO] scraper: odds3f: 20/20 parsed
2026-12-12 15:59:24,815 [INFO] scraper: odds2t: 30/30 parsed
2026-12-12 15:59:24,816 [INFO] scraper: odds2f: 15/15 parsed
2026-12-12 15:59:33,936 [INFO] scraper: odds_win: 2/6 parsed
2026-12-12 15:59:33,936 [INFO] scraper: fetch_race 20/3: boats=6 odds=187/191
2026-12-12 15:59:33,938 [INFO] predictor: CALIBRATION_MODE=on
2026-12-12 15:59:33,938 [INFO] predictor: combos: {'win': 2, '2t': 30, '3t': 120}
2026-12-12 15:59:33,942 [INFO] run_cycle: fetched 20/3 [scan]: 152 combos
2026-12-12 15:59:34,055 [INFO] run_cycle: run_cycle done: 0 notifications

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
{'final': 11, 'result': 4, 'scan': 23}

## アラート件数 (24h・種類別)
```
  ANOMALY_SCRAPER_FAILURE_BURST: 249
  FINAL_MISSING: 129
  PSI_DRIFT_DETECTED: 29
  STRATEGY_CI_FAIL: 17
  ANOMALY_ODDS_SHIFT: 3
  ANOMALY_SCAN_FINAL_RATIO: 2
  ANOMALY_BET_VOLUME_SPIKE: 1
```

## 戦略別 ROI (7日)
| sid | n | hits | cost | payout | PL | ROI |
|---|---|---|---|---|---|---|
| S00 | 7 | 2 | 2,100 | 1,080 | -1,020 | 0.514 |
| S01_NAKAANA1 | 17 | 5 | 3,400 | 1,580 | -1,820 | 0.465 |
| S02_TETSUBAN | 12 | 10 | 2,400 | 3,000 | +600 | 1.25 |

## 直近アラート (24h・新しい順)
```
[15:59:34] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 8, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 500}
[15:56:26] FINAL_MISSING: {"deadline": "2026-12-12T11:10:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121216021110", "sid": "S01_NAKAANA1"}
[15:56:26] FINAL_MISSING: {"deadline": "2026-12-12T11:10:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121216021110", "sid": "S00"}
[15:56:26] FINAL_MISSING: {"deadline": "2026-12-12T13:21:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121209071321", "sid": "S01_NAKAANA1"}
[15:56:26] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 8, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 493}
[15:51:03] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 9, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 497}
[15:50:22] FINAL_MISSING: {"deadline": "2026-12-12T14:17:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121216081417", "sid": "S00"}
[15:50:22] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 9, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 502}
[15:50:22] ANOMALY_ODDS_SHIFT: {"baseline_mean": 3.28, "baseline_n": 41, "baseline_stdev": 1.0, "kind": "ANOMALY_ODDS_SHIFT", "today_mean": 8.9, "today_n": 3, "z_score": 5.63}
[15:46:20] FINAL_MISSING: {"deadline": "2026-12-12T11:04:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121209021104", "sid": "S01_NAKAANA1"}
```

## 本日残レース: 33件

## 本日nidレジャー（ID単位完遂突合せ）
- race_schedule: 168件 登録 / 135件 締切済
- 通知発射: scan=18 nid / final=7 nid / result=3 nid
- predictions: 3 / うち結果DB記録済: 3
- ✅ 結果DBあるが通知未発射: 0件 `tools/backfill_result_notifications.py` で救済可
- 🔴 scan後final無しのまま締切: 15件（FINAL_MISSING の温床）

## 直近送信失敗 (24h)
```
```

## 最新 predictions サンプル (計算spot-check用)
| sid | race | bt | combo | p | odds | ev | bet | at |
|---|---|---|---|---|---|---|---|---|
| S01_NAKAANA1 | 058R | win | 1 | 0.5123 | 3.1 | 1.59 | 200 | scan=- drift=- | 13:42:50 |
| S00 | 118R | win | 1 | 0.5123 | 21.3 | 10.91 | 300 | scan=- drift=- | 13:37:26 |
| S02_TETSUBAN | 212R | win | 1 | 0.5123 | 2.3 | 1.18 | 200 | scan=2.2 drift=+4.5% | 09:15:24 |
| S02_TETSUBAN | 205R | win | 1 | 0.4111 | 2.3 | 0.95 | 200 | scan=- drift=- | 16:59:19 |
| S02_TETSUBAN | 2112R | win | 1 | 0.5174 | 2.6 | 1.35 | 200 | scan=- drift=- | 14:20:25 |
| S01_NAKAANA1 | 098R | win | 1 | 0.5735 | 3.4 | 1.95 | 200 | scan=- drift=- | 13:47:49 |
| S01_NAKAANA1 | 097R | win | 1 | 0.4989 | 4.2 | 2.10 | 200 | scan=- drift=- | 13:21:43 |
| S00 | 097R | win | 1 | 0.4989 | 4.2 | 2.10 | 300 | scan=5.6 drift=-25.0% | 13:21:40 |
| S01_NAKAANA1 | 177R | win | 1 | 0.3177 | 4.5 | 1.43 | 200 | scan=- drift=- | 13:09:26 |
| S00 | 219R | win | 1 | 0.1760 | 5.8 | 1.02 | 300 | scan=5.8 drift=+0.0% | 12:35:13 |

## オッズドリフト統計 (7日)

| bt | n | avg | min | max | down10 | collapse(≤-30%) | any_large(≥10%) |
|---|---|---|---|---|---|---|---|
| win | 14 | -2.2% | -31.7% | +26.1% | 3 | 1 | 5 |

## 校正テーブル合格状況

- total: 27 グループ
- passed: 19
- failed: 8 — `2f|4, 2f|5, 3f|2, 3f|3, 3f|4, 3t|1, 3t|4, 3t|5`
- 主力グループ状態: ✅ (全12グループ合格)

## SRE Golden Signals (24h)

| Signal | Value |
|---|---|
| **Latency** (scan→final avg) | 375.7s |
| **Latency** (scan→final max) | 634.8s |
| **Traffic** (notifications 24h) | 38 |
| **Errors** (send fail rate) | ✅ 0.0% |
| **Saturation** (S00) | 300円 used |
| **Saturation** (S01_NAKAANA1) | 200円 used |
| **Saturation** (S02_TETSUBAN) | 200円 used |

## 信ぴょう性メトリクス（予測精度の証拠）

### bt別: 予測確率 vs 実的中率
| bt | n | 予測avg | 実的中率 | 校正誤差 | 過信度 | Brier |
|---|---|---|---|---|---|---|
| win | 159 | 0.4938 | 0.3459 | +0.1479 | 🟡+30% | 0.2374 |

### 戦略別: 校正精度 + Brier Skill Score
| sid | bt | n | pred | actual | Brier | BSS | ROI |
|---|---|---|---|---|---|---|---|
| S00 | win | 38 | 0.4546 | 0.1579 | 0.2154 | 🔴-0.62 | 0.329 |
| S01_NAKAANA1 | win | 77 | 0.4827 | 0.3377 | 0.2336 | 🔴-0.04 | 0.804 |
| S02_TETSUBAN | win | 44 | 0.5470 | 0.5227 | 0.2631 | 🔴-0.05 | 1.039 |

### 確率デシル別: 校正カーブ
| 確率帯 | n | 予測avg | 実的中率 | gap |
|---|---|---|---|---|
| 0.30-0.50 | 50 | 0.4080 | 0.2600 | 🔴+0.1480 |
| 0.50+ | 105 | 0.5486 | 0.4000 | 🔴+0.1486 |

## Settlement Ratio データ品質

- 学習済み: 4バンド / fallback: 13バンド
| bt | odds帯 | source | n | ratio |
|---|---|---|---|---|
| win | <3.0 | ✅learned | 226 | 0.81 |
| win | <5.0 | ✅learned | 400 | 0.733 |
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
_auto-generated by claude_snapshot.py at 2026-12-12T16:00:02.032591+09:00_