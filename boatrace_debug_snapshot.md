# ClaudeDebug スナップショット

## 🔴 現状: RED

**生成**: 2026-12-13T15:10:01.336574+09:00

### 次に取るべきアクション
> RED最優先: PSI_DRIFT_DETECTED×25 (24h) → ログ/DB確認

### 検出された問題
- 🟡 FINAL_MISSING×152 (24h)
- 🔴 PSI_DRIFT_DETECTED×25 (24h)
- 🔴 STRATEGY_CI_FAIL×17 (24h)
- 🟡 LARGE_ODDS_DRIFT×2 (24h)
- 🔴 alert_manager dispatch 失敗確定 1件（手動確認必要）

---

## 🔧 AI デバッグキュー（このClaudeが対処）

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-13T15:00:04]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 9 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_SCRAPER_FAILURE_BURST  ×10  [2026-12-13T14:31:04]
- key: `ANOMALY_SCRAPER_FAILURE_BURST|`
- **FIX**: 直近1h でscraper 3-retry 全敗多発。boatrace.jp 側timeout / IP ban / DDoS

### 🟡 ANOMALY_SCAN_FINAL_RATIO  ×10  [2026-12-13T14:31:04]
- key: `ANOMALY_SCAN_FINAL_RATIO|`
- **FIX**: scan→final成立率が7日baselineから2σ逸脱。scan/final window設定・odds取得タイミング

### 🔴 PSI_DRIFT_DETECTED  ×13  [2026-12-13T14:13:36]
- key: `PSI_DRIFT_DETECTED|`
- **FIX**: ml_prob 分布の PSI>0.25→モデル入力の分布シフト。校正テーブル再生成 or モデル再学習を検討

### 🔴 STRATEGY_CI_FAIL  ×13  [2026-12-13T14:13:36]
- key: `STRATEGY_CI_FAIL|`
- **FIX**: grid戦略のOOS CI下限<1.0→論文基準で赤字リスク。strategies.json確認

### 🟡 ANOMALY_BET_VOLUME_DROP  ×2  [2026-12-13T14:05:24]
- key: `ANOMALY_BET_VOLUME_DROP|`
- **FIX**: 本日のbet数が7日baselineから2σ低下。戦略filter/ scan fix/run_cycle停止を疑え

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-13T14:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 10 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-13T13:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 6 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-13T13:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 4 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-13T11:00:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 12 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-13T10:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 7 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-13T06:00:10]
- key: `INSUFFICIENT_SAMPLE|S02_TETSUBAN: n=45<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-13T06:00:10]
- key: `INSUFFICIENT_SAMPLE|S01_NAKAANA1: n=78<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ ROI_STAT  ×1  [2026-12-13T06:00:10]
- key: `ROI_STAT|S00: n=39 hit%=17.9% hit_CI[Bonf]=[6.5,40.7]% ROI=0.35 ROI_boot95=[0.13,0.62]`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-13T06:00:10]
- key: `INSUFFICIENT_SAMPLE|S00: n=39<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ ROI_STAT  ×1  [2026-12-13T06:00:10]
- key: `ROI_STAT|S01_NAKAANA1: n=78 hit%=33.3% hit_CI[Bonf]=[20.2,49.7]% ROI=0.79 ROI_boot95=[0.5`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-13T06:00:10]
- key: `ROI_STAT|S02_TETSUBAN: n=45 hit%=53.3% hit_CI[Bonf]=[33.1,72.5]% ROI=1.05 ROI_boot95=[0.6`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### 🟡 ORPHAN_SCAN  ×1  [2026-12-13T06:00:10]
- key: `ORPHAN_SCAN|310 件の scan に final/retreat 追従無し`
- **FIX**: scan 後 final も retreat も無い→当該レースの final 窓が短すぎ/fetch 失敗

### ℹ️ DRIFT_BUCKET  ×1  [2026-12-13T06:00:10]
- key: `DRIFT_BUCKET|drift -10%〜+10%: n=26 hit%=26.9% ROI=0.72 (コスト 5,600/回収 4,060)`
- **FIX**: ドリフト帯別 ROI 分析の情報。対策検討の材料

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-13T06:00:10]
- key: `CALIBRATION_LIVE|bt=win: n=162 pred=0.4943 actual=0.3519 error=+0.1424 (+29%) brier=0.2377 [OVERC`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用


以下、詳細セクション（通常読み飛ばし可）

## 環境・コード状態
- git_sha: `<error: Command '['git', '-C', '/opt/boa` dirty=True
- config.json md5: `eb532e851a30cd2f7e69bdf0dfca3f2b`
- strategies.json md5: `06b22dd935785e7947bf9c0f170b69a3`
- numpy=2.4.4 lightgbm=4.6.0 scipy=1.17.1
- **calibration_applied**: True ← predictor.py が校正を呼んでるか
- DB: 19.71MB / last modified 2026-12-13T15:09:01.656798+09:00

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
sed
2026-12-13 15:06:18,502 [INFO] scraper: fetch_race 16/10: boats=6 odds=188/191
2026-12-13 15:06:18,504 [INFO] predictor: CALIBRATION_MODE=on
2026-12-13 15:06:18,504 [INFO] predictor: combos: {'win': 5, '2t': 28, '3t': 120}
2026-12-13 15:06:18,508 [INFO] run_cycle: fetched 16/10 [scan]: 153 combos
2026-12-13 15:06:18,624 [INFO] run_cycle: run_cycle done: 1 notifications
2026-12-13 15:07:03,889 [INFO] run_cycle: === run_cycle 15:07:03 ===
2026-12-13 15:07:03,889 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-13 15:07:03,889 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-13 15:07:03,932 [INFO] predictor: Models loaded OK
2026-12-13 15:07:34,611 [INFO] scraper: odds3t: 120/120 parsed
2026-12-13 15:07:43,905 [INFO] scraper: odds3f: 20/20 parsed
2026-12-13 15:07:53,147 [INFO] scraper: odds2t: 30/30 parsed
2026-12-13 15:07:53,148 [INFO] scraper: odds2f: 12/15 parsed
2026-12-13 15:08:02,270 [INFO] scraper: odds_win: 6/6 parsed
2026-12-13 15:08:02,270 [INFO] scraper: fetch_race 12/1: boats=6 odds=188/191
2026-12-13 15:08:02,273 [INFO] predictor: CALIBRATION_MODE=on
2026-12-13 15:08:02,273 [INFO] predictor: combos: {'win': 6, '2t': 30, '3t': 120}
2026-12-13 15:08:02,277 [INFO] run_cycle: fetched 12/1 [scan]: 156 combos
2026-12-13 15:08:31,840 [INFO] scraper: odds3t: 120/120 parsed
2026-12-13 15:08:41,974 [INFO] scraper: odds3f: 20/20 parsed
2026-12-13 15:08:52,154 [INFO] scraper: odds2t: 30/30 parsed
2026-12-13 15:08:52,156 [INFO] scraper: odds2f: 15/15 parsed
2026-12-13 15:09:01,317 [INFO] scraper: odds_win: 6/6 parsed
2026-12-13 15:09:01,317 [INFO] scraper: fetch_race 20/1: boats=6 odds=191/191
2026-12-13 15:09:01,327 [INFO] predictor: CALIBRATION_MODE=on
2026-12-13 15:09:01,329 [INFO] predictor: combos: {'win': 6, '2t': 30, '3t': 120}
2026-12-13 15:09:01,337 [INFO] run_cycle: fetched 20/1 [scan]: 156 combos
2026-12-13 15:09:01,451 [INFO] run_cycle: run_cycle done: 0 notifications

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
    "c": 30
  },
  {
    "target": "primary",
    "ok": 1,
    "c": 30
  }
]
```

## Phase別通知記録 (24h)
{'final': 8, 'result': 5, 'scan': 17}

## アラート件数 (24h・種類別)
```
  ANOMALY_SCRAPER_FAILURE_BURST: 239
  FINAL_MISSING: 152
  PSI_DRIFT_DETECTED: 25
  STRATEGY_CI_FAIL: 17
  ANOMALY_SCAN_FINAL_RATIO: 11
  ANOMALY_ODDS_SHIFT: 10
  ANOMALY_BET_VOLUME_DROP: 4
  LARGE_ODDS_DRIFT: 2
```

## 戦略別 ROI (7日)
| sid | n | hits | cost | payout | PL | ROI |
|---|---|---|---|---|---|---|
| S00 | 10 | 4 | 3,000 | 2,130 | -870 | 0.71 |
| S01_NAKAANA1 | 15 | 5 | 3,000 | 1,580 | -1,420 | 0.527 |
| S02_TETSUBAN | 11 | 9 | 2,200 | 2,800 | +600 | 1.273 |

## 直近アラート (24h・新しい順)
```
[15:09:01] PSI_DRIFT_DETECTED: {"bt": "win", "kind": "PSI_DRIFT_DETECTED", "n_baseline": 123, "n_recent": 36, "psi": 0.445}
[15:09:01] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 8, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 490}
[15:06:18] FINAL_MISSING: {"deadline": "2026-12-13T11:25:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121303021125", "sid": "S01_NAKAANA1"}
[15:06:18] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 9, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 492}
[15:06:18] ANOMALY_SCAN_FINAL_RATIO: {"abs_drop": 0.247, "baseline_mean": 0.478, "baseline_stdev": 0.112, "kind": "ANOMALY_SCAN_FINAL_RATIO", "today_ratio": 0.231, "today_scan_count": 13, "z_score": -2.21}
[15:01:34] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 9, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 486}
[14:58:06] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 9, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 489}
[14:49:32] FINAL_MISSING: {"deadline": "2026-12-13T13:15:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121322061315", "sid": "S01_NAKAANA1"}
[14:49:32] FINAL_MISSING: {"deadline": "2026-12-13T14:18:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121309091418", "sid": "S02_TETSUBAN"}
[14:49:32] FINAL_MISSING: {"deadline": "2026-12-13T11:12:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121302021112", "sid": "S01_NAKAANA1"}
```

## 本日残レース: 68件

## 本日nidレジャー（ID単位完遂突合せ）
- race_schedule: 204件 登録 / 136件 締切済
- 通知発射: scan=13 nid / final=4 nid / result=2 nid
- predictions: 2 / うち結果DB記録済: 2
- ✅ 結果DBあるが通知未発射: 0件 `tools/backfill_result_notifications.py` で救済可
- 🔴 scan後final無しのまま締切: 9件（FINAL_MISSING の温床）

## 直近送信失敗 (24h)
```
```

## 最新 predictions サンプル (計算spot-check用)
| sid | race | bt | combo | p | odds | ev | bet | at |
|---|---|---|---|---|---|---|---|---|
| S00 | 168R | win | 1 | 0.4989 | 6.4 | 3.19 | 300 | scan=- drift=- | 14:15:37 |
| S00 | 098R | win | 1 | 0.3177 | 5.8 | 1.84 | 300 | scan=5.4 drift=+7.4% | 13:50:59 |
| S02_TETSUBAN | 209R | win | 1 | 0.4989 | 2.3 | 1.15 | 200 | scan=2.7 drift=-14.8% | 18:52:22 |
| S00 | 208R | win | 1 | 0.5334 | 4.0 | 2.13 | 300 | scan=4.9 drift=-18.4% | 18:21:13 |
| S01_NAKAANA1 | 204R | win | 1 | 0.5334 | 3.5 | 1.87 | 200 | scan=3.0 drift=+16.7% | 16:33:45 |
| S01_NAKAANA1 | 058R | win | 1 | 0.5123 | 3.1 | 1.59 | 200 | scan=- drift=- | 13:42:50 |
| S00 | 118R | win | 1 | 0.5123 | 21.3 | 10.91 | 300 | scan=- drift=- | 13:37:26 |
| S02_TETSUBAN | 212R | win | 1 | 0.5123 | 2.3 | 1.18 | 200 | scan=2.2 drift=+4.5% | 09:15:24 |
| S02_TETSUBAN | 205R | win | 1 | 0.4111 | 2.3 | 0.95 | 200 | scan=- drift=- | 16:59:19 |
| S02_TETSUBAN | 2112R | win | 1 | 0.5174 | 2.6 | 1.35 | 200 | scan=- drift=- | 14:20:25 |

## オッズドリフト統計 (7日)

| bt | n | avg | min | max | down10 | collapse(≤-30%) | any_large(≥10%) |
|---|---|---|---|---|---|---|---|
| win | 15 | -2.5% | -31.7% | +26.1% | 5 | 1 | 8 |

## 校正テーブル合格状況

- total: 27 グループ
- passed: 19
- failed: 8 — `2f|4, 2f|5, 3f|2, 3f|3, 3f|4, 3t|1, 3t|4, 3t|5`
- 主力グループ状態: ✅ (全12グループ合格)

## SRE Golden Signals (24h)

| Signal | Value |
|---|---|
| **Latency** (scan→final avg) | 328.8s |
| **Latency** (scan→final max) | 563.4s |
| **Traffic** (notifications 24h) | 30 |
| **Errors** (send fail rate) | ✅ 0.0% |
| **Saturation** (S00) | 600円 used |

## 信ぴょう性メトリクス（予測精度の証拠）

### bt別: 予測確率 vs 実的中率
| bt | n | 予測avg | 実的中率 | 校正誤差 | 過信度 | Brier |
|---|---|---|---|---|---|---|
| win | 159 | 0.4927 | 0.3585 | +0.1342 | 🟡+27% | 0.2363 |

### 戦略別: 校正精度 + Brier Skill Score
| sid | bt | n | pred | actual | Brier | BSS | ROI |
|---|---|---|---|---|---|---|---|
| S00 | win | 40 | 0.4577 | 0.2000 | 0.2163 | 🔴-0.35 | 0.4 |
| S01_NAKAANA1 | win | 77 | 0.4827 | 0.3247 | 0.2345 | 🔴-0.07 | 0.777 |
| S02_TETSUBAN | win | 42 | 0.5443 | 0.5714 | 0.2585 | 🔴-0.06 | 1.121 |

### 確率デシル別: 校正カーブ
| 確率帯 | n | 予測avg | 実的中率 | gap |
|---|---|---|---|---|
| 0.30-0.50 | 52 | 0.4115 | 0.2885 | 🔴+0.1230 |
| 0.50+ | 103 | 0.5478 | 0.4078 | 🔴+0.1401 |

## Settlement Ratio データ品質

- 学習済み: 4バンド / fallback: 13バンド
| bt | odds帯 | source | n | ratio |
|---|---|---|---|---|
| win | <3.0 | ✅learned | 227 | 0.809 |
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
_auto-generated by claude_snapshot.py at 2026-12-13T15:10:01.336574+09:00_