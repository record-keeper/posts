# ClaudeDebug スナップショット

## 🔴 現状: RED

**生成**: 2026-12-12T08:00:01.714541+09:00

### 次に取るべきアクション
> RED最優先: ⚠️ run_cycle.log が481分前（cron停止疑い・今レース時間帯） → ログ/DB確認

### 検出された問題
- 🔴 ⚠️ run_cycle.log が481分前（cron停止疑い・今レース時間帯）
- 🟡 FINAL_MISSING×104 (24h)
- 🔴 PSI_DRIFT_DETECTED×25 (24h)
- 🔴 STRATEGY_CI_FAIL×17 (24h)
- 🟡 LARGE_ODDS_DRIFT×1 (24h)
- 🔴 alert_manager dispatch 失敗確定 1件（手動確認必要）

---

## 🔧 AI デバッグキュー（このClaudeが対処）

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

### ℹ️ DRIFT_BUCKET  ×1  [2026-12-12T06:00:12]
- key: `DRIFT_BUCKET|drift -10%〜+10%: n=26 hit%=23.1% ROI=0.67 (コスト 5,600/回収 3,760)`
- **FIX**: ドリフト帯別 ROI 分析の情報。対策検討の材料

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-12T06:00:12]
- key: `CALIBRATION_LIVE|bt=win: n=165 pred=0.4915 actual=0.3273 error=+0.1642 (+33%) brier=0.2384 [OVERC`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-12T06:00:12]
- key: `CALIBRATION_LIVE|S00(win): n=42 pred=0.4494 hit=0.1667 cal_err=+0.2828 brier=0.2196 BSS=-0.58 ROI`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-12T06:00:12]
- key: `CALIBRATION_LIVE|S01_NAKAANA1(win): n=80 pred=0.4832 hit=0.3125 cal_err=+0.1707 brier=0.2346 BSS=`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-12T06:00:12]
- key: `CALIBRATION_LIVE|S02_TETSUBAN(win): n=43 pred=0.5478 hit=0.5116 cal_err=+0.0362 brier=0.2637 BSS=`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-12T06:00:12]
- key: `CALIBRATION_LIVE|decile 0.30-0.40: n=14 pred=0.3177 actual=0.1429 gap=+0.1749`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-12T06:00:12]
- key: `CALIBRATION_LIVE|decile 0.50+: n=107 pred=0.5488 actual=0.3738 gap=+0.1750`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### 🟡 PAYOUT_RATIO_WEIRD  ×1  [2026-12-12T06:00:08]
- key: `PAYOUT_RATIO_WEIRD|pid=3482 bet=300 odds=6.3 payout=510 ratio=0.27`
- **FIX**: 同着分割 or 直前オッズ崩落の実現象。CRITICAL ではない、件数のみ監視

### 🟡 PAYOUT_RATIO_WEIRD  ×1  [2026-12-12T06:00:08]
- key: `PAYOUT_RATIO_WEIRD|pid=3495 bet=200 odds=2.0 payout=520 ratio=1.30`
- **FIX**: 同着分割 or 直前オッズ崩落の実現象。CRITICAL ではない、件数のみ監視

### 🟡 PAYOUT_RATIO_WEIRD  ×1  [2026-12-12T06:00:08]
- key: `PAYOUT_RATIO_WEIRD|pid=3502 bet=300 odds=7.0 payout=480 ratio=0.23`
- **FIX**: 同着分割 or 直前オッズ崩落の実現象。CRITICAL ではない、件数のみ監視

### 🟡 PAYOUT_RATIO_WEIRD  ×1  [2026-12-12T06:00:08]
- key: `PAYOUT_RATIO_WEIRD|pid=3503 bet=200 odds=4.4 payout=1060 ratio=1.20`
- **FIX**: 同着分割 or 直前オッズ崩落の実現象。CRITICAL ではない、件数のみ監視

### 🟡 PAYOUT_RATIO_WEIRD  ×1  [2026-12-12T06:00:08]
- key: `PAYOUT_RATIO_WEIRD|pid=3522 bet=200 odds=2.7 payout=1680 ratio=3.11`
- **FIX**: 同着分割 or 直前オッズ崩落の実現象。CRITICAL ではない、件数のみ監視

### 🟡 PAYOUT_RATIO_WEIRD  ×1  [2026-12-12T06:00:08]
- key: `PAYOUT_RATIO_WEIRD|pid=3523 bet=200 odds=4.6 payout=220 ratio=0.24`
- **FIX**: 同着分割 or 直前オッズ崩落の実現象。CRITICAL ではない、件数のみ監視


以下、詳細セクション（通常読み飛ばし可）

## 環境・コード状態
- git_sha: `<error: Command '['git', '-C', '/opt/boa` dirty=True
- config.json md5: `eb532e851a30cd2f7e69bdf0dfca3f2b`
- strategies.json md5: `06b22dd935785e7947bf9c0f170b69a3`
- numpy=2.4.4 lightgbm=4.6.0 scipy=1.17.1
- **calibration_applied**: True ← predictor.py が校正を呼んでるか
- DB: 19.57MB / last modified 2026-12-12T07:30:03.524559+09:00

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
54 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-11 23:55:03,854 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-11 23:55:03,886 [INFO] predictor: Models loaded OK
2026-12-11 23:55:03,888 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-11 23:56:03,135 [INFO] run_cycle: === run_cycle 23:56:03 ===
2026-12-11 23:56:03,135 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-11 23:56:03,135 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-11 23:56:03,167 [INFO] predictor: Models loaded OK
2026-12-11 23:56:03,169 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-11 23:57:03,668 [INFO] run_cycle: === run_cycle 23:57:03 ===
2026-12-11 23:57:03,668 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-11 23:57:03,669 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-11 23:57:03,701 [INFO] predictor: Models loaded OK
2026-12-11 23:57:03,703 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-11 23:58:03,626 [INFO] run_cycle: === run_cycle 23:58:03 ===
2026-12-11 23:58:03,626 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-11 23:58:03,626 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-11 23:58:03,662 [INFO] predictor: Models loaded OK
2026-12-11 23:58:03,664 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-11 23:59:03,179 [INFO] run_cycle: === run_cycle 23:59:03 ===
2026-12-11 23:59:03,179 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-11 23:59:03,179 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-11 23:59:03,209 [INFO] predictor: Models loaded OK
2026-12-11 23:59:03,211 [INFO] run_cycle: run_cycle done: 0 notifications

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
    "c": 34
  },
  {
    "target": "primary",
    "ok": 1,
    "c": 34
  }
]
```

## Phase別通知記録 (24h)
{'final': 11, 'result': 7, 'scan': 16}

## アラート件数 (24h・種類別)
```
  ANOMALY_SCRAPER_FAILURE_BURST: 247
  FINAL_MISSING: 104
  PSI_DRIFT_DETECTED: 25
  STRATEGY_CI_FAIL: 17
  ANOMALY_BET_VOLUME_SPIKE: 5
  ANOMALY_BET_VOLUME_DROP: 3
  ANOMALY_SCAN_FINAL_RATIO: 3
  KS_ODDS_DRIFT: 3
  ANOMALY_ML_PROB_SHIFT: 2
  LARGE_ODDS_DRIFT: 1
```

## 戦略別 ROI (7日)
| sid | n | hits | cost | payout | PL | ROI |
|---|---|---|---|---|---|---|
| S00 | 7 | 2 | 2,100 | 1,080 | -1,020 | 0.514 |
| S01_NAKAANA1 | 17 | 4 | 3,400 | 1,300 | -2,100 | 0.382 |
| S02_TETSUBAN | 13 | 10 | 2,600 | 2,900 | +300 | 1.115 |

## 直近アラート (24h・新しい順)
```
[06:00:05] STRATEGY_CI_FAIL: {"ci_lo": null, "kind": "STRATEGY_CI_FAIL", "sid": "S02_TETSUBAN"}
[06:00:05] PSI_DRIFT_DETECTED: {"bt": "win", "kind": "PSI_DRIFT_DETECTED", "n_baseline": 128, "n_recent": 37, "psi": 0.503}
[23:54:03] FINAL_MISSING: {"deadline": "2026-12-11T15:17:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121120011517", "sid": "S01_NAKAANA1"}
[23:49:04] FINAL_MISSING: {"deadline": "2026-12-11T12:04:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121109041204", "sid": "S00"}
[23:46:04] FINAL_MISSING: {"deadline": "2026-12-11T14:03:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121117091403", "sid": "S01_NAKAANA1"}
[23:46:04] FINAL_MISSING: {"deadline": "2026-12-11T15:06:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121113101506", "sid": "S02_TETSUBAN"}
[23:37:03] FINAL_MISSING: {"deadline": "2026-12-11T13:55:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121102081355", "sid": "S01_NAKAANA1"}
[23:37:03] FINAL_MISSING: {"deadline": "2026-12-11T13:55:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121102081355", "sid": "S00"}
[23:33:03] PSI_DRIFT_DETECTED: {"bt": "win", "kind": "PSI_DRIFT_DETECTED", "n_baseline": 128, "n_recent": 37, "psi": 0.503}
[23:30:08] STRATEGY_CI_FAIL: {"ci_lo": null, "kind": "STRATEGY_CI_FAIL", "sid": "S02_TETSUBAN"}
```

## 本日残レース: 0件

## 本日nidレジャー（ID単位完遂突合せ）
- race_schedule: 0件 登録 / 0件 締切済
- 通知発射: scan=0 nid / final=0 nid / result=0 nid
- predictions: 0 / うち結果DB記録済: 0
- ✅ 結果DBあるが通知未発射: 0件 `tools/backfill_result_notifications.py` で救済可
- ✅ scan後final無しのまま締切: 0件（FINAL_MISSING の温床）

## 直近送信失敗 (24h)
```
```

## 最新 predictions サンプル (計算spot-check用)
| sid | race | bt | combo | p | odds | ev | bet | at |
|---|---|---|---|---|---|---|---|---|
| S02_TETSUBAN | 205R | win | 1 | 0.4111 | 2.3 | 0.95 | 200 | scan=- drift=- | 16:59:19 |
| S02_TETSUBAN | 2112R | win | 1 | 0.5174 | 2.6 | 1.35 | 200 | scan=- drift=- | 14:20:25 |
| S01_NAKAANA1 | 098R | win | 1 | 0.5735 | 3.4 | 1.95 | 200 | scan=- drift=- | 13:47:49 |
| S01_NAKAANA1 | 097R | win | 1 | 0.4989 | 4.2 | 2.10 | 200 | scan=- drift=- | 13:21:43 |
| S00 | 097R | win | 1 | 0.4989 | 4.2 | 2.10 | 300 | scan=5.6 drift=-25.0% | 13:21:40 |
| S01_NAKAANA1 | 177R | win | 1 | 0.3177 | 4.5 | 1.43 | 200 | scan=- drift=- | 13:09:26 |
| S00 | 219R | win | 1 | 0.1760 | 5.8 | 1.02 | 300 | scan=5.8 drift=+0.0% | 12:35:13 |
| S02_TETSUBAN | 2012R | win | 1 | 0.5476 | 2.9 | 1.59 | 200 | scan=2.3 drift=+26.1% | 20:30:01 |
| S01_NAKAANA1 | 1710R | win | 1 | 0.5476 | 3.5 | 1.92 | 200 | scan=3.0 drift=+16.7% | 14:30:25 |
| S01_NAKAANA1 | 173R | win | 1 | 0.5476 | 3.0 | 1.64 | 200 | scan=- drift=- | 11:21:26 |

## オッズドリフト統計 (7日)

| bt | n | avg | min | max | down10 | collapse(≤-30%) | any_large(≥10%) |
|---|---|---|---|---|---|---|---|
| win | 13 | -2.8% | -31.7% | +26.1% | 3 | 1 | 5 |

## 校正テーブル合格状況

- total: 27 グループ
- passed: 19
- failed: 8 — `2f|4, 2f|5, 3f|2, 3f|3, 3f|4, 3t|1, 3t|4, 3t|5`
- 主力グループ状態: ✅ (全12グループ合格)

## SRE Golden Signals (24h)

| Signal | Value |
|---|---|
| **Latency** (scan→final avg) | 330.2s |
| **Latency** (scan→final max) | 395.6s |
| **Traffic** (notifications 24h) | 34 |
| **Errors** (send fail rate) | ✅ 0.0% |

## 信ぴょう性メトリクス（予測精度の証拠）

### bt別: 予測確率 vs 実的中率
| bt | n | 予測avg | 実的中率 | 校正誤差 | 過信度 | Brier |
|---|---|---|---|---|---|---|
| win | 165 | 0.4915 | 0.3273 | +0.1642 | 🟡+33% | 0.2384 |

### 戦略別: 校正精度 + Brier Skill Score
| sid | bt | n | pred | actual | Brier | BSS | ROI |
|---|---|---|---|---|---|---|---|
| S00 | win | 42 | 0.4494 | 0.1667 | 0.2196 | 🔴-0.58 | 0.338 |
| S01_NAKAANA1 | win | 80 | 0.4832 | 0.3125 | 0.2346 | 🔴-0.09 | 0.756 |
| S02_TETSUBAN | win | 43 | 0.5478 | 0.5116 | 0.2637 | 🔴-0.06 | 1.028 |

### 確率デシル別: 校正カーブ
| 確率帯 | n | 予測avg | 実的中率 | gap |
|---|---|---|---|---|
| 0.30-0.50 | 54 | 0.4048 | 0.2593 | 🔴+0.1455 |
| 0.50+ | 107 | 0.5488 | 0.3738 | 🔴+0.1750 |

## Settlement Ratio データ品質

- 学習済み: 4バンド / fallback: 13バンド
| bt | odds帯 | source | n | ratio |
|---|---|---|---|---|
| win | <3.0 | ✅learned | 225 | 0.81 |
| win | <5.0 | ✅learned | 399 | 0.734 |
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
_auto-generated by claude_snapshot.py at 2026-12-12T08:00:01.714541+09:00_