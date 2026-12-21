# ClaudeDebug スナップショット

## 🔴 現状: RED

**生成**: 2026-12-22T08:00:01.795235+09:00

### 次に取るべきアクション
> RED最優先: ⚠️ run_cycle.log が481分前（cron停止疑い・今レース時間帯） → ログ/DB確認

### 検出された問題
- 🔴 ⚠️ run_cycle.log が481分前（cron停止疑い・今レース時間帯）
- 🟡 FINAL_MISSING×96 (24h)
- 🔴 PSI_DRIFT_DETECTED×27 (24h)
- 🔴 STRATEGY_CI_FAIL×17 (24h)
- 🟡 LARGE_ODDS_DRIFT×2 (24h)
- 🔴 alert_manager dispatch 失敗確定 1件（手動確認必要）

---

## 🔧 AI デバッグキュー（このClaudeが対処）

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-22T06:00:09]
- key: `INSUFFICIENT_SAMPLE|S02_TETSUBAN: n=44<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-22T06:00:09]
- key: `INSUFFICIENT_SAMPLE|S01_NAKAANA1: n=76<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ ROI_STAT  ×1  [2026-12-22T06:00:09]
- key: `ROI_STAT|S00: n=42 hit%=19.0% hit_CI[Bonf]=[7.4,41.0]% ROI=0.52 ROI_boot95=[0.21,0.91]`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-22T06:00:09]
- key: `ROI_STAT|S01_NAKAANA1: n=76 hit%=26.3% hit_CI[Bonf]=[14.6,42.7]% ROI=0.62 ROI_boot95=[0.3`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-22T06:00:09]
- key: `ROI_STAT|S02_TETSUBAN: n=44 hit%=59.1% hit_CI[Bonf]=[38.0,77.3]% ROI=0.93 ROI_boot95=[0.6`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### 🟡 ORPHAN_SCAN  ×1  [2026-12-22T06:00:09]
- key: `ORPHAN_SCAN|315 件の scan に final/retreat 追従無し`
- **FIX**: scan 後 final も retreat も無い→当該レースの final 窓が短すぎ/fetch 失敗

### ℹ️ DRIFT_BUCKET  ×1  [2026-12-22T06:00:09]
- key: `DRIFT_BUCKET|drift -10%〜+10%: n=28 hit%=21.4% ROI=0.38 (コスト 6,100/回収 2,320)`
- **FIX**: ドリフト帯別 ROI 分析の情報。対策検討の材料

### ℹ️ DRIFT_BUCKET  ×1  [2026-12-22T06:00:09]
- key: `DRIFT_BUCKET|drift +10%〜+30%: n=20 hit%=30.0% ROI=0.43 (コスト 4,100/回収 1,760)`
- **FIX**: ドリフト帯別 ROI 分析の情報。対策検討の材料

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-22T06:00:09]
- key: `CALIBRATION_LIVE|bt=win: n=162 pred=0.4845 actual=0.3333 error=+0.1512 (+31%) brier=0.2311 [OVERC`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-22T06:00:09]
- key: `CALIBRATION_LIVE|S00(win): n=42 pred=0.4216 hit=0.1905 cal_err=+0.2311 brier=0.2111 BSS=-0.37 ROI`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-22T06:00:09]
- key: `CALIBRATION_LIVE|S01_NAKAANA1(win): n=76 pred=0.4813 hit=0.2632 cal_err=+0.2181 brier=0.2303 BSS=`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-22T06:00:09]
- key: `CALIBRATION_LIVE|S02_TETSUBAN(win): n=44 pred=0.5502 hit=0.5909 cal_err=-0.0407 brier=0.2516 BSS=`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-22T06:00:09]
- key: `CALIBRATION_LIVE|decile 0.30-0.40: n=9 pred=0.3177 actual=0.0000 gap=+0.3177`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-22T06:00:09]
- key: `CALIBRATION_LIVE|decile 0.40-0.50: n=41 pred=0.4304 actual=0.2195 gap=+0.2109`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-22T06:00:09]
- key: `CALIBRATION_LIVE|decile 0.50+: n=104 pred=0.5488 actual=0.4231 gap=+0.1257`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### 🟡 PAYOUT_RATIO_WEIRD  ×1  [2026-12-22T06:00:07]
- key: `PAYOUT_RATIO_WEIRD|pid=3533 bet=200 odds=4.9 payout=280 ratio=0.29`
- **FIX**: 同着分割 or 直前オッズ崩落の実現象。CRITICAL ではない、件数のみ監視

### 🟡 PAYOUT_RATIO_WEIRD  ×1  [2026-12-22T06:00:07]
- key: `PAYOUT_RATIO_WEIRD|pid=3538 bet=200 odds=3.3 payout=900 ratio=1.36`
- **FIX**: 同着分割 or 直前オッズ崩落の実現象。CRITICAL ではない、件数のみ監視

### 🟡 PAYOUT_RATIO_WEIRD  ×1  [2026-12-22T06:00:07]
- key: `PAYOUT_RATIO_WEIRD|pid=3551 bet=200 odds=3.5 payout=1400 ratio=2.00`
- **FIX**: 同着分割 or 直前オッズ崩落の実現象。CRITICAL ではない、件数のみ監視

### 🟡 PAYOUT_RATIO_WEIRD  ×1  [2026-12-22T06:00:07]
- key: `PAYOUT_RATIO_WEIRD|pid=3560 bet=200 odds=2.4 payout=600 ratio=1.25`
- **FIX**: 同着分割 or 直前オッズ崩落の実現象。CRITICAL ではない、件数のみ監視

### 🟡 PAYOUT_RATIO_WEIRD  ×1  [2026-12-22T06:00:07]
- key: `PAYOUT_RATIO_WEIRD|pid=3634 bet=200 odds=3.5 payout=200 ratio=0.29`
- **FIX**: 同着分割 or 直前オッズ崩落の実現象。CRITICAL ではない、件数のみ監視


以下、詳細セクション（通常読み飛ばし可）

## 環境・コード状態
- git_sha: `<error: Command '['git', '-C', '/opt/boa` dirty=True
- config.json md5: `eb532e851a30cd2f7e69bdf0dfca3f2b`
- strategies.json md5: `06b22dd935785e7947bf9c0f170b69a3`
- numpy=2.4.4 lightgbm=4.6.0 scipy=1.17.1
- **calibration_applied**: True ← predictor.py が校正を呼んでるか
- DB: 20.16MB / last modified 2026-12-22T08:00:06.501084+09:00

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
45 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-21 23:55:04,545 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-21 23:55:04,595 [INFO] predictor: Models loaded OK
2026-12-21 23:55:04,597 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-21 23:56:04,319 [INFO] run_cycle: === run_cycle 23:56:04 ===
2026-12-21 23:56:04,319 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-21 23:56:04,319 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-21 23:56:04,387 [INFO] predictor: Models loaded OK
2026-12-21 23:56:04,389 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-21 23:57:05,581 [INFO] run_cycle: === run_cycle 23:57:05 ===
2026-12-21 23:57:05,582 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-21 23:57:05,582 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-21 23:57:05,615 [INFO] predictor: Models loaded OK
2026-12-21 23:57:05,617 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-21 23:58:04,394 [INFO] run_cycle: === run_cycle 23:58:04 ===
2026-12-21 23:58:04,394 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-21 23:58:04,394 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-21 23:58:04,426 [INFO] predictor: Models loaded OK
2026-12-21 23:58:04,428 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-21 23:59:04,718 [INFO] run_cycle: === run_cycle 23:59:04 ===
2026-12-21 23:59:04,718 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-21 23:59:04,718 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-21 23:59:04,787 [INFO] predictor: Models loaded OK
2026-12-21 23:59:04,789 [INFO] run_cycle: run_cycle done: 0 notifications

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
    "c": 44
  },
  {
    "target": "primary",
    "ok": 1,
    "c": 44
  }
]
```

## Phase別通知記録 (24h)
{'final': 16, 'result': 8, 'scan': 20}

## アラート件数 (24h・種類別)
```
  ANOMALY_SCRAPER_FAILURE_BURST: 286
  FINAL_MISSING: 96
  PSI_DRIFT_DETECTED: 27
  STRATEGY_CI_FAIL: 17
  ANOMALY_SCAN_FINAL_RATIO: 13
  LARGE_ODDS_DRIFT: 2
  ANOMALY_BET_VOLUME_DROP: 1
```

## 戦略別 ROI (7日)
| sid | n | hits | cost | payout | PL | ROI |
|---|---|---|---|---|---|---|
| S00 | 11 | 3 | 3,300 | 3,660 | +360 | 1.109 |
| S01_NAKAANA1 | 15 | 1 | 3,000 | 400 | -2,600 | 0.133 |
| S02_TETSUBAN | 8 | 6 | 1,600 | 1,860 | +260 | 1.163 |

## 直近アラート (24h・新しい順)
```
[06:00:05] STRATEGY_CI_FAIL: {"ci_lo": null, "kind": "STRATEGY_CI_FAIL", "sid": "S02_TETSUBAN"}
[06:00:05] PSI_DRIFT_DETECTED: {"bt": "win", "kind": "PSI_DRIFT_DETECTED", "n_baseline": 128, "n_recent": 34, "psi": 0.642}
[23:53:04] FINAL_MISSING: {"deadline": "2026-12-21T11:10:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122116021110", "sid": "S01_NAKAANA1"}
[23:53:04] FINAL_MISSING: {"deadline": "2026-12-21T11:10:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122116021110", "sid": "S00"}
[23:52:04] FINAL_MISSING: {"deadline": "2026-12-21T11:05:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122121061105", "sid": "S01_NAKAANA1"}
[23:43:03] FINAL_MISSING: {"deadline": "2026-12-21T12:58:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122123101258", "sid": "S01_NAKAANA1"}
[23:43:03] FINAL_MISSING: {"deadline": "2026-12-21T12:54:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122116051254", "sid": "S00"}
[23:32:04] PSI_DRIFT_DETECTED: {"bt": "win", "kind": "PSI_DRIFT_DETECTED", "n_baseline": 128, "n_recent": 34, "psi": 0.642}
[23:32:04] ANOMALY_SCAN_FINAL_RATIO: {"abs_drop": -0.247, "baseline_mean": 0.4, "baseline_stdev": 0.108, "kind": "ANOMALY_SCAN_FINAL_RATIO", "today_ratio": 0.647, "today_scan_count": 17, "z_score": 2.28}
[23:21:04] STRATEGY_CI_FAIL: {"ci_lo": null, "kind": "STRATEGY_CI_FAIL", "sid": "S02_TETSUBAN"}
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
| S02_TETSUBAN | 0712R | win | 1 | 0.5123 | 2.6 | 1.33 | 200 | scan=2.1 drift=+23.8% | 20:29:26 |
| S01_NAKAANA1 | 206R | win | 1 | 0.5476 | 3.1 | 1.70 | 200 | scan=- drift=- | 19:54:23 |
| S02_TETSUBAN | 201R | win | 1 | 0.5891 | 2.0 | 1.18 | 200 | scan=2.0 drift=+0.0% | 17:39:11 |
| S01_NAKAANA1 | 015R | win | 1 | 0.5735 | 3.1 | 1.78 | 200 | scan=- drift=- | 17:07:38 |
| S01_NAKAANA1 | 014R | win | 1 | 0.5174 | 4.0 | 2.07 | 200 | scan=- drift=- | 16:42:45 |
| S02_TETSUBAN | 0912R | win | 1 | 0.5334 | 2.8 | 1.49 | 200 | scan=- drift=- | 16:09:10 |
| S01_NAKAANA1 | 024R | win | 1 | 0.4111 | 3.7 | 1.52 | 200 | scan=3.7 drift=+0.0% | 12:06:02 |
| S00 | 061R | win | 1 | 0.0754 | 5.0 | 0.38 | 300 | scan=6.9 drift=-27.5% | 10:31:27 |
| S01_NAKAANA1 | 117R | win | 1 | 0.4111 | 3.6 | 1.48 | 200 | scan=4.0 drift=-10.0% | 13:19:14 |
| S02_TETSUBAN | 165R | win | 1 | 0.4989 | 2.1 | 1.05 | 200 | scan=- drift=- | 12:46:13 |

## オッズドリフト統計 (7日)

| bt | n | avg | min | max | down10 | collapse(≤-30%) | any_large(≥10%) |
|---|---|---|---|---|---|---|---|
| win | 19 | +5.4% | -27.5% | +115.6% | 5 | 0 | 10 |

## 校正テーブル合格状況

- total: 27 グループ
- passed: 19
- failed: 8 — `2f|4, 2f|5, 3f|2, 3f|3, 3f|4, 3t|1, 3t|4, 3t|5`
- 主力グループ状態: ✅ (全12グループ合格)

## SRE Golden Signals (24h)

| Signal | Value |
|---|---|
| **Latency** (scan→final avg) | 422.2s |
| **Latency** (scan→final max) | 598.3s |
| **Traffic** (notifications 24h) | 44 |
| **Errors** (send fail rate) | ✅ 0.0% |

## 信ぴょう性メトリクス（予測精度の証拠）

### bt別: 予測確率 vs 実的中率
| bt | n | 予測avg | 実的中率 | 校正誤差 | 過信度 | Brier |
|---|---|---|---|---|---|---|
| win | 162 | 0.4845 | 0.3333 | +0.1512 | 🟡+31% | 0.2311 |

### 戦略別: 校正精度 + Brier Skill Score
| sid | bt | n | pred | actual | Brier | BSS | ROI |
|---|---|---|---|---|---|---|---|
| S00 | win | 42 | 0.4216 | 0.1905 | 0.2111 | 🔴-0.37 | 0.524 |
| S01_NAKAANA1 | win | 76 | 0.4813 | 0.2632 | 0.2303 | 🔴-0.19 | 0.621 |
| S02_TETSUBAN | win | 44 | 0.5502 | 0.5909 | 0.2516 | 🔴-0.04 | 0.932 |

### 確率デシル別: 校正カーブ
| 確率帯 | n | 予測avg | 実的中率 | gap |
|---|---|---|---|---|
| 0.30-0.50 | 50 | 0.4101 | 0.1800 | 🔴+0.2301 |
| 0.50+ | 104 | 0.5488 | 0.4231 | 🔴+0.1257 |

## Settlement Ratio データ品質

- 学習済み: 4バンド / fallback: 13バンド
| bt | odds帯 | source | n | ratio |
|---|---|---|---|---|
| win | <3.0 | ✅learned | 234 | 0.802 |
| win | <5.0 | ✅learned | 403 | 0.732 |
| win | <10.0 | ✅learned | 162 | 0.449 |
| win | <20.0 | ✅learned | 49 | 0.256 |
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
_auto-generated by claude_snapshot.py at 2026-12-22T08:00:01.795235+09:00_