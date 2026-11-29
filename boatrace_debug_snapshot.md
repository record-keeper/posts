# ClaudeDebug スナップショット

## 🔴 現状: RED

**生成**: 2026-11-29T12:10:01.315995+09:00

### 次に取るべきアクション
> RED最優先: PSI_DRIFT_DETECTED×25 (24h) → ログ/DB確認

### 検出された問題
- 🟡 FINAL_MISSING×97 (24h)
- 🔴 PSI_DRIFT_DETECTED×25 (24h)
- 🔴 STRATEGY_CI_FAIL×16 (24h)
- 🟡 LARGE_ODDS_DRIFT×2 (24h)
- 🔴 alert_manager dispatch 失敗確定 1件（手動確認必要）

---

## 🔧 AI デバッグキュー（このClaudeが対処）

### 🟡 ANOMALY_SCAN_FINAL_RATIO  ×1  [2026-11-29T12:09:49]
- key: `ANOMALY_SCAN_FINAL_RATIO|`
- **FIX**: scan→final成立率が7日baselineから2σ逸脱。scan/final window設定・odds取得タイミング

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-11-29T12:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 9 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-11-29T11:30:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 8 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_SCRAPER_FAILURE_BURST  ×16  [2026-11-29T11:10:54]
- key: `ANOMALY_SCRAPER_FAILURE_BURST|`
- **FIX**: 直近1h でscraper 3-retry 全敗多発。boatrace.jp 側timeout / IP ban / DDoS

### 🔴 STRATEGY_CI_FAIL  ×16  [2026-11-29T11:10:54]
- key: `STRATEGY_CI_FAIL|`
- **FIX**: grid戦略のOOS CI下限<1.0→論文基準で赤字リスク。strategies.json確認

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-11-29T10:30:04]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 5 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🔴 PSI_DRIFT_DETECTED  ×14  [2026-11-29T10:09:33]
- key: `PSI_DRIFT_DETECTED|`
- **FIX**: ml_prob 分布の PSI>0.25→モデル入力の分布シフト。校正テーブル再生成 or モデル再学習を検討

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-11-29T10:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 6 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_BET_VOLUME_DROP  ×19  [2026-11-29T09:00:39]
- key: `ANOMALY_BET_VOLUME_DROP|`
- **FIX**: 本日のbet数が7日baselineから2σ低下。戦略filter/ scan fix/run_cycle停止を疑え

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-11-29T06:00:16]
- key: `INSUFFICIENT_SAMPLE|S02_TETSUBAN: n=39<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ CALIBRATION_LIVE  ×1  [2026-11-29T06:00:16]
- key: `CALIBRATION_LIVE|decile 0.30-0.40: n=18 pred=0.3177 actual=0.1111 gap=+0.2066`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-11-29T06:00:16]
- key: `ROI_STAT|S00: n=50 hit%=16.0% hit_CI[Bonf]=[6.2,35.5]% ROI=0.44 ROI_boot95=[0.15,0.81]`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-11-29T06:00:16]
- key: `INSUFFICIENT_SAMPLE|S00: n=50<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ ROI_STAT  ×1  [2026-11-29T06:00:16]
- key: `ROI_STAT|S01_NAKAANA1: n=78 hit%=35.9% hit_CI[Bonf]=[22.3,52.2]% ROI=0.95 ROI_boot95=[0.6`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-11-29T06:00:16]
- key: `INSUFFICIENT_SAMPLE|S01_NAKAANA1: n=78<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ ROI_STAT  ×1  [2026-11-29T06:00:16]
- key: `ROI_STAT|S02_TETSUBAN: n=39 hit%=41.0% hit_CI[Bonf]=[21.9,63.3]% ROI=0.89 ROI_boot95=[0.4`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### 🟡 ORPHAN_SCAN  ×1  [2026-11-29T06:00:16]
- key: `ORPHAN_SCAN|291 件の scan に final/retreat 追従無し`
- **FIX**: scan 後 final も retreat も無い→当該レースの final 窓が短すぎ/fetch 失敗

### ℹ️ DRIFT_BUCKET  ×1  [2026-11-29T06:00:16]
- key: `DRIFT_BUCKET|drift -10%〜+10%: n=31 hit%=45.2% ROI=1.23 (コスト 6,700/回収 8,230)`
- **FIX**: ドリフト帯別 ROI 分析の情報。対策検討の材料

### ℹ️ CALIBRATION_LIVE  ×1  [2026-11-29T06:00:16]
- key: `CALIBRATION_LIVE|bt=win: n=167 pred=0.4736 actual=0.3114 error=+0.1622 (+34%) brier=0.2314 [OVERC`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-11-29T06:00:16]
- key: `CALIBRATION_LIVE|S00(win): n=50 pred=0.4056 hit=0.1600 cal_err=+0.2456 brier=0.1881 BSS=-0.40 ROI`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用


以下、詳細セクション（通常読み飛ばし可）

## 環境・コード状態
- git_sha: `<error: Command '['git', '-C', '/opt/boa` dirty=True
- config.json md5: `eb532e851a30cd2f7e69bdf0dfca3f2b`
- strategies.json md5: `06b22dd935785e7947bf9c0f170b69a3`
- numpy=2.4.4 lightgbm=4.6.0 scipy=1.17.1
- **calibration_applied**: True ← predictor.py が校正を呼んでるか
- DB: 18.9MB / last modified 2026-11-29T12:09:49.126062+09:00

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
ch_race 18/8: boats=6 odds=191/191
2026-11-29 12:08:27,498 [INFO] predictor: CALIBRATION_MODE=on
2026-11-29 12:08:27,498 [INFO] predictor: combos: {'win': 6, '2t': 30, '3t': 120}
2026-11-29 12:08:27,502 [INFO] run_cycle: fetched 18/8 [scan]: 156 combos
2026-11-29 12:08:38,755 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/racelist?rno=5&jcd=06&hd=20261129: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-11-29 12:09:10,044 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/odds3t?rno=5&jcd=06&hd=20261129: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-11-29 12:09:19,293 [INFO] scraper: odds3t: 120/120 parsed
2026-11-29 12:09:29,510 [INFO] scraper: odds3f: 20/20 parsed
2026-11-29 12:09:38,592 [INFO] scraper: odds2t: 29/30 parsed
2026-11-29 12:09:38,593 [INFO] scraper: odds2f: 15/15 parsed
2026-11-29 12:09:47,726 [INFO] scraper: odds_win: 6/6 parsed
2026-11-29 12:09:47,726 [INFO] scraper: fetch_race 06/5: boats=6 odds=190/191
2026-11-29 12:09:47,728 [INFO] predictor: CALIBRATION_MODE=on
2026-11-29 12:09:47,728 [INFO] predictor: combos: {'win': 6, '2t': 29, '3t': 120}
2026-11-29 12:09:47,732 [INFO] run_cycle: fetched 06/5 [scan]: 155 combos
2026-11-29 12:09:47,828 [INFO] race_id: notif: nid=2026112906051220 sid=S01_NAKAANA1 phase=scan rank=B
2026-11-29 12:09:48,145 [INFO] notifier: Discord notify OK (status=204)
2026-11-29 12:09:48,656 [INFO] notifier: Discord notify OK (status=204)
2026-11-29 12:09:48,772 [INFO] run_cycle: SCAN S01_NAKAANA1 浜名湖5R B
2026-11-29 12:09:48,915 [INFO] run_cycle: run_cycle done: 1 notifications
2026-11-29 12:10:05,859 [INFO] run_cycle: === run_cycle 12:10:05 ===
2026-11-29 12:10:05,879 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-11-29 12:10:05,879 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000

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
    "c": 29
  },
  {
    "target": "primary",
    "ok": 1,
    "c": 29
  }
]
```

## Phase別通知記録 (24h)
{'final': 7, 'result': 8, 'scan': 14}

## アラート件数 (24h・種類別)
```
  ANOMALY_SCRAPER_FAILURE_BURST: 261
  FINAL_MISSING: 97
  PSI_DRIFT_DETECTED: 25
  STRATEGY_CI_FAIL: 16
  ANOMALY_SCAN_FINAL_RATIO: 12
  ANOMALY_BET_VOLUME_DROP: 2
  LARGE_ODDS_DRIFT: 2
```

## 戦略別 ROI (7日)
| sid | n | hits | cost | payout | PL | ROI |
|---|---|---|---|---|---|---|
| S00 | 13 | 1 | 3,900 | 810 | -3,090 | 0.208 |
| S01_NAKAANA1 | 28 | 10 | 5,600 | 5,560 | -40 | 0.993 |
| S02_TETSUBAN | 11 | 5 | 2,200 | 1,880 | -320 | 0.855 |

## 直近アラート (24h・新しい順)
```
[12:09:48] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 9, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 520}
[12:09:48] ANOMALY_SCAN_FINAL_RATIO: {"abs_drop": 0.219, "baseline_mean": 0.469, "baseline_stdev": 0.087, "kind": "ANOMALY_SCAN_FINAL_RATIO", "today_ratio": 0.25, "today_scan_count": 4, "z_score": -2.53}
[12:06:44] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 9, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 516}
[12:03:56] FINAL_MISSING: {"deadline": "2026-11-29T11:33:00+09:00", "kind": "FINAL_MISSING", "nid": "2026112923071133", "sid": "S01_NAKAANA1"}
[12:03:56] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 9, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 512}
[11:59:45] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 9, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 504}
[11:57:59] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 9, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 496}
[11:45:37] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 7, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 492}
[11:41:04] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 8, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 495}
[11:39:21] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 8, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 494}
```

## 本日残レース: 132件

## 本日nidレジャー（ID単位完遂突合せ）
- race_schedule: 180件 登録 / 48件 締切済
- 通知発射: scan=4 nid / final=3 nid / result=2 nid
- predictions: 3 / うち結果DB記録済: 2
- ✅ 結果DBあるが通知未発射: 0件 `tools/backfill_result_notifications.py` で救済可
- 🔴 scan後final無しのまま締切: 2件（FINAL_MISSING の温床）

## 直近送信失敗 (24h)
```
```

## 最新 predictions サンプル (計算spot-check用)
| sid | race | bt | combo | p | odds | ev | bet | at |
|---|---|---|---|---|---|---|---|---|
| S01_NAKAANA1 | 064R | win | 1 | 0.3177 | 3.5 | 1.11 | 200 | scan=- drift=- | 11:47:25 |
| S01_NAKAANA1 | 133R | win | 1 | 0.3177 | 3.7 | 1.18 | 200 | scan=3.0 drift=+23.3% | 11:29:51 |
| S00 | 233R | win | 1 | 0.5123 | 4.3 | 2.20 | 300 | scan=- drift=- | 09:34:37 |
| S02_TETSUBAN | 0710R | win | 1 | 0.5476 | 2.4 | 1.31 | 200 | scan=2.0 drift=+20.0% | 19:27:03 |
| S02_TETSUBAN | 078R | win | 1 | 0.5735 | 2.0 | 1.15 | 200 | scan=2.1 drift=-4.8% | 18:26:35 |
| S01_NAKAANA1 | 013R | win | 1 | 0.5735 | 4.1 | 2.35 | 200 | scan=3.1 drift=+32.3% | 16:17:39 |
| S01_NAKAANA1 | 073R | win | 1 | 0.4111 | 4.6 | 1.89 | 200 | scan=- drift=- | 16:12:48 |
| S01_NAKAANA1 | 024R | win | 1 | 0.5123 | 4.2 | 2.15 | 200 | scan=3.7 drift=+13.5% | 12:05:13 |
| S01_NAKAANA1 | 148R | win | 1 | 0.4111 | 3.6 | 1.48 | 200 | scan=3.5 drift=+2.9% | 11:54:36 |
| S01_NAKAANA1 | 235R | win | 1 | 0.5123 | 3.7 | 1.90 | 200 | scan=- drift=- | 10:32:00 |

## オッズドリフト統計 (7日)

| bt | n | avg | min | max | down10 | collapse(≤-30%) | any_large(≥10%) |
|---|---|---|---|---|---|---|---|
| win | 25 | +13.1% | -58.9% | +114.7% | 5 | 2 | 20 |

## 校正テーブル合格状況

- total: 27 グループ
- passed: 19
- failed: 8 — `2f|4, 2f|5, 3f|2, 3f|3, 3f|4, 3t|1, 3t|4, 3t|5`
- 主力グループ状態: ✅ (全12グループ合格)

## SRE Golden Signals (24h)

| Signal | Value |
|---|---|
| **Latency** (scan→final avg) | 298.9s |
| **Latency** (scan→final max) | 452.7s |
| **Traffic** (notifications 24h) | 29 |
| **Errors** (send fail rate) | ✅ 0.0% |
| **Saturation** (S00) | 300円 used |
| **Saturation** (S01_NAKAANA1) | 400円 used |

## 信ぴょう性メトリクス（予測精度の証拠）

### bt別: 予測確率 vs 実的中率
| bt | n | 予測avg | 実的中率 | 校正誤差 | 過信度 | Brier |
|---|---|---|---|---|---|---|
| win | 168 | 0.4721 | 0.3095 | +0.1626 | 🟡+34% | 0.2300 |

### 戦略別: 校正精度 + Brier Skill Score
| sid | bt | n | pred | actual | Brier | BSS | ROI |
|---|---|---|---|---|---|---|---|
| S00 | win | 51 | 0.4077 | 0.1569 | 0.1896 | 🔴-0.43 | 0.435 |
| S01_NAKAANA1 | win | 79 | 0.4797 | 0.3544 | 0.2362 | 🔴-0.03 | 0.938 |
| S02_TETSUBAN | win | 38 | 0.5428 | 0.4211 | 0.2715 | 🔴-0.11 | 0.918 |

### 確率デシル別: 校正カーブ
| 確率帯 | n | 予測avg | 実的中率 | gap |
|---|---|---|---|---|
| 0.30-0.50 | 65 | 0.4054 | 0.2769 | 🔴+0.1285 |
| 0.50+ | 96 | 0.5429 | 0.3542 | 🔴+0.1887 |

## Settlement Ratio データ品質

- 学習済み: 4バンド / fallback: 13バンド
| bt | odds帯 | source | n | ratio |
|---|---|---|---|---|
| win | <3.0 | ✅learned | 213 | 0.817 |
| win | <5.0 | ✅learned | 389 | 0.738 |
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
_auto-generated by claude_snapshot.py at 2026-11-29T12:10:01.315995+09:00_