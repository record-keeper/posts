# ClaudeDebug スナップショット

## 🔴 現状: RED

**生成**: 2026-12-02T12:50:01.825463+09:00

### 次に取るべきアクション
> RED最優先: STRATEGY_CI_FAIL×17 (24h) → ログ/DB確認

### 検出された問題
- 🟡 FINAL_MISSING×98 (24h)
- 🔴 STRATEGY_CI_FAIL×17 (24h)
- 🟡 LARGE_ODDS_DRIFT×1 (24h)
- 🔴 alert_manager dispatch 失敗確定 1件（手動確認必要）

---

## 🔧 AI デバッグキュー（このClaudeが対処）

### 🟡 ANOMALY_SCRAPER_FAILURE_BURST  ×5  [2026-12-02T12:41:36]
- key: `ANOMALY_SCRAPER_FAILURE_BURST|`
- **FIX**: 直近1h でscraper 3-retry 全敗多発。boatrace.jp 側timeout / IP ban / DDoS

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-02T12:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 7 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_SCAN_FINAL_RATIO  ×10  [2026-12-02T12:29:11]
- key: `ANOMALY_SCAN_FINAL_RATIO|`
- **FIX**: scan→final成立率が7日baselineから2σ逸脱。scan/final window設定・odds取得タイミング

### 🔴 STRATEGY_CI_FAIL  ×19  [2026-12-02T12:07:01]
- key: `STRATEGY_CI_FAIL|`
- **FIX**: grid戦略のOOS CI下限<1.0→論文基準で赤字リスク。strategies.json確認

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-02T12:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 5 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-02T11:30:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 6 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_BET_VOLUME_DROP  ×26  [2026-12-02T10:00:06]
- key: `ANOMALY_BET_VOLUME_DROP|`
- **FIX**: 本日のbet数が7日baselineから2σ低下。戦略filter/ scan fix/run_cycle停止を疑え

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-02T06:00:11]
- key: `INSUFFICIENT_SAMPLE|S02_TETSUBAN: n=41<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-02T06:00:11]
- key: `CALIBRATION_LIVE|decile 0.30-0.40: n=18 pred=0.3177 actual=0.1111 gap=+0.2066`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### 🟡 ORPHAN_SCAN  ×1  [2026-12-02T06:00:11]
- key: `ORPHAN_SCAN|294 件の scan に final/retreat 追従無し`
- **FIX**: scan 後 final も retreat も無い→当該レースの final 窓が短すぎ/fetch 失敗

### ℹ️ DRIFT_BUCKET  ×1  [2026-12-02T06:00:11]
- key: `DRIFT_BUCKET|drift -10%〜+10%: n=32 hit%=43.8% ROI=1.19 (コスト 6,900/回収 8,230)`
- **FIX**: ドリフト帯別 ROI 分析の情報。対策検討の材料

### ℹ️ ROI_STAT  ×1  [2026-12-02T06:00:11]
- key: `ROI_STAT|S00: n=42 hit%=16.7% hit_CI[Bonf]=[6.0,38.3]% ROI=0.43 ROI_boot95=[0.15,0.81]`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-02T06:00:11]
- key: `ROI_STAT|S01_NAKAANA1: n=85 hit%=35.3% hit_CI[Bonf]=[22.3,50.9]% ROI=0.92 ROI_boot95=[0.6`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-02T06:00:11]
- key: `INSUFFICIENT_SAMPLE|S01_NAKAANA1: n=85<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ ROI_STAT  ×1  [2026-12-02T06:00:11]
- key: `ROI_STAT|S02_TETSUBAN: n=41 hit%=41.5% hit_CI[Bonf]=[22.6,63.2]% ROI=0.90 ROI_boot95=[0.5`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-02T06:00:11]
- key: `CALIBRATION_LIVE|bt=win: n=168 pred=0.4788 actual=0.3214 error=+0.1574 (+33%) brier=0.2335 [OVERC`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-02T06:00:11]
- key: `CALIBRATION_LIVE|S00(win): n=42 pred=0.4142 hit=0.1667 cal_err=+0.2476 brier=0.1979 BSS=-0.42 ROI`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-02T06:00:11]
- key: `CALIBRATION_LIVE|S01_NAKAANA1(win): n=85 pred=0.4786 hit=0.3529 cal_err=+0.1256 brier=0.2327 BSS=`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-02T06:00:11]
- key: `CALIBRATION_LIVE|S02_TETSUBAN(win): n=41 pred=0.5456 hit=0.4146 cal_err=+0.1310 brier=0.2714 BSS=`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-02T06:00:11]
- key: `CALIBRATION_LIVE|decile 0.40-0.50: n=45 pred=0.4404 actual=0.3556 gap=+0.0848`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用


以下、詳細セクション（通常読み飛ばし可）

## 環境・コード状態
- git_sha: `<error: Command '['git', '-C', '/opt/boa` dirty=True
- config.json md5: `eb532e851a30cd2f7e69bdf0dfca3f2b`
- strategies.json md5: `06b22dd935785e7947bf9c0f170b69a3`
- numpy=2.4.4 lightgbm=4.6.0 scipy=1.17.1
- **calibration_applied**: True ← predictor.py が校正を呼んでるか
- DB: 19.1MB / last modified 2026-12-02T12:48:34.163284+09:00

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

2026-12-02 12:47:22,587 [INFO] scraper: odds2f: 15/15 parsed
2026-12-02 12:47:32,707 [INFO] scraper: odds_win: 4/6 parsed
2026-12-02 12:47:32,707 [INFO] scraper: fetch_race 14/10: boats=6 odds=189/191
2026-12-02 12:47:32,710 [INFO] predictor: CALIBRATION_MODE=on
2026-12-02 12:47:32,711 [INFO] predictor: combos: {'win': 4, '2t': 30, '3t': 120}
2026-12-02 12:47:32,715 [INFO] run_cycle: fetched 14/10 [scan]: 154 combos
2026-12-02 12:47:32,816 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-02 12:48:04,012 [INFO] run_cycle: === run_cycle 12:48:04 ===
2026-12-02 12:48:04,012 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-02 12:48:04,012 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-02 12:48:04,047 [INFO] predictor: Models loaded OK
2026-12-02 12:48:24,350 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/beforeinfo?rno=6&jcd=11&hd=20261202: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-02 12:48:33,479 [WARNING] scraper: beforeinfo parse failed: jcd=11 rno=6
2026-12-02 12:48:33,479 [WARNING] run_cycle: fetch None: 11/6
2026-12-02 12:48:33,590 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-02 12:49:05,213 [INFO] run_cycle: === run_cycle 12:49:05 ===
2026-12-02 12:49:05,213 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-02 12:49:05,213 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-02 12:49:05,252 [INFO] predictor: Models loaded OK
2026-12-02 12:49:25,426 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/beforeinfo?rno=6&jcd=13&hd=20261202: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-02 12:49:44,839 [INFO] scraper: odds3t: 120/120 parsed
2026-12-02 12:49:54,940 [INFO] scraper: odds3f: 20/20 parsed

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
{'final': 13, 'result': 6, 'scan': 15}

## アラート件数 (24h・種類別)
```
  ANOMALY_SCRAPER_FAILURE_BURST: 298
  FINAL_MISSING: 98
  STRATEGY_CI_FAIL: 17
  ANOMALY_SCAN_FINAL_RATIO: 5
  ANOMALY_BET_VOLUME_DROP: 2
  LARGE_ODDS_DRIFT: 1
```

## 戦略別 ROI (7日)
| sid | n | hits | cost | payout | PL | ROI |
|---|---|---|---|---|---|---|
| S00 | 10 | 1 | 3,000 | 810 | -2,190 | 0.27 |
| S01_NAKAANA1 | 25 | 8 | 5,000 | 4,800 | -200 | 0.96 |
| S02_TETSUBAN | 13 | 5 | 2,600 | 1,840 | -760 | 0.708 |

## 直近アラート (24h・新しい順)
```
[12:47:32] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 6, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 486}
[12:45:22] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 6, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 489}
[12:43:59] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 7, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 494}
[12:41:36] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 8, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 485}
[12:41:36] ANOMALY_SCAN_FINAL_RATIO: {"abs_drop": -0.16, "baseline_mean": 0.507, "baseline_stdev": 0.06, "kind": "ANOMALY_SCAN_FINAL_RATIO", "today_ratio": 0.667, "today_scan_count": 3, "z_score": 2.65}
[12:37:25] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 7, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 495}
[12:33:48] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 7, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 492}
[12:31:35] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 6, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 483}
[12:29:11] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 7, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 485}
[12:29:11] ANOMALY_SCAN_FINAL_RATIO: {"abs_drop": 0.174, "baseline_mean": 0.507, "baseline_stdev": 0.06, "kind": "ANOMALY_SCAN_FINAL_RATIO", "today_ratio": 0.333, "today_scan_count": 3, "z_score": -2.89}
```

## 本日残レース: 80件

## 本日nidレジャー（ID単位完遂突合せ）
- race_schedule: 120件 登録 / 40件 締切済
- 通知発射: scan=3 nid / final=3 nid / result=1 nid
- predictions: 1 / うち結果DB記録済: 1
- ✅ 結果DBあるが通知未発射: 0件 `tools/backfill_result_notifications.py` で救済可
- 🔴 scan後final無しのまま締切: 1件（FINAL_MISSING の温床）

## 直近送信失敗 (24h)
```
```

## 最新 predictions サンプル (計算spot-check用)
| sid | race | bt | combo | p | odds | ev | bet | at |
|---|---|---|---|---|---|---|---|---|
| S02_TETSUBAN | 052R | win | 1 | 0.4989 | 2.0 | 1.00 | 200 | scan=- drift=- | 10:56:25 |
| S01_NAKAANA1 | 194R | win | 1 | 0.5334 | 3.3 | 1.76 | 200 | scan=3.2 drift=+3.1% | 19:01:37 |
| S00 | 208R | win | 1 | 0.5735 | 4.2 | 2.41 | 300 | scan=4.8 drift=-12.5% | 18:20:26 |
| S02_TETSUBAN | 1110R | win | 1 | 0.5990 | 2.0 | 1.20 | 200 | scan=- drift=- | 14:58:46 |
| S02_TETSUBAN | 0310R | win | 1 | 0.5695 | 2.5 | 1.42 | 200 | scan=2.0 drift=+25.0% | 14:57:12 |
| S01_NAKAANA1 | 117R | win | 1 | 0.5174 | 3.5 | 1.81 | 200 | scan=- drift=- | 13:26:22 |
| S00 | 145R | win | 1 | 0.5476 | 23.5 | 12.87 | 300 | scan=6.3 drift=+273.0% | 10:20:45 |
| S01_NAKAANA1 | 196R | win | 1 | 0.4111 | 3.6 | 1.48 | 200 | scan=- drift=- | 19:54:01 |
| S01_NAKAANA1 | 029R | win | 1 | 0.4111 | 4.5 | 1.85 | 200 | scan=3.5 drift=+28.6% | 14:21:52 |
| S01_NAKAANA1 | 134R | win | 1 | 0.4111 | 3.1 | 1.27 | 200 | scan=- drift=- | 11:59:03 |

## オッズドリフト統計 (7日)

| bt | n | avg | min | max | down10 | collapse(≤-30%) | any_large(≥10%) |
|---|---|---|---|---|---|---|---|
| win | 24 | +19.0% | -38.1% | +273.0% | 5 | 2 | 17 |

## 校正テーブル合格状況

- total: 27 グループ
- passed: 19
- failed: 8 — `2f|4, 2f|5, 3f|2, 3f|3, 3f|4, 3t|1, 3t|4, 3t|5`
- 主力グループ状態: ✅ (全12グループ合格)

## SRE Golden Signals (24h)

| Signal | Value |
|---|---|
| **Latency** (scan→final avg) | 497.2s |
| **Latency** (scan→final max) | 654.3s |
| **Traffic** (notifications 24h) | 34 |
| **Errors** (send fail rate) | ✅ 0.0% |
| **Saturation** (S02_TETSUBAN) | 200円 used |

## 信ぴょう性メトリクス（予測精度の証拠）

### bt別: 予測確率 vs 実的中率
| bt | n | 予測avg | 実的中率 | 校正誤差 | 過信度 | Brier |
|---|---|---|---|---|---|---|
| win | 168 | 0.4794 | 0.3214 | +0.1579 | 🟡+33% | 0.2339 |

### 戦略別: 校正精度 + Brier Skill Score
| sid | bt | n | pred | actual | Brier | BSS | ROI |
|---|---|---|---|---|---|---|---|
| S00 | win | 42 | 0.4142 | 0.1667 | 0.1979 | 🔴-0.42 | 0.431 |
| S01_NAKAANA1 | win | 84 | 0.4794 | 0.3571 | 0.2335 | 🔴-0.02 | 0.933 |
| S02_TETSUBAN | win | 42 | 0.5445 | 0.4048 | 0.2709 | 🔴-0.12 | 0.883 |

### 確率デシル別: 校正カーブ
| 確率帯 | n | 予測avg | 実的中率 | gap |
|---|---|---|---|---|
| 0.30-0.50 | 63 | 0.4067 | 0.2857 | 🔴+0.1210 |
| 0.50+ | 100 | 0.5449 | 0.3600 | 🔴+0.1849 |

## Settlement Ratio データ品質

- 学習済み: 4バンド / fallback: 13バンド
| bt | odds帯 | source | n | ratio |
|---|---|---|---|---|
| win | <3.0 | ✅learned | 214 | 0.818 |
| win | <5.0 | ✅learned | 392 | 0.739 |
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
_auto-generated by claude_snapshot.py at 2026-12-02T12:50:01.825463+09:00_