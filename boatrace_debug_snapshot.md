# ClaudeDebug スナップショット

## 🔴 現状: RED

**生成**: 2026-12-17T11:00:01.807617+09:00

### 次に取るべきアクション
> RED最優先: PSI_DRIFT_DETECTED×28 (24h) → ログ/DB確認

### 検出された問題
- 🟡 FINAL_MISSING×97 (24h)
- 🔴 PSI_DRIFT_DETECTED×28 (24h)
- 🔴 STRATEGY_CI_FAIL×17 (24h)
- 🟡 LARGE_ODDS_DRIFT×1 (24h)
- 🔴 alert_manager dispatch 失敗確定 1件（手動確認必要）

---

## 🔧 AI デバッグキュー（このClaudeが対処）

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-17T11:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 8 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-17T10:30:05]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 7 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_SCRAPER_FAILURE_BURST  ×10  [2026-12-17T10:21:07]
- key: `ANOMALY_SCRAPER_FAILURE_BURST|`
- **FIX**: 直近1h でscraper 3-retry 全敗多発。boatrace.jp 側timeout / IP ban / DDoS

### 🔴 PSI_DRIFT_DETECTED  ×14  [2026-12-17T10:05:51]
- key: `PSI_DRIFT_DETECTED|`
- **FIX**: ml_prob 分布の PSI>0.25→モデル入力の分布シフト。校正テーブル再生成 or モデル再学習を検討

### 🔴 STRATEGY_CI_FAIL  ×14  [2026-12-17T10:05:51]
- key: `STRATEGY_CI_FAIL|`
- **FIX**: grid戦略のOOS CI下限<1.0→論文基準で赤字リスク。strategies.json確認

### 🟡 ANOMALY_BET_VOLUME_DROP  ×12  [2026-12-17T10:00:10]
- key: `ANOMALY_BET_VOLUME_DROP|`
- **FIX**: 本日のbet数が7日baselineから2σ低下。戦略filter/ scan fix/run_cycle停止を疑え

### 🟡 ANOMALY_SCAN_FINAL_RATIO  ×17  [2026-12-17T09:48:38]
- key: `ANOMALY_SCAN_FINAL_RATIO|`
- **FIX**: scan→final成立率が7日baselineから2σ逸脱。scan/final window設定・odds取得タイミング

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-17T06:00:08]
- key: `INSUFFICIENT_SAMPLE|S02_TETSUBAN: n=39<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-17T06:00:08]
- key: `INSUFFICIENT_SAMPLE|S01_NAKAANA1: n=78<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### 🟡 ORPHAN_SCAN  ×1  [2026-12-17T06:00:08]
- key: `ORPHAN_SCAN|303 件の scan に final/retreat 追従無し`
- **FIX**: scan 後 final も retreat も無い→当該レースの final 窓が短すぎ/fetch 失敗

### ℹ️ ROI_STAT  ×1  [2026-12-17T06:00:08]
- key: `ROI_STAT|S00: n=41 hit%=17.1% hit_CI[Bonf]=[6.2,39.1]% ROI=0.35 ROI_boot95=[0.12,0.63]`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-17T06:00:08]
- key: `ROI_STAT|S01_NAKAANA1: n=78 hit%=30.8% hit_CI[Bonf]=[18.2,47.1]% ROI=0.70 ROI_boot95=[0.4`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-17T06:00:08]
- key: `ROI_STAT|S02_TETSUBAN: n=39 hit%=56.4% hit_CI[Bonf]=[34.4,76.1]% ROI=1.09 ROI_boot95=[0.6`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ DRIFT_BUCKET  ×1  [2026-12-17T06:00:08]
- key: `DRIFT_BUCKET|drift -10%〜+10%: n=30 hit%=23.3% ROI=0.61 (コスト 6,700/回収 4,060)`
- **FIX**: ドリフト帯別 ROI 分析の情報。対策検討の材料

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-17T06:00:08]
- key: `CALIBRATION_LIVE|bt=win: n=158 pred=0.4865 actual=0.3354 error=+0.1510 (+31%) brier=0.2294 [OVERC`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-17T06:00:08]
- key: `CALIBRATION_LIVE|S00(win): n=41 pred=0.4445 hit=0.1707 cal_err=+0.2737 brier=0.2052 BSS=-0.45 ROI`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-17T06:00:08]
- key: `CALIBRATION_LIVE|S01_NAKAANA1(win): n=78 pred=0.4787 hit=0.3077 cal_err=+0.1710 brier=0.2285 BSS=`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-17T06:00:08]
- key: `CALIBRATION_LIVE|S02_TETSUBAN(win): n=39 pred=0.5462 hit=0.5641 cal_err=-0.0179 brier=0.2567 BSS=`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-17T06:00:08]
- key: `CALIBRATION_LIVE|decile 0.30-0.40: n=11 pred=0.3177 actual=0.0909 gap=+0.2268`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-17T06:00:08]
- key: `CALIBRATION_LIVE|decile 0.40-0.50: n=41 pred=0.4347 actual=0.2439 gap=+0.1908`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用


以下、詳細セクション（通常読み飛ばし可）

## 環境・コード状態
- git_sha: `<error: Command '['git', '-C', '/opt/boa` dirty=True
- config.json md5: `eb532e851a30cd2f7e69bdf0dfca3f2b`
- strategies.json md5: `06b22dd935785e7947bf9c0f170b69a3`
- numpy=2.4.4 lightgbm=4.6.0 scipy=1.17.1
- **calibration_applied**: True ← predictor.py が校正を呼んでるか
- DB: 19.89MB / last modified 2026-12-17T11:00:03.966039+09:00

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
R S
2026-12-17 10:57:46,695 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/racelist?rno=6&jcd=10&hd=20261217: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-17 10:58:07,901 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/beforeinfo?rno=6&jcd=10&hd=20261217: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-17 10:58:26,427 [INFO] scraper: odds3t: 120/120 parsed
2026-12-17 10:58:35,528 [INFO] scraper: odds3f: 19/20 parsed
2026-12-17 10:58:46,540 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/odds2tf?rno=6&jcd=10&hd=20261217: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-17 10:58:55,788 [INFO] scraper: odds2t: 30/30 parsed
2026-12-17 10:58:55,789 [INFO] scraper: odds2f: 15/15 parsed
2026-12-17 10:59:04,896 [INFO] scraper: odds_win: 5/6 parsed
2026-12-17 10:59:04,897 [INFO] scraper: fetch_race 10/6: boats=6 odds=189/191
2026-12-17 10:59:04,899 [INFO] predictor: CALIBRATION_MODE=on
2026-12-17 10:59:04,899 [INFO] predictor: combos: {'win': 5, '2t': 30, '3t': 120}
2026-12-17 10:59:04,903 [INFO] run_cycle: fetched 10/6 [scan]: 155 combos
2026-12-17 10:59:06,317 [INFO] race_id: notif: nid=2026121710061109 sid=S00 phase=scan rank=A
2026-12-17 10:59:06,797 [INFO] notifier: Discord notify OK (status=204)
2026-12-17 10:59:08,112 [INFO] notifier: Discord notify OK (status=204)
2026-12-17 10:59:08,186 [INFO] run_cycle: SCAN S00 三国6R A
2026-12-17 10:59:08,222 [INFO] race_id: notif: nid=2026121710061109 sid=S01_NAKAANA1 phase=scan rank=A
2026-12-17 10:59:08,655 [INFO] notifier: Discord notify OK (status=204)
2026-12-17 10:59:09,175 [INFO] notifier: Discord notify OK (status=204)
2026-12-17 10:59:09,180 [INFO] run_cycle: SCAN S01_NAKAANA1 三国6R A
2026-12-17 10:59:09,286 [INFO] run_cycle: run_cycle done: 3 notifications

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
    "c": 51
  },
  {
    "target": "primary",
    "ok": 1,
    "c": 51
  }
]
```

## Phase別通知記録 (24h)
{'final': 15, 'result': 6, 'scan': 30}

## アラート件数 (24h・種類別)
```
  ANOMALY_SCRAPER_FAILURE_BURST: 222
  FINAL_MISSING: 97
  PSI_DRIFT_DETECTED: 28
  STRATEGY_CI_FAIL: 17
  ANOMALY_SCAN_FINAL_RATIO: 3
  ANOMALY_BET_VOLUME_DROP: 1
  LARGE_ODDS_DRIFT: 1
```

## 戦略別 ROI (7日)
| sid | n | hits | cost | payout | PL | ROI |
|---|---|---|---|---|---|---|
| S00 | 12 | 2 | 3,600 | 1,050 | -2,550 | 0.292 |
| S01_NAKAANA1 | 17 | 4 | 3,400 | 1,220 | -2,180 | 0.359 |
| S02_TETSUBAN | 7 | 7 | 1,400 | 2,440 | +1,040 | 1.743 |

## 直近アラート (24h・新しい順)
```
[10:59:09] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 8, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 512}
[10:55:35] FINAL_MISSING: {"deadline": "2026-12-17T10:23:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121705011023", "sid": "S02_TETSUBAN"}
[10:55:35] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 8, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 495}
[10:49:19] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 9, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 485}
[10:43:58] PSI_DRIFT_DETECTED: {"bt": "win", "kind": "PSI_DRIFT_DETECTED", "n_baseline": 122, "n_recent": 36, "psi": 0.569}
[10:43:58] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 8, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 480}
[10:39:42] PSI_DRIFT_DETECTED: {"bt": "win", "kind": "PSI_DRIFT_DETECTED", "n_baseline": 123, "n_recent": 36, "psi": 0.572}
[10:39:42] LARGE_ODDS_DRIFT: {"combo": "1", "drift_pct": -19.5, "final": 3.3, "kind": "LARGE_ODDS_DRIFT", "race": "105R", "scan": 4.1, "sid": "S01_NAKAANA1"}
[10:39:42] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 8, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 461}
[10:39:42] ANOMALY_SCAN_FINAL_RATIO: {"abs_drop": -0.2, "baseline_mean": 0.4, "baseline_stdev": 0.092, "kind": "ANOMALY_SCAN_FINAL_RATIO", "today_ratio": 0.6, "today_scan_count": 5, "z_score": 2.18}
```

## 本日残レース: 122件

## 本日nidレジャー（ID単位完遂突合せ）
- race_schedule: 144件 登録 / 22件 締切済
- 通知発射: scan=9 nid / final=4 nid / result=0 nid
- predictions: 1 / うち結果DB記録済: 0
- ✅ 結果DBあるが通知未発射: 0件 `tools/backfill_result_notifications.py` で救済可
- 🔴 scan後final無しのまま締切: 4件（FINAL_MISSING の温床）

## 直近送信失敗 (24h)
```
```

## 最新 predictions サンプル (計算spot-check用)
| sid | race | bt | combo | p | odds | ev | bet | at |
|---|---|---|---|---|---|---|---|---|
| S01_NAKAANA1 | 105R | win | 1 | 0.4111 | 3.3 | 1.36 | 200 | scan=4.1 drift=-19.5% | 10:36:11 |
| S01_NAKAANA1 | 128R | win | 1 | 0.4111 | 3.5 | 1.44 | 200 | scan=3.3 drift=+6.1% | 18:04:38 |
| S01_NAKAANA1 | 226R | win | 1 | 0.5123 | 3.2 | 1.64 | 200 | scan=- drift=- | 13:13:59 |
| S00 | 175R | win | 1 | 0.4989 | 6.0 | 2.99 | 300 | scan=4.1 drift=+46.3% | 12:01:26 |
| S00 | 032R | win | 1 | 0.1957 | 6.7 | 1.31 | 300 | scan=- drift=- | 11:24:23 |
| S00 | 106R | win | 1 | 0.2082 | 12.0 | 2.50 | 300 | scan=11.6 drift=+3.4% | 11:07:25 |
| S00 | 172R | win | 1 | 0.5123 | 9.0 | 4.61 | 300 | scan=6.7 drift=+34.3% | 10:40:11 |
| S01_NAKAANA1 | 155R | win | 1 | 0.4111 | 4.2 | 1.73 | 200 | scan=4.5 drift=-6.7% | 16:59:13 |
| S00 | 153R | win | 1 | 0.4111 | 9.7 | 3.99 | 300 | scan=4.5 drift=+115.6% | 16:06:59 |
| S02_TETSUBAN | 039R | win | 1 | 0.5476 | 2.8 | 1.53 | 200 | scan=- drift=- | 14:29:38 |

## オッズドリフト統計 (7日)

| bt | n | avg | min | max | down10 | collapse(≤-30%) | any_large(≥10%) |
|---|---|---|---|---|---|---|---|
| win | 20 | +7.9% | -26.1% | +115.6% | 5 | 0 | 11 |

## 校正テーブル合格状況

- total: 27 グループ
- passed: 19
- failed: 8 — `2f|4, 2f|5, 3f|2, 3f|3, 3f|4, 3t|1, 3t|4, 3t|5`
- 主力グループ状態: ✅ (全12グループ合格)

## SRE Golden Signals (24h)

| Signal | Value |
|---|---|
| **Latency** (scan→final avg) | 363.8s |
| **Latency** (scan→final max) | 622.4s |
| **Traffic** (notifications 24h) | 51 |
| **Errors** (send fail rate) | ✅ 0.0% |
| **Saturation** (S01_NAKAANA1) | 200円 used |

## 信ぴょう性メトリクス（予測精度の証拠）

### bt別: 予測確率 vs 実的中率
| bt | n | 予測avg | 実的中率 | 校正誤差 | 過信度 | Brier |
|---|---|---|---|---|---|---|
| win | 157 | 0.4862 | 0.3376 | +0.1486 | 🟡+31% | 0.2291 |

### 戦略別: 校正精度 + Brier Skill Score
| sid | bt | n | pred | actual | Brier | BSS | ROI |
|---|---|---|---|---|---|---|---|
| S00 | win | 40 | 0.4422 | 0.1750 | 0.2032 | 🔴-0.41 | 0.36 |
| S01_NAKAANA1 | win | 78 | 0.4787 | 0.3077 | 0.2285 | 🔴-0.07 | 0.699 |
| S02_TETSUBAN | win | 39 | 0.5462 | 0.5641 | 0.2567 | 🔴-0.04 | 1.092 |

### 確率デシル別: 校正カーブ
| 確率帯 | n | 予測avg | 実的中率 | gap |
|---|---|---|---|---|
| 0.30-0.50 | 52 | 0.4099 | 0.2115 | 🔴+0.1984 |
| 0.50+ | 99 | 0.5482 | 0.4242 | 🔴+0.1239 |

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
_auto-generated by claude_snapshot.py at 2026-12-17T11:00:01.807617+09:00_