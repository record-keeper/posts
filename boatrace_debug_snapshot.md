# ClaudeDebug スナップショット

## 🔴 現状: RED

**生成**: 2026-12-08T23:00:02.087020+09:00

### 次に取るべきアクション
> RED最優先: CRITICAL_ODDS_COLLAPSE×1 (24h) → ログ/DB確認

### 検出された問題
- 🟡 FINAL_MISSING×88 (24h)
- 🔴 PSI_DRIFT_DETECTED×28 (24h)
- 🔴 STRATEGY_CI_FAIL×17 (24h)
- 🔴 CALIBRATION_DRIFT×12 (24h)
- 🔴 CRITICAL_ODDS_COLLAPSE×1 (24h)
- 🔴 alert_manager dispatch 失敗確定 1件（手動確認必要）

---

## 🔧 AI デバッグキュー（このClaudeが対処）

### 🔴 PSI_DRIFT_DETECTED  ×44  [2026-12-08T22:17:09]
- key: `PSI_DRIFT_DETECTED|`
- **FIX**: ml_prob 分布の PSI>0.25→モデル入力の分布シフト。校正テーブル再生成 or モデル再学習を検討

### 🔴 STRATEGY_CI_FAIL  ×44  [2026-12-08T22:17:09]
- key: `STRATEGY_CI_FAIL|`
- **FIX**: grid戦略のOOS CI下限<1.0→論文基準で赤字リスク。strategies.json確認

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-08T21:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 4 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_SCRAPER_FAILURE_BURST  ×28  [2026-12-08T20:37:04]
- key: `ANOMALY_SCRAPER_FAILURE_BURST|`
- **FIX**: 直近1h でscraper 3-retry 全敗多発。boatrace.jp 側timeout / IP ban / DDoS

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-08T20:30:04]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 5 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-08T18:00:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 6 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-08T17:30:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 7 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-08T17:00:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 8 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-08T16:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 9 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🔴 CALIBRATION_DRIFT  ×10  [2026-12-08T14:32:36]
- key: `CALIBRATION_DRIFT|`
- **FIX**: 予測確率が実的中率から50%以上乖離→isotonic_calibration.json 再生成 or モデル再学習が必要。EV計算が膨張中

### 🟡 ANOMALY_BET_VOLUME_DROP  ×22  [2026-12-08T10:00:32]
- key: `ANOMALY_BET_VOLUME_DROP|`
- **FIX**: 本日のbet数が7日baselineから2σ低下。戦略filter/ scan fix/run_cycle停止を疑え

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-08T06:00:29]
- key: `CALIBRATION_LIVE|decile 0.30-0.40: n=18 pred=0.3177 actual=0.1111 gap=+0.2066`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-08T06:00:29]
- key: `INSUFFICIENT_SAMPLE|S00: n=43<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-08T06:00:29]
- key: `CALIBRATION_LIVE|decile 0.40-0.50: n=39 pred=0.4359 actual=0.3077 gap=+0.1282`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-08T06:00:29]
- key: `ROI_STAT|S00: n=43 hit%=14.0% hit_CI[Bonf]=[4.7,34.9]% ROI=0.38 ROI_boot95=[0.10,0.74]`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-08T06:00:29]
- key: `ROI_STAT|S01_NAKAANA1: n=76 hit%=28.9% hit_CI[Bonf]=[16.6,45.4]% ROI=0.73 ROI_boot95=[0.4`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-08T06:00:29]
- key: `INSUFFICIENT_SAMPLE|S01_NAKAANA1: n=76<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ ROI_STAT  ×1  [2026-12-08T06:00:29]
- key: `ROI_STAT|S02_TETSUBAN: n=43 hit%=46.5% hit_CI[Bonf]=[27.0,67.2]% ROI=0.97 ROI_boot95=[0.5`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-08T06:00:29]
- key: `INSUFFICIENT_SAMPLE|S02_TETSUBAN: n=43<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### 🟡 ORPHAN_SCAN  ×1  [2026-12-08T06:00:29]
- key: `ORPHAN_SCAN|297 件の scan に final/retreat 追従無し`
- **FIX**: scan 後 final も retreat も無い→当該レースの final 窓が短すぎ/fetch 失敗


以下、詳細セクション（通常読み飛ばし可）

## 環境・コード状態
- git_sha: `<error: Command '['git', '-C', '/opt/boa` dirty=True
- config.json md5: `eb532e851a30cd2f7e69bdf0dfca3f2b`
- strategies.json md5: `06b22dd935785e7947bf9c0f170b69a3`
- numpy=2.4.4 lightgbm=4.6.0 scipy=1.17.1
- **calibration_applied**: True ← predictor.py が校正を呼んでるか
- DB: 19.36MB / last modified 2026-12-08T23:00:04.617435+09:00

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
52 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-08 22:55:03,952 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-08 22:55:04,002 [INFO] predictor: Models loaded OK
2026-12-08 22:55:04,004 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-08 22:56:03,961 [INFO] run_cycle: === run_cycle 22:56:03 ===
2026-12-08 22:56:03,961 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-08 22:56:03,961 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-08 22:56:04,004 [INFO] predictor: Models loaded OK
2026-12-08 22:56:04,006 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-08 22:57:05,315 [INFO] run_cycle: === run_cycle 22:57:05 ===
2026-12-08 22:57:05,316 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-08 22:57:05,316 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-08 22:57:05,398 [INFO] predictor: Models loaded OK
2026-12-08 22:57:05,404 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-08 22:58:04,290 [INFO] run_cycle: === run_cycle 22:58:04 ===
2026-12-08 22:58:04,291 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-08 22:58:04,291 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-08 22:58:04,321 [INFO] predictor: Models loaded OK
2026-12-08 22:58:04,323 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-08 22:59:04,116 [INFO] run_cycle: === run_cycle 22:59:04 ===
2026-12-08 22:59:04,116 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-08 22:59:04,116 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-08 22:59:04,150 [INFO] predictor: Models loaded OK
2026-12-08 22:59:04,152 [INFO] run_cycle: run_cycle done: 0 notifications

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
    "c": 43
  },
  {
    "target": "primary",
    "ok": 1,
    "c": 43
  }
]
```

## Phase別通知記録 (24h)
{'final': 15, 'result': 6, 'scan': 22}

## アラート件数 (24h・種類別)
```
  ANOMALY_SCRAPER_FAILURE_BURST: 208
  FINAL_MISSING: 88
  PSI_DRIFT_DETECTED: 28
  STRATEGY_CI_FAIL: 17
  CALIBRATION_DRIFT: 12
  ANOMALY_BET_VOLUME_DROP: 1
  CRITICAL_ODDS_COLLAPSE: 1
```

## 戦略別 ROI (7日)
| sid | n | hits | cost | payout | PL | ROI |
|---|---|---|---|---|---|---|
| S00 | 7 | 1 | 2,100 | 540 | -1,560 | 0.257 |
| S01_NAKAANA1 | 10 | 2 | 2,000 | 740 | -1,260 | 0.37 |
| S02_TETSUBAN | 13 | 7 | 2,600 | 1,820 | -780 | 0.7 |

## 直近アラート (24h・新しい順)
```
[22:56:04] FINAL_MISSING: {"deadline": "2026-12-08T11:04:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120810061104", "sid": "S00"}
[22:46:04] FINAL_MISSING: {"deadline": "2026-12-08T16:09:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120815031609", "sid": "S00"}
[22:46:04] FINAL_MISSING: {"deadline": "2026-12-08T11:02:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120813021102", "sid": "S00"}
[22:33:03] FINAL_MISSING: {"deadline": "2026-12-08T13:56:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120813081356", "sid": "S01_NAKAANA1"}
[22:33:03] FINAL_MISSING: {"deadline": "2026-12-08T13:56:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120813081356", "sid": "S00"}
[22:17:04] FINAL_MISSING: {"deadline": "2026-12-08T16:43:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120815041643", "sid": "S00"}
[22:16:03] STRATEGY_CI_FAIL: {"ci_lo": null, "kind": "STRATEGY_CI_FAIL", "sid": "S02_TETSUBAN"}
[22:16:03] FINAL_MISSING: {"deadline": "2026-12-08T12:38:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120810091238", "sid": "S00"}
[22:10:06] FINAL_MISSING: {"deadline": "2026-12-08T17:37:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120815061737", "sid": "S00"}
[22:07:04] FINAL_MISSING: {"deadline": "2026-12-08T11:25:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120803021125", "sid": "S00"}
```

## 本日残レース: 0件

## 本日nidレジャー（ID単位完遂突合せ）
- race_schedule: 132件 登録 / 132件 締切済
- 通知発射: scan=17 nid / final=13 nid / result=5 nid
- predictions: 6 / うち結果DB記録済: 6
- ✅ 結果DBあるが通知未発射: 0件 `tools/backfill_result_notifications.py` で救済可
- 🔴 scan後final無しのまま締切: 9件（FINAL_MISSING の温床）

## 直近送信失敗 (24h)
```
```

## 最新 predictions サンプル (計算spot-check用)
| sid | race | bt | combo | p | odds | ev | bet | at |
|---|---|---|---|---|---|---|---|---|
| S02_TETSUBAN | 078R | win | 1 | 0.5093 | 2.0 | 1.02 | 200 | scan=2.0 drift=+0.0% | 18:41:00 |
| S01_NAKAANA1 | 191R | win | 1 | 0.5891 | 4.8 | 2.83 | 200 | scan=4.8 drift=+0.0% | 15:16:15 |
| S00 | 191R | win | 1 | 0.5891 | 4.8 | 2.83 | 300 | scan=4.8 drift=+0.0% | 15:16:13 |
| S02_TETSUBAN | 059R | win | 1 | 0.6037 | 2.1 | 1.27 | 200 | scan=- drift=- | 14:14:12 |
| S00 | 147R | win | 1 | 0.5891 | 4.1 | 2.42 | 300 | scan=6.0 drift=-31.7% | 11:20:10 |
| S01_NAKAANA1 | 052R | win | 1 | 0.5563 | 3.1 | 1.72 | 200 | scan=- drift=- | 10:56:50 |
| S00 | 156R | win | 1 | 0.5334 | 4.8 | 2.56 | 300 | scan=- drift=- | 17:26:34 |
| S02_TETSUBAN | 118R | win | 1 | 0.5990 | 2.6 | 1.56 | 200 | scan=- drift=- | 13:53:13 |
| S01_NAKAANA1 | 227R | win | 1 | 0.5334 | 3.8 | 2.03 | 200 | scan=- drift=- | 13:42:24 |
| S02_TETSUBAN | 037R | win | 1 | 0.5891 | 2.0 | 1.18 | 200 | scan=- drift=- | 13:34:36 |

## オッズドリフト統計 (7日)

| bt | n | avg | min | max | down10 | collapse(≤-30%) | any_large(≥10%) |
|---|---|---|---|---|---|---|---|
| win | 10 | -1.4% | -31.7% | +21.4% | 2 | 1 | 4 |

## 校正テーブル合格状況

- total: 27 グループ
- passed: 19
- failed: 8 — `2f|4, 2f|5, 3f|2, 3f|3, 3f|4, 3t|1, 3t|4, 3t|5`
- 主力グループ状態: ✅ (全12グループ合格)

## SRE Golden Signals (24h)

| Signal | Value |
|---|---|
| **Latency** (scan→final avg) | 363.2s |
| **Latency** (scan→final max) | 728.9s |
| **Traffic** (notifications 24h) | 43 |
| **Errors** (send fail rate) | ✅ 0.0% |
| **Saturation** (S00) | 600円 used |
| **Saturation** (S01_NAKAANA1) | 400円 used |
| **Saturation** (S02_TETSUBAN) | 400円 used |

## 信ぴょう性メトリクス（予測精度の証拠）

### bt別: 予測確率 vs 実的中率
| bt | n | 予測avg | 実的中率 | 校正誤差 | 過信度 | Brier |
|---|---|---|---|---|---|---|
| win | 162 | 0.4903 | 0.3148 | +0.1755 | 🟡+36% | 0.2383 |

### 戦略別: 校正精度 + Brier Skill Score
| sid | bt | n | pred | actual | Brier | BSS | ROI |
|---|---|---|---|---|---|---|---|
| S00 | win | 42 | 0.4513 | 0.1667 | 0.2233 | 🔴-0.61 | 0.431 |
| S01_NAKAANA1 | win | 77 | 0.4767 | 0.2987 | 0.2331 | 🔴-0.11 | 0.74 |
| S02_TETSUBAN | win | 43 | 0.5529 | 0.4884 | 0.2621 | 🔴-0.05 | 0.991 |

### 確率デシル別: 校正カーブ
| 確率帯 | n | 予測avg | 実的中率 | gap |
|---|---|---|---|---|
| 0.30-0.50 | 55 | 0.4015 | 0.2545 | 🔴+0.1470 |
| 0.50+ | 104 | 0.5483 | 0.3558 | 🔴+0.1925 |

## Settlement Ratio データ品質

- 学習済み: 4バンド / fallback: 13バンド
| bt | odds帯 | source | n | ratio |
|---|---|---|---|---|
| win | <3.0 | ✅learned | 221 | 0.812 |
| win | <5.0 | ✅learned | 395 | 0.736 |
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
_auto-generated by claude_snapshot.py at 2026-12-08T23:00:02.087020+09:00_