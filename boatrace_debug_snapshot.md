# ClaudeDebug スナップショット

## 🔴 現状: RED

**生成**: 2026-12-27T12:20:01.566980+09:00

### 次に取るべきアクション
> RED最優先: CRITICAL_ODDS_COLLAPSE×1 (24h) → ログ/DB確認

### 検出された問題
- 🔴 PSI_DRIFT_DETECTED×23 (24h)
- 🟡 FINAL_MISSING×19 (24h)
- 🔴 STRATEGY_CI_FAIL×17 (24h)
- 🔴 CRITICAL_ODDS_COLLAPSE×1 (24h)
- 🔴 alert_manager dispatch 失敗確定 1件（手動確認必要）

---

## 🔧 AI デバッグキュー（このClaudeが対処）

### 🔴 PSI_DRIFT_DETECTED  ×3  [2026-12-27T12:06:54]
- key: `PSI_DRIFT_DETECTED|`
- **FIX**: ml_prob 分布の PSI>0.25→モデル入力の分布シフト。校正テーブル再生成 or モデル再学習を検討

### 🔴 STRATEGY_CI_FAIL  ×3  [2026-12-27T12:06:54]
- key: `STRATEGY_CI_FAIL|`
- **FIX**: grid戦略のOOS CI下限<1.0→論文基準で赤字リスク。strategies.json確認

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-27T12:00:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 4 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_SCAN_FINAL_RATIO  ×6  [2026-12-27T11:47:40]
- key: `ANOMALY_SCAN_FINAL_RATIO|`
- **FIX**: scan→final成立率が7日baselineから2σ逸脱。scan/final window設定・odds取得タイミング

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-27T11:30:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 6 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_SCRAPER_FAILURE_BURST  ×10  [2026-12-27T11:27:01]
- key: `ANOMALY_SCRAPER_FAILURE_BURST|`
- **FIX**: 直近1h でscraper 3-retry 全敗多発。boatrace.jp 側timeout / IP ban / DDoS

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-27T11:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 9 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-27T10:30:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 7 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-27T06:00:10]
- key: `INSUFFICIENT_SAMPLE|S02_TETSUBAN: n=41<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### 🟡 ORPHAN_SCAN  ×1  [2026-12-27T06:00:10]
- key: `ORPHAN_SCAN|303 件の scan に final/retreat 追従無し`
- **FIX**: scan 後 final も retreat も無い→当該レースの final 窓が短すぎ/fetch 失敗

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-27T06:00:10]
- key: `CALIBRATION_LIVE|decile 0.30-0.40: n=7 pred=0.3177 actual=0.0000 gap=+0.3177`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-27T06:00:10]
- key: `ROI_STAT|S00: n=37 hit%=24.3% hit_CI[Bonf]=[10.1,48.0]% ROI=0.63 ROI_boot95=[0.25,1.06]`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-27T06:00:10]
- key: `INSUFFICIENT_SAMPLE|S00: n=37<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ ROI_STAT  ×1  [2026-12-27T06:00:10]
- key: `ROI_STAT|S01_NAKAANA1: n=68 hit%=20.6% hit_CI[Bonf]=[10.1,37.5]% ROI=0.43 ROI_boot95=[0.2`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-27T06:00:10]
- key: `INSUFFICIENT_SAMPLE|S01_NAKAANA1: n=68<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ ROI_STAT  ×1  [2026-12-27T06:00:10]
- key: `ROI_STAT|S02_TETSUBAN: n=41 hit%=63.4% hit_CI[Bonf]=[41.2,81.1]% ROI=0.96 ROI_boot95=[0.7`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ DRIFT_BUCKET  ×1  [2026-12-27T06:00:10]
- key: `DRIFT_BUCKET|drift -10%〜+10%: n=28 hit%=17.9% ROI=0.28 (コスト 6,100/回収 1,720)`
- **FIX**: ドリフト帯別 ROI 分析の情報。対策検討の材料

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-27T06:00:10]
- key: `CALIBRATION_LIVE|bt=win: n=146 pred=0.4937 actual=0.3356 error=+0.1581 (+32%) brier=0.2327 [OVERC`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-27T06:00:10]
- key: `CALIBRATION_LIVE|S00(win): n=37 pred=0.4361 hit=0.2432 cal_err=+0.1929 brier=0.2219 BSS=-0.21 ROI`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-27T06:00:10]
- key: `CALIBRATION_LIVE|S01_NAKAANA1(win): n=68 pred=0.4904 hit=0.2059 cal_err=+0.2845 brier=0.2305 BSS=`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用


以下、詳細セクション（通常読み飛ばし可）

## 環境・コード状態
- git_sha: `<error: Command '['git', '-C', '/opt/boa` dirty=True
- config.json md5: `eb532e851a30cd2f7e69bdf0dfca3f2b`
- strategies.json md5: `06b22dd935785e7947bf9c0f170b69a3`
- numpy=2.4.4 lightgbm=4.6.0 scipy=1.17.1
- **calibration_applied**: True ← predictor.py が校正を呼んでるか
- DB: 20.43MB / last modified 2026-12-27T12:18:12.264142+09:00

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
ctionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-27 12:17:16,431 [INFO] scraper: odds3f: 20/20 parsed
2026-12-27 12:17:27,444 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/odds2tf?rno=5&jcd=13&hd=20261227: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-27 12:17:38,501 [WARNING] scraper: fetch error (2/3): https://www.boatrace.jp/owpc/pc/race/odds2tf?rno=5&jcd=13&hd=20261227: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 3s
2026-12-27 12:17:50,754 [INFO] scraper: odds2t: 30/30 parsed
2026-12-27 12:17:50,755 [INFO] scraper: odds2f: 15/15 parsed
2026-12-27 12:18:01,767 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/oddstf?rno=5&jcd=13&hd=20261227: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-27 12:18:11,876 [INFO] scraper: odds_win: 5/6 parsed
2026-12-27 12:18:11,876 [INFO] scraper: fetch_race 13/5: boats=6 odds=190/191
2026-12-27 12:18:11,879 [INFO] predictor: CALIBRATION_MODE=on
2026-12-27 12:18:11,879 [INFO] predictor: combos: {'win': 5, '2t': 30, '3t': 120}
2026-12-27 12:18:11,883 [INFO] run_cycle: fetched 13/5 [scan]: 155 combos
2026-12-27 12:18:11,998 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-27 12:19:03,919 [INFO] run_cycle: === run_cycle 12:19:03 ===
2026-12-27 12:19:03,920 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-27 12:19:03,920 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-27 12:19:03,949 [INFO] predictor: Models loaded OK
2026-12-27 12:19:32,670 [INFO] scraper: odds3t: 120/120 parsed
2026-12-27 12:19:42,834 [INFO] scraper: odds3f: 20/20 parsed
2026-12-27 12:19:52,940 [INFO] scraper: odds2t: 30/30 parsed
2026-12-27 12:19:52,941 [INFO] scraper: odds2f: 15/15 parsed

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
    "c": 21
  },
  {
    "target": "primary",
    "ok": 1,
    "c": 21
  }
]
```

## Phase別通知記録 (24h)
{'final': 7, 'result': 2, 'scan': 12}

## アラート件数 (24h・種類別)
```
  ANOMALY_SCRAPER_FAILURE_BURST: 241
  PSI_DRIFT_DETECTED: 23
  FINAL_MISSING: 19
  STRATEGY_CI_FAIL: 17
  ANOMALY_SCAN_FINAL_RATIO: 7
  ANOMALY_BET_VOLUME_DROP: 2
  CRITICAL_ODDS_COLLAPSE: 1
```

## 戦略別 ROI (7日)
| sid | n | hits | cost | payout | PL | ROI |
|---|---|---|---|---|---|---|
| S00 | 9 | 1 | 2,700 | 360 | -2,340 | 0.133 |
| S01_NAKAANA1 | 17 | 3 | 3,400 | 1,300 | -2,100 | 0.382 |
| S02_TETSUBAN | 9 | 6 | 1,800 | 1,820 | +20 | 1.011 |

## 直近アラート (24h・新しい順)
```
[12:18:12] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 3, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 533}
[12:18:12] ANOMALY_SCAN_FINAL_RATIO: {"abs_drop": 0.217, "baseline_mean": 0.439, "baseline_stdev": 0.192, "kind": "ANOMALY_SCAN_FINAL_RATIO", "today_ratio": 0.222, "today_scan_count": 9, "z_score": -1.13}
[12:11:58] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 4, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 523}
[12:11:58] ANOMALY_SCAN_FINAL_RATIO: {"abs_drop": 0.328, "baseline_mean": 0.439, "baseline_stdev": 0.192, "kind": "ANOMALY_SCAN_FINAL_RATIO", "today_ratio": 0.111, "today_scan_count": 9, "z_score": -1.7}
[12:06:54] STRATEGY_CI_FAIL: {"ci_lo": null, "kind": "STRATEGY_CI_FAIL", "sid": "S02_TETSUBAN"}
[12:06:54] FINAL_MISSING: {"deadline": "2026-12-27T10:33:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122710051033", "sid": "S00"}
[12:06:54] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 4, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 517}
[11:58:19] FINAL_MISSING: {"deadline": "2026-12-27T11:27:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122713031127", "sid": "S01_NAKAANA1"}
[11:58:19] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 5, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 523}
[11:53:56] PSI_DRIFT_DETECTED: {"bt": "win", "kind": "PSI_DRIFT_DETECTED", "n_baseline": 110, "n_recent": 35, "psi": 1.128}
```

## 本日残レース: 140件

## 本日nidレジャー（ID単位完遂突合せ）
- race_schedule: 192件 登録 / 52件 締切済
- 通知発射: scan=9 nid / final=3 nid / result=1 nid
- predictions: 3 / うち結果DB記録済: 1
- ✅ 結果DBあるが通知未発射: 0件 `tools/backfill_result_notifications.py` で救済可
- 🔴 scan後final無しのまま締切: 7件（FINAL_MISSING の温床）

## 直近送信失敗 (24h)
```
```

## 最新 predictions サンプル (計算spot-check用)
| sid | race | bt | combo | p | odds | ev | bet | at |
|---|---|---|---|---|---|---|---|---|
| S01_NAKAANA1 | 033R | win | 1 | 0.5735 | 4.5 | 2.58 | 200 | scan=- drift=- | 11:50:13 |
| S00 | 033R | win | 1 | 0.5735 | 4.5 | 2.58 | 300 | scan=- drift=- | 11:50:11 |
| S00 | 032R | win | 1 | 0.5048 | 14.3 | 7.22 | 300 | scan=24.9 drift=-42.6% | 11:25:07 |
| S00 | 076R | win | 1 | 0.5123 | 5.2 | 2.66 | 300 | scan=- drift=- | 17:27:00 |
| S00 | 035R | win | 1 | 0.5719 | 6.3 | 3.60 | 300 | scan=- drift=- | 12:41:24 |
| S00 | 082R | win | 1 | 0.5174 | 18.3 | 9.47 | 300 | scan=- drift=- | 10:47:00 |
| S01_NAKAANA1 | 014R | win | 1 | 0.5334 | 3.8 | 2.03 | 200 | scan=4.1 drift=-7.3% | 16:44:11 |
| S01_NAKAANA1 | 154R | win | 1 | 0.4111 | 3.9 | 1.60 | 200 | scan=- drift=- | 16:38:13 |
| S02_TETSUBAN | 1310R | win | 1 | 0.5334 | 2.8 | 1.49 | 200 | scan=- drift=- | 15:03:36 |
| S01_NAKAANA1 | 066R | win | 1 | 0.5174 | 4.8 | 2.48 | 200 | scan=- drift=- | 12:52:37 |

## オッズドリフト統計 (7日)

| bt | n | avg | min | max | down10 | collapse(≤-30%) | any_large(≥10%) |
|---|---|---|---|---|---|---|---|
| win | 11 | -3.8% | -42.6% | +35.0% | 3 | 2 | 6 |

## 校正テーブル合格状況

- total: 27 グループ
- passed: 19
- failed: 8 — `2f|4, 2f|5, 3f|2, 3f|3, 3f|4, 3t|1, 3t|4, 3t|5`
- 主力グループ状態: ✅ (全12グループ合格)

## SRE Golden Signals (24h)

| Signal | Value |
|---|---|
| **Latency** (scan→final avg) | 340.8s |
| **Latency** (scan→final max) | 432.3s |
| **Traffic** (notifications 24h) | 21 |
| **Errors** (send fail rate) | ✅ 0.0% |
| **Saturation** (S00) | 600円 used |
| **Saturation** (S01_NAKAANA1) | 200円 used |

## 信ぴょう性メトリクス（予測精度の証拠）

### bt別: 予測確率 vs 実的中率
| bt | n | 予測avg | 実的中率 | 校正誤差 | 過信度 | Brier |
|---|---|---|---|---|---|---|
| win | 143 | 0.4919 | 0.3357 | +0.1562 | 🟡+32% | 0.2309 |

### 戦略別: 校正精度 + Brier Skill Score
| sid | bt | n | pred | actual | Brier | BSS | ROI |
|---|---|---|---|---|---|---|---|
| S00 | win | 36 | 0.4317 | 0.2222 | 0.2200 | 🔴-0.27 | 0.569 |
| S01_NAKAANA1 | win | 67 | 0.4892 | 0.2090 | 0.2291 | 🔴-0.39 | 0.434 |
| S02_TETSUBAN | win | 40 | 0.5505 | 0.6500 | 0.2439 | 🔴-0.07 | 0.985 |

### 確率デシル別: 校正カーブ
| 確率帯 | n | 予測avg | 実的中率 | gap |
|---|---|---|---|---|
| 0.30-0.50 | 38 | 0.4124 | 0.1579 | 🔴+0.2545 |
| 0.50+ | 97 | 0.5509 | 0.4227 | 🔴+0.1283 |

## Settlement Ratio データ品質

- 学習済み: 4バンド / fallback: 13バンド
| bt | odds帯 | source | n | ratio |
|---|---|---|---|---|
| win | <3.0 | ✅learned | 238 | 0.799 |
| win | <5.0 | ✅learned | 405 | 0.732 |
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
_auto-generated by claude_snapshot.py at 2026-12-27T12:20:01.566980+09:00_