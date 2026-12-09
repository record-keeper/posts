# ClaudeDebug スナップショット

## 🔴 現状: RED

**生成**: 2026-12-09T23:50:01.983291+09:00

### 次に取るべきアクション
> RED最優先: PSI_DRIFT_DETECTED×24 (24h) → ログ/DB確認

### 検出された問題
- 🟡 FINAL_MISSING×60 (24h)
- 🔴 PSI_DRIFT_DETECTED×24 (24h)
- 🔴 STRATEGY_CI_FAIL×17 (24h)
- 🟡 LARGE_ODDS_DRIFT×1 (24h)
- 🔴 alert_manager dispatch 失敗確定 1件（手動確認必要）

---

## 🔧 AI デバッグキュー（このClaudeが対処）

### 🔴 PSI_DRIFT_DETECTED  ×19  [2026-12-09T23:31:03]
- key: `PSI_DRIFT_DETECTED|`
- **FIX**: ml_prob 分布の PSI>0.25→モデル入力の分布シフト。校正テーブル再生成 or モデル再学習を検討

### 🔴 STRATEGY_CI_FAIL  ×19  [2026-12-09T23:31:03]
- key: `STRATEGY_CI_FAIL|`
- **FIX**: grid戦略のOOS CI下限<1.0→論文基準で赤字リスク。strategies.json確認

### 🟡 ANOMALY_SCRAPER_FAILURE_BURST  ×19  [2026-12-09T20:34:29]
- key: `ANOMALY_SCRAPER_FAILURE_BURST|`
- **FIX**: 直近1h でscraper 3-retry 全敗多発。boatrace.jp 側timeout / IP ban / DDoS

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-09T20:30:04]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 4 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-09T20:00:04]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 7 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-09T19:30:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 5 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-09T16:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 6 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-09T14:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 9 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-09T14:00:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 11 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_SCAN_FINAL_RATIO  ×20  [2026-12-09T12:45:31]
- key: `ANOMALY_SCAN_FINAL_RATIO|`
- **FIX**: scan→final成立率が7日baselineから2σ逸脱。scan/final window設定・odds取得タイミング

### 🟡 ANOMALY_BET_VOLUME_DROP  ×4  [2026-12-09T12:06:10]
- key: `ANOMALY_BET_VOLUME_DROP|`
- **FIX**: 本日のbet数が7日baselineから2σ低下。戦略filter/ scan fix/run_cycle停止を疑え

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-09T06:00:14]
- key: `INSUFFICIENT_SAMPLE|S01_NAKAANA1: n=77<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-09T06:00:14]
- key: `CALIBRATION_LIVE|decile 0.40-0.50: n=39 pred=0.4359 actual=0.3077 gap=+0.1282`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-09T06:00:14]
- key: `ROI_STAT|S01_NAKAANA1: n=77 hit%=29.9% hit_CI[Bonf]=[17.4,46.3]% ROI=0.74 ROI_boot95=[0.4`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-09T06:00:14]
- key: `INSUFFICIENT_SAMPLE|S02_TETSUBAN: n=43<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### 🟡 ORPHAN_SCAN  ×1  [2026-12-09T06:00:14]
- key: `ORPHAN_SCAN|297 件の scan に final/retreat 追従無し`
- **FIX**: scan 後 final も retreat も無い→当該レースの final 窓が短すぎ/fetch 失敗

### ℹ️ ROI_STAT  ×1  [2026-12-09T06:00:14]
- key: `ROI_STAT|S00: n=42 hit%=16.7% hit_CI[Bonf]=[6.0,38.3]% ROI=0.43 ROI_boot95=[0.13,0.80]`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-09T06:00:14]
- key: `ROI_STAT|S02_TETSUBAN: n=43 hit%=48.8% hit_CI[Bonf]=[28.9,69.2]% ROI=0.99 ROI_boot95=[0.5`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ DRIFT_BUCKET  ×1  [2026-12-09T06:00:14]
- key: `DRIFT_BUCKET|drift -10%〜+10%: n=29 hit%=34.5% ROI=1.04 (コスト 6,300/回収 6,550)`
- **FIX**: ドリフト帯別 ROI 分析の情報。対策検討の材料

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-09T06:00:14]
- key: `CALIBRATION_LIVE|bt=win: n=162 pred=0.4903 actual=0.3148 error=+0.1755 (+36%) brier=0.2383 [OVERC`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用


以下、詳細セクション（通常読み飛ばし可）

## 環境・コード状態
- git_sha: `<error: Command '['git', '-C', '/opt/boa` dirty=True
- config.json md5: `eb532e851a30cd2f7e69bdf0dfca3f2b`
- strategies.json md5: `06b22dd935785e7947bf9c0f170b69a3`
- numpy=2.4.4 lightgbm=4.6.0 scipy=1.17.1
- **calibration_applied**: True ← predictor.py が校正を呼んでるか
- DB: 19.42MB / last modified 2026-12-09T23:49:03.345009+09:00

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
86 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-09 23:45:03,686 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-09 23:45:03,717 [INFO] predictor: Models loaded OK
2026-12-09 23:45:03,719 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-09 23:46:04,078 [INFO] run_cycle: === run_cycle 23:46:04 ===
2026-12-09 23:46:04,078 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-09 23:46:04,078 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-09 23:46:04,109 [INFO] predictor: Models loaded OK
2026-12-09 23:46:04,111 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-09 23:47:04,162 [INFO] run_cycle: === run_cycle 23:47:04 ===
2026-12-09 23:47:04,162 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-09 23:47:04,162 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-09 23:47:04,212 [INFO] predictor: Models loaded OK
2026-12-09 23:47:04,216 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-09 23:48:03,718 [INFO] run_cycle: === run_cycle 23:48:03 ===
2026-12-09 23:48:03,718 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-09 23:48:03,719 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-09 23:48:03,748 [INFO] predictor: Models loaded OK
2026-12-09 23:48:03,750 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-09 23:49:03,211 [INFO] run_cycle: === run_cycle 23:49:03 ===
2026-12-09 23:49:03,211 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-09 23:49:03,211 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-09 23:49:03,245 [INFO] predictor: Models loaded OK
2026-12-09 23:49:03,246 [INFO] run_cycle: run_cycle done: 0 notifications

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
{'final': 12, 'result': 6, 'scan': 14}

## アラート件数 (24h・種類別)
```
  ANOMALY_SCRAPER_FAILURE_BURST: 254
  FINAL_MISSING: 60
  PSI_DRIFT_DETECTED: 24
  STRATEGY_CI_FAIL: 17
  ANOMALY_BET_VOLUME_DROP: 3
  ANOMALY_SCAN_FINAL_RATIO: 2
  LARGE_ODDS_DRIFT: 1
```

## 戦略別 ROI (7日)
| sid | n | hits | cost | payout | PL | ROI |
|---|---|---|---|---|---|---|
| S00 | 8 | 2 | 2,400 | 1,080 | -1,320 | 0.45 |
| S01_NAKAANA1 | 13 | 2 | 2,600 | 740 | -1,860 | 0.285 |
| S02_TETSUBAN | 13 | 8 | 2,600 | 2,080 | -520 | 0.8 |

## 直近アラート (24h・新しい順)
```
[23:41:03] FINAL_MISSING: {"deadline": "2026-12-09T16:05:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120919031605", "sid": "S01_NAKAANA1"}
[23:36:03] FINAL_MISSING: {"deadline": "2026-12-09T15:58:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120922111558", "sid": "S00"}
[23:25:04] STRATEGY_CI_FAIL: {"ci_lo": null, "kind": "STRATEGY_CI_FAIL", "sid": "S02_TETSUBAN"}
[23:25:04] PSI_DRIFT_DETECTED: {"bt": "win", "kind": "PSI_DRIFT_DETECTED", "n_baseline": 130, "n_recent": 34, "psi": 0.856}
[23:25:04] FINAL_MISSING: {"deadline": "2026-12-09T13:48:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120910111348", "sid": "S01_NAKAANA1"}
[23:25:04] FINAL_MISSING: {"deadline": "2026-12-09T10:45:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120902011045", "sid": "S00"}
[23:06:04] FINAL_MISSING: {"deadline": "2026-12-09T15:29:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120922101529", "sid": "S00"}
[22:52:04] FINAL_MISSING: {"deadline": "2026-12-09T11:12:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120902021112", "sid": "S00"}
[22:40:04] FINAL_MISSING: {"deadline": "2026-12-09T16:05:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120919031605", "sid": "S01_NAKAANA1"}
[22:36:03] FINAL_MISSING: {"deadline": "2026-12-09T15:58:00+09:00", "kind": "FINAL_MISSING", "nid": "2026120922111558", "sid": "S00"}
```

## 本日残レース: 0件

## 本日nidレジャー（ID単位完遂突合せ）
- race_schedule: 120件 登録 / 120件 締切済
- 通知発射: scan=14 nid / final=12 nid / result=6 nid
- predictions: 6 / うち結果DB記録済: 6
- ✅ 結果DBあるが通知未発射: 0件 `tools/backfill_result_notifications.py` で救済可
- 🔴 scan後final無しのまま締切: 6件（FINAL_MISSING の温床）

## 直近送信失敗 (24h)
```
```

## 最新 predictions サンプル (計算spot-check用)
| sid | race | bt | combo | p | odds | ev | bet | at |
|---|---|---|---|---|---|---|---|---|
| S01_NAKAANA1 | 197R | win | 1 | 0.5123 | 3.4 | 1.74 | 200 | scan=3.4 drift=+0.0% | 17:53:11 |
| S01_NAKAANA1 | 196R | win | 1 | 0.5334 | 3.0 | 1.60 | 200 | scan=- drift=- | 17:26:12 |
| S01_NAKAANA1 | 192R | win | 1 | 0.4111 | 4.1 | 1.69 | 200 | scan=- drift=- | 15:39:25 |
| S00 | 0810R | win | 1 | 0.5891 | 4.6 | 2.71 | 300 | scan=- drift=- | 14:35:48 |
| S02_TETSUBAN | 057R | win | 1 | 0.5174 | 2.1 | 1.09 | 200 | scan=2.6 drift=-19.2% | 13:16:25 |
| S01_NAKAANA1 | 055R | win | 1 | 0.5123 | 3.3 | 1.69 | 200 | scan=- drift=- | 12:18:12 |
| S02_TETSUBAN | 078R | win | 1 | 0.5093 | 2.0 | 1.02 | 200 | scan=2.0 drift=+0.0% | 18:41:00 |
| S01_NAKAANA1 | 191R | win | 1 | 0.5891 | 4.8 | 2.83 | 200 | scan=4.8 drift=+0.0% | 15:16:15 |
| S00 | 191R | win | 1 | 0.5891 | 4.8 | 2.83 | 300 | scan=4.8 drift=+0.0% | 15:16:13 |
| S02_TETSUBAN | 059R | win | 1 | 0.6037 | 2.1 | 1.27 | 200 | scan=- drift=- | 14:14:12 |

## オッズドリフト統計 (7日)

| bt | n | avg | min | max | down10 | collapse(≤-30%) | any_large(≥10%) |
|---|---|---|---|---|---|---|---|
| win | 11 | -4.4% | -31.7% | +21.4% | 3 | 1 | 4 |

## 校正テーブル合格状況

- total: 27 グループ
- passed: 19
- failed: 8 — `2f|4, 2f|5, 3f|2, 3f|3, 3f|4, 3t|1, 3t|4, 3t|5`
- 主力グループ状態: ✅ (全12グループ合格)

## SRE Golden Signals (24h)

| Signal | Value |
|---|---|
| **Latency** (scan→final avg) | 289.7s |
| **Latency** (scan→final max) | 489.5s |
| **Traffic** (notifications 24h) | 32 |
| **Errors** (send fail rate) | ✅ 0.0% |
| **Saturation** (S00) | 300円 used |
| **Saturation** (S01_NAKAANA1) | 800円 used |
| **Saturation** (S02_TETSUBAN) | 200円 used |

## 信ぴょう性メトリクス（予測精度の証拠）

### bt別: 予測確率 vs 実的中率
| bt | n | 予測avg | 実的中率 | 校正誤差 | 過信度 | Brier |
|---|---|---|---|---|---|---|
| win | 164 | 0.4900 | 0.3110 | +0.1790 | 🟡+36% | 0.2380 |

### 戦略別: 校正精度 + Brier Skill Score
| sid | bt | n | pred | actual | Brier | BSS | ROI |
|---|---|---|---|---|---|---|---|
| S00 | win | 42 | 0.4531 | 0.1905 | 0.2211 | 🔴-0.43 | 0.474 |
| S01_NAKAANA1 | win | 80 | 0.4768 | 0.2875 | 0.2330 | 🔴-0.14 | 0.713 |
| S02_TETSUBAN | win | 42 | 0.5520 | 0.4762 | 0.2643 | 🔴-0.06 | 0.945 |

### 確率デシル別: 校正カーブ
| 確率帯 | n | 予測avg | 実的中率 | gap |
|---|---|---|---|---|
| 0.30-0.50 | 56 | 0.4017 | 0.2500 | 🔴+0.1517 |
| 0.50+ | 105 | 0.5479 | 0.3524 | 🔴+0.1955 |

## Settlement Ratio データ品質

- 学習済み: 4バンド / fallback: 13バンド
| bt | odds帯 | source | n | ratio |
|---|---|---|---|---|
| win | <3.0 | ✅learned | 222 | 0.811 |
| win | <5.0 | ✅learned | 396 | 0.735 |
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
_auto-generated by claude_snapshot.py at 2026-12-09T23:50:01.983291+09:00_