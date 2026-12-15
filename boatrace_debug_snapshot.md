# ClaudeDebug スナップショット

## 🔴 現状: RED

**生成**: 2026-12-15T23:00:02.024909+09:00

### 次に取るべきアクション
> RED最優先: STRATEGY_CI_FAIL×17 (24h) → ログ/DB確認

### 検出された問題
- 🟡 FINAL_MISSING×147 (24h)
- 🔴 STRATEGY_CI_FAIL×17 (24h)
- 🔴 PSI_DRIFT_DETECTED×13 (24h)
- 🟡 LARGE_ODDS_DRIFT×2 (24h)
- 🔴 alert_manager dispatch 失敗確定 1件（手動確認必要）

---

## 🔧 AI デバッグキュー（このClaudeが対処）

### 🔴 STRATEGY_CI_FAIL  ×40  [2026-12-15T22:20:05]
- key: `STRATEGY_CI_FAIL|`
- **FIX**: grid戦略のOOS CI下限<1.0→論文基準で赤字リスク。strategies.json確認

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-15T21:30:04]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 5 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_SCRAPER_FAILURE_BURST  ×54  [2026-12-15T20:35:05]
- key: `ANOMALY_SCRAPER_FAILURE_BURST|`
- **FIX**: 直近1h でscraper 3-retry 全敗多発。boatrace.jp 側timeout / IP ban / DDoS

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-15T20:30:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 7 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-15T18:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 4 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-15T17:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 8 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-15T17:00:05]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 10 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-15T15:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 9 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-15T15:00:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 12 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🔴 PSI_DRIFT_DETECTED  ×1  [2026-12-15T14:09:08]
- key: `PSI_DRIFT_DETECTED|`
- **FIX**: ml_prob 分布の PSI>0.25→モデル入力の分布シフト。校正テーブル再生成 or モデル再学習を検討

### 🔴 ANOMALY_ML_PROB_SHIFT  ×6  [2026-12-15T14:03:46]
- key: `ANOMALY_ML_PROB_SHIFT|`
- **FIX**: predictions.ml_prob 分布が2σシフト。model drift / CAL_MODE 変更 / 計算バグ

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-15T14:00:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 6 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-15T13:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 11 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_BET_VOLUME_SPIKE  ×9  [2026-12-15T12:17:57]
- key: `ANOMALY_BET_VOLUME_SPIKE|`
- **FIX**: 本日のbet数が2σ急増。filter logic緩み・戦略追加・race_schedule異常

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-15T06:00:08]
- key: `INSUFFICIENT_SAMPLE|S02_TETSUBAN: n=41<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-15T06:00:08]
- key: `INSUFFICIENT_SAMPLE|S01_NAKAANA1: n=78<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### 🟡 ORPHAN_SCAN  ×1  [2026-12-15T06:00:08]
- key: `ORPHAN_SCAN|301 件の scan に final/retreat 追従無し`
- **FIX**: scan 後 final も retreat も無い→当該レースの final 窓が短すぎ/fetch 失敗

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-15T06:00:08]
- key: `INSUFFICIENT_SAMPLE|S00: n=39<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-15T06:00:08]
- key: `CALIBRATION_LIVE|decile 0.30-0.40: n=12 pred=0.3177 actual=0.0833 gap=+0.2344`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-15T06:00:08]
- key: `ROI_STAT|S01_NAKAANA1: n=78 hit%=32.1% hit_CI[Bonf]=[19.2,48.4]% ROI=0.77 ROI_boot95=[0.4`
- **FIX**: 統計サマリ情報。判定ではなく参照用


以下、詳細セクション（通常読み飛ばし可）

## 環境・コード状態
- git_sha: `<error: Command '['git', '-C', '/opt/boa` dirty=True
- config.json md5: `eb532e851a30cd2f7e69bdf0dfca3f2b`
- strategies.json md5: `06b22dd935785e7947bf9c0f170b69a3`
- numpy=2.4.4 lightgbm=4.6.0 scipy=1.17.1
- **calibration_applied**: True ← predictor.py が校正を呼んでるか
- DB: 19.81MB / last modified 2026-12-15T23:00:04.178557+09:00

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
01 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-15 22:55:03,501 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-15 22:55:03,534 [INFO] predictor: Models loaded OK
2026-12-15 22:55:03,537 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-15 22:56:03,456 [INFO] run_cycle: === run_cycle 22:56:03 ===
2026-12-15 22:56:03,456 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-15 22:56:03,456 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-15 22:56:03,490 [INFO] predictor: Models loaded OK
2026-12-15 22:56:03,492 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-15 22:57:03,764 [INFO] run_cycle: === run_cycle 22:57:03 ===
2026-12-15 22:57:03,764 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-15 22:57:03,764 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-15 22:57:03,796 [INFO] predictor: Models loaded OK
2026-12-15 22:57:03,798 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-15 22:58:04,468 [INFO] run_cycle: === run_cycle 22:58:04 ===
2026-12-15 22:58:04,468 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-15 22:58:04,468 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-15 22:58:04,504 [INFO] predictor: Models loaded OK
2026-12-15 22:58:04,506 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-15 22:59:03,109 [INFO] run_cycle: === run_cycle 22:59:03 ===
2026-12-15 22:59:03,109 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-15 22:59:03,109 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-15 22:59:03,142 [INFO] predictor: Models loaded OK
2026-12-15 22:59:03,144 [INFO] run_cycle: run_cycle done: 0 notifications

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
    "c": 47
  },
  {
    "target": "primary",
    "ok": 1,
    "c": 47
  }
]
```

## Phase別通知記録 (24h)
{'final': 14, 'result': 7, 'scan': 26}

## アラート件数 (24h・種類別)
```
  ANOMALY_SCRAPER_FAILURE_BURST: 245
  FINAL_MISSING: 147
  STRATEGY_CI_FAIL: 17
  PSI_DRIFT_DETECTED: 13
  ANOMALY_BET_VOLUME_SPIKE: 3
  ANOMALY_ML_PROB_SHIFT: 3
  LARGE_ODDS_DRIFT: 2
  ANOMALY_BET_VOLUME_DROP: 1
  ANOMALY_SCAN_FINAL_RATIO: 1
```

## 戦略別 ROI (7日)
| sid | n | hits | cost | payout | PL | ROI |
|---|---|---|---|---|---|---|
| S00 | 9 | 3 | 2,700 | 1,590 | -1,110 | 0.589 |
| S01_NAKAANA1 | 18 | 4 | 3,600 | 1,220 | -2,380 | 0.339 |
| S02_TETSUBAN | 8 | 8 | 1,600 | 2,700 | +1,100 | 1.688 |

## 直近アラート (24h・新しい順)
```
[22:58:04] FINAL_MISSING: {"deadline": "2026-12-15T11:09:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121516021109", "sid": "S02_TETSUBAN"}
[22:58:04] FINAL_MISSING: {"deadline": "2026-12-15T15:16:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121512011516", "sid": "S01_NAKAANA1"}
[22:58:04] FINAL_MISSING: {"deadline": "2026-12-15T15:16:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121512011516", "sid": "S00"}
[22:51:03] FINAL_MISSING: {"deadline": "2026-12-15T13:06:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121508071306", "sid": "S00"}
[22:40:05] FINAL_MISSING: {"deadline": "2026-12-15T10:50:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121514061050", "sid": "S01_NAKAANA1"}
[22:40:05] FINAL_MISSING: {"deadline": "2026-12-15T09:53:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121514040953", "sid": "S00"}
[22:36:04] FINAL_MISSING: {"deadline": "2026-12-15T10:42:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121516011042", "sid": "S02_TETSUBAN"}
[22:36:04] FINAL_MISSING: {"deadline": "2026-12-15T17:00:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121515051700", "sid": "S00"}
[22:36:04] FINAL_MISSING: {"deadline": "2026-12-15T13:54:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121506081354", "sid": "S00"}
[22:36:04] FINAL_MISSING: {"deadline": "2026-12-15T14:59:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121503101459", "sid": "S02_TETSUBAN"}
```

## 本日残レース: 0件

## 本日nidレジャー（ID単位完遂突合せ）
- race_schedule: 156件 登録 / 156件 締切済
- 通知発射: scan=22 nid / final=12 nid / result=7 nid
- predictions: 7 / うち結果DB記録済: 7
- ✅ 結果DBあるが通知未発射: 0件 `tools/backfill_result_notifications.py` で救済可
- 🔴 scan後final無しのまま締切: 14件（FINAL_MISSING の温床）

## 直近送信失敗 (24h)
```
```

## 最新 predictions サンプル (計算spot-check用)
| sid | race | bt | combo | p | odds | ev | bet | at |
|---|---|---|---|---|---|---|---|---|
| S01_NAKAANA1 | 155R | win | 1 | 0.4111 | 4.2 | 1.73 | 200 | scan=4.5 drift=-6.7% | 16:59:13 |
| S00 | 153R | win | 1 | 0.4111 | 9.7 | 3.99 | 300 | scan=4.5 drift=+115.6% | 16:06:59 |
| S02_TETSUBAN | 039R | win | 1 | 0.5476 | 2.8 | 1.53 | 200 | scan=- drift=- | 14:29:38 |
| S00 | 033R | win | 1 | 0.0295 | 4.8 | 0.14 | 300 | scan=5.3 drift=-9.4% | 11:51:00 |
| S01_NAKAANA1 | 083R | win | 1 | 0.3177 | 4.1 | 1.30 | 200 | scan=4.2 drift=-2.4% | 11:10:47 |
| S01_NAKAANA1 | 143R | win | 1 | 0.4111 | 3.1 | 1.27 | 200 | scan=- drift=- | 09:26:51 |
| S01_NAKAANA1 | 142R | win | 1 | 0.5334 | 3.4 | 1.81 | 200 | scan=4.6 drift=-26.1% | 09:01:00 |
| S01_NAKAANA1 | 168R | win | 1 | 0.5123 | 3.2 | 1.64 | 200 | scan=- drift=- | 14:08:24 |
| S01_NAKAANA1 | 126R | win | 1 | 0.4111 | 3.8 | 1.56 | 200 | scan=3.7 drift=+2.7% | 17:42:37 |
| S02_TETSUBAN | 204R | win | 1 | 0.5990 | 2.2 | 1.32 | 200 | scan=- drift=- | 16:33:25 |

## オッズドリフト統計 (7日)

| bt | n | avg | min | max | down10 | collapse(≤-30%) | any_large(≥10%) |
|---|---|---|---|---|---|---|---|
| win | 17 | +4.0% | -26.1% | +115.6% | 5 | 0 | 9 |

## 校正テーブル合格状況

- total: 27 グループ
- passed: 19
- failed: 8 — `2f|4, 2f|5, 3f|2, 3f|3, 3f|4, 3t|1, 3t|4, 3t|5`
- 主力グループ状態: ✅ (全12グループ合格)

## SRE Golden Signals (24h)

| Signal | Value |
|---|---|
| **Latency** (scan→final avg) | 364.5s |
| **Latency** (scan→final max) | 602.6s |
| **Traffic** (notifications 24h) | 47 |
| **Errors** (send fail rate) | ✅ 0.0% |
| **Saturation** (S00) | 600円 used |
| **Saturation** (S01_NAKAANA1) | 800円 used |
| **Saturation** (S02_TETSUBAN) | 200円 used |

## 信ぴょう性メトリクス（予測精度の証拠）

### bt別: 予測確率 vs 実的中率
| bt | n | 予測avg | 実的中率 | 校正誤差 | 過信度 | Brier |
|---|---|---|---|---|---|---|
| win | 160 | 0.4879 | 0.3563 | +0.1317 | 🟡+27% | 0.2318 |

### 戦略別: 校正精度 + Brier Skill Score
| sid | bt | n | pred | actual | Brier | BSS | ROI |
|---|---|---|---|---|---|---|---|
| S00 | win | 39 | 0.4465 | 0.2051 | 0.2104 | 🔴-0.29 | 0.41 |
| S01_NAKAANA1 | win | 79 | 0.4769 | 0.3165 | 0.2294 | 🔴-0.06 | 0.757 |
| S02_TETSUBAN | win | 42 | 0.5470 | 0.5714 | 0.2560 | 🔴-0.05 | 1.076 |

### 確率デシル別: 校正カーブ
| 確率帯 | n | 予測avg | 実的中率 | gap |
|---|---|---|---|---|
| 0.30-0.50 | 54 | 0.4082 | 0.2593 | 🔴+0.1490 |
| 0.50+ | 101 | 0.5493 | 0.4257 | 🔴+0.1236 |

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
_auto-generated by claude_snapshot.py at 2026-12-15T23:00:02.024909+09:00_