# ClaudeDebug スナップショット

## 🔴 現状: RED

**生成**: 2026-12-11T15:20:01.473204+09:00

### 次に取るべきアクション
> RED最優先: PSI_DRIFT_DETECTED×22 (24h) → ログ/DB確認

### 検出された問題
- 🟡 FINAL_MISSING×164 (24h)
- 🔴 PSI_DRIFT_DETECTED×22 (24h)
- 🔴 STRATEGY_CI_FAIL×16 (24h)
- 🟡 LARGE_ODDS_DRIFT×1 (24h)
- 🔴 alert_manager dispatch 失敗確定 1件（手動確認必要）

---

## 🔧 AI デバッグキュー（このClaudeが対処）

### 🟡 ANOMALY_SCRAPER_FAILURE_BURST  ×8  [2026-12-11T14:55:52]
- key: `ANOMALY_SCRAPER_FAILURE_BURST|`
- **FIX**: 直近1h でscraper 3-retry 全敗多発。boatrace.jp 側timeout / IP ban / DDoS

### 🟡 ANOMALY_BET_VOLUME_SPIKE  ×10  [2026-12-11T14:49:44]
- key: `ANOMALY_BET_VOLUME_SPIKE|`
- **FIX**: 本日のbet数が2σ急増。filter logic緩み・戦略追加・race_schedule異常

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-11T14:30:06]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 11 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🔴 PSI_DRIFT_DETECTED  ×19  [2026-12-11T14:18:32]
- key: `PSI_DRIFT_DETECTED|`
- **FIX**: ml_prob 分布の PSI>0.25→モデル入力の分布シフト。校正テーブル再生成 or モデル再学習を検討

### 🔴 STRATEGY_CI_FAIL  ×19  [2026-12-11T14:18:32]
- key: `STRATEGY_CI_FAIL|`
- **FIX**: grid戦略のOOS CI下限<1.0→論文基準で赤字リスク。strategies.json確認

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-11T14:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 10 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-11T13:30:06]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 6 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🔴 ANOMALY_ML_PROB_SHIFT  ×13  [2026-12-11T13:24:23]
- key: `ANOMALY_ML_PROB_SHIFT|`
- **FIX**: predictions.ml_prob 分布が2σシフト。model drift / CAL_MODE 変更 / 計算バグ

### 🟡 ANOMALY_SCAN_FINAL_RATIO  ×2  [2026-12-11T13:06:13]
- key: `ANOMALY_SCAN_FINAL_RATIO|`
- **FIX**: scan→final成立率が7日baselineから2σ逸脱。scan/final window設定・odds取得タイミング

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-11T13:00:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 7 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_BET_VOLUME_DROP  ×6  [2026-12-11T12:07:26]
- key: `ANOMALY_BET_VOLUME_DROP|`
- **FIX**: 本日のbet数が7日baselineから2σ低下。戦略filter/ scan fix/run_cycle停止を疑え

### 🟡 KS_ODDS_DRIFT  ×6  [2026-12-11T11:55:01]
- key: `KS_ODDS_DRIFT|`
- **FIX**: オッズ分布の KS 検定 p<0.01→市場構造変化の可能性。settlement_ratio の fallback 値を再検証

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-11T11:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 8 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-11T09:00:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 4 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-11T06:00:15]
- key: `INSUFFICIENT_SAMPLE|S01_NAKAANA1: n=80<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-11T06:00:15]
- key: `INSUFFICIENT_SAMPLE|S02_TETSUBAN: n=43<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-11T06:00:15]
- key: `CALIBRATION_LIVE|decile 0.30-0.40: n=16 pred=0.3177 actual=0.1250 gap=+0.1927`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-11T06:00:15]
- key: `ROI_STAT|S00: n=42 hit%=19.0% hit_CI[Bonf]=[7.4,41.0]% ROI=0.47 ROI_boot95=[0.19,0.84]`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-11T06:00:15]
- key: `CALIBRATION_LIVE|S00(win): n=42 pred=0.4531 hit=0.1905 cal_err=+0.2627 brier=0.2211 BSS=-0.43 ROI`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-11T06:00:15]
- key: `ROI_STAT|S01_NAKAANA1: n=80 hit%=31.2% hit_CI[Bonf]=[18.7,47.4]% ROI=0.76 ROI_boot95=[0.4`
- **FIX**: 統計サマリ情報。判定ではなく参照用


以下、詳細セクション（通常読み飛ばし可）

## 環境・コード状態
- git_sha: `<error: Command '['git', '-C', '/opt/boa` dirty=True
- config.json md5: `eb532e851a30cd2f7e69bdf0dfca3f2b`
- strategies.json md5: `06b22dd935785e7947bf9c0f170b69a3`
- numpy=2.4.4 lightgbm=4.6.0 scipy=1.17.1
- **calibration_applied**: True ← predictor.py が校正を呼んでるか
- DB: 19.57MB / last modified 2026-12-11T15:18:38.723719+09:00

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
ace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-11 15:18:15,715 [INFO] scraper: odds3f: 20/20 parsed
2026-12-11 15:18:24,822 [INFO] scraper: odds2t: 30/30 parsed
2026-12-11 15:18:24,824 [INFO] scraper: odds2f: 15/15 parsed
2026-12-11 15:18:33,947 [INFO] scraper: odds_win: 4/6 parsed
2026-12-11 15:18:33,947 [INFO] scraper: fetch_race 19/1: boats=6 odds=189/191
2026-12-11 15:18:33,950 [INFO] predictor: CALIBRATION_MODE=on
2026-12-11 15:18:33,951 [INFO] predictor: combos: {'win': 4, '2t': 30, '3t': 120}
2026-12-11 15:18:33,954 [INFO] run_cycle: fetched 19/1 [final]: 154 combos
2026-12-11 15:18:36,834 [INFO] race_id: notif: nid=2026121119011519 sid=S01_NAKAANA1 phase=final rank=
2026-12-11 15:18:37,316 [INFO] notifier: Discord notify OK (status=204)
2026-12-11 15:18:38,681 [INFO] notifier: Discord notify OK (status=204)
2026-12-11 15:18:38,724 [INFO] run_cycle: RETREAT S01_NAKAANA1 下関1R
2026-12-11 15:19:07,336 [INFO] scraper: odds3t: 120/120 parsed
2026-12-11 15:19:18,348 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/odds3f?rno=11&jcd=02&hd=20261211: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-11 15:19:27,582 [INFO] scraper: odds3f: 20/20 parsed
2026-12-11 15:19:36,704 [INFO] scraper: odds2t: 30/30 parsed
2026-12-11 15:19:36,705 [INFO] scraper: odds2f: 15/15 parsed
2026-12-11 15:19:45,791 [INFO] scraper: odds_win: 6/6 parsed
2026-12-11 15:19:45,791 [INFO] scraper: fetch_race 02/11: boats=6 odds=191/191
2026-12-11 15:19:45,794 [INFO] predictor: CALIBRATION_MODE=on
2026-12-11 15:19:45,794 [INFO] predictor: combos: {'win': 6, '2t': 30, '3t': 120}
2026-12-11 15:19:45,797 [INFO] run_cycle: fetched 02/11 [scan]: 156 combos
2026-12-11 15:19:56,929 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/racelist?rno=11&jcd=11&hd=20261211: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s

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
    "c": 41
  },
  {
    "target": "primary",
    "ok": 1,
    "c": 41
  }
]
```

## Phase別通知記録 (24h)
{'final': 13, 'result': 7, 'scan': 21}

## アラート件数 (24h・種類別)
```
  ANOMALY_SCRAPER_FAILURE_BURST: 220
  FINAL_MISSING: 164
  PSI_DRIFT_DETECTED: 22
  STRATEGY_CI_FAIL: 16
  ANOMALY_SCAN_FINAL_RATIO: 8
  ANOMALY_BET_VOLUME_SPIKE: 4
  ANOMALY_BET_VOLUME_DROP: 3
  KS_ODDS_DRIFT: 3
  ANOMALY_ML_PROB_SHIFT: 2
  LARGE_ODDS_DRIFT: 1
```

## 戦略別 ROI (7日)
| sid | n | hits | cost | payout | PL | ROI |
|---|---|---|---|---|---|---|
| S00 | 7 | 2 | 2,100 | 1,080 | -1,020 | 0.514 |
| S01_NAKAANA1 | 18 | 5 | 3,600 | 1,680 | -1,920 | 0.467 |
| S02_TETSUBAN | 13 | 9 | 2,600 | 2,620 | +20 | 1.008 |

## 直近アラート (24h・新しい順)
```
[15:16:33] FINAL_MISSING: {"deadline": "2026-12-11T11:35:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121109031135", "sid": "S00"}
[15:16:33] FINAL_MISSING: {"deadline": "2026-12-11T13:44:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121105081344", "sid": "S00"}
[15:16:33] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 7, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 507}
[15:06:25] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 7, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 506}
[15:04:46] FINAL_MISSING: {"deadline": "2026-12-11T10:24:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121111011024", "sid": "S00"}
[15:04:46] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 8, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 496}
[15:01:01] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 10, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 504}
[15:01:01] ANOMALY_BET_VOLUME_SPIKE: {"baseline_mean": 3.6, "baseline_n_days": 7, "baseline_stdev": 1.0, "hour": 15, "kind": "ANOMALY_BET_VOLUME_SPIKE", "today_so_far": 6, "z_score": 2.49}
[14:58:03] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 10, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 506}
[14:57:13] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 10, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 511}
```

## 本日残レース: 46件

## 本日nidレジャー（ID単位完遂突合せ）
- race_schedule: 156件 登録 / 110件 締切済
- 通知発射: scan=14 nid / final=8 nid / result=5 nid
- predictions: 6 / うち結果DB記録済: 6
- ✅ 結果DBあるが通知未発射: 0件 `tools/backfill_result_notifications.py` で救済可
- 🔴 scan後final無しのまま締切: 10件（FINAL_MISSING の温床）

## 直近送信失敗 (24h)
```
```

## 最新 predictions サンプル (計算spot-check用)
| sid | race | bt | combo | p | odds | ev | bet | at |
|---|---|---|---|---|---|---|---|---|
| S02_TETSUBAN | 2112R | win | 1 | 0.5174 | 2.6 | 1.35 | 200 | scan=- drift=- | 14:20:25 |
| S01_NAKAANA1 | 098R | win | 1 | 0.5735 | 3.4 | 1.95 | 200 | scan=- drift=- | 13:47:49 |
| S01_NAKAANA1 | 097R | win | 1 | 0.4989 | 4.2 | 2.10 | 200 | scan=- drift=- | 13:21:43 |
| S00 | 097R | win | 1 | 0.4989 | 4.2 | 2.10 | 300 | scan=5.6 drift=-25.0% | 13:21:40 |
| S01_NAKAANA1 | 177R | win | 1 | 0.3177 | 4.5 | 1.43 | 200 | scan=- drift=- | 13:09:26 |
| S00 | 219R | win | 1 | 0.1760 | 5.8 | 1.02 | 300 | scan=5.8 drift=+0.0% | 12:35:13 |
| S02_TETSUBAN | 2012R | win | 1 | 0.5476 | 2.9 | 1.59 | 200 | scan=2.3 drift=+26.1% | 20:30:01 |
| S01_NAKAANA1 | 1710R | win | 1 | 0.5476 | 3.5 | 1.92 | 200 | scan=3.0 drift=+16.7% | 14:30:25 |
| S01_NAKAANA1 | 173R | win | 1 | 0.5476 | 3.0 | 1.64 | 200 | scan=- drift=- | 11:21:26 |
| S01_NAKAANA1 | 162R | win | 1 | 0.5891 | 3.0 | 1.77 | 200 | scan=- drift=- | 11:09:44 |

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
| **Latency** (scan→final avg) | 415.7s |
| **Latency** (scan→final max) | 683.2s |
| **Traffic** (notifications 24h) | 41 |
| **Errors** (send fail rate) | ✅ 0.0% |
| **Saturation** (S00) | 600円 used |
| **Saturation** (S01_NAKAANA1) | 600円 used |
| **Saturation** (S02_TETSUBAN) | 200円 used |

## 信ぴょう性メトリクス（予測精度の証拠）

### bt別: 予測確率 vs 実的中率
| bt | n | 予測avg | 実的中率 | 校正誤差 | 過信度 | Brier |
|---|---|---|---|---|---|---|
| win | 169 | 0.4885 | 0.3195 | +0.1690 | 🟡+35% | 0.2349 |

### 戦略別: 校正精度 + Brier Skill Score
| sid | bt | n | pred | actual | Brier | BSS | ROI |
|---|---|---|---|---|---|---|---|
| S00 | win | 44 | 0.4479 | 0.1818 | 0.2174 | 🔴-0.46 | 0.452 |
| S01_NAKAANA1 | win | 83 | 0.4784 | 0.3012 | 0.2306 | 🔴-0.10 | 0.729 |
| S02_TETSUBAN | win | 42 | 0.5511 | 0.5000 | 0.2617 | 🔴-0.05 | 1.019 |

### 確率デシル別: 校正カーブ
| 確率帯 | n | 予測avg | 実的中率 | gap |
|---|---|---|---|---|
| 0.30-0.50 | 57 | 0.4002 | 0.2281 | 🔴+0.1721 |
| 0.50+ | 108 | 0.5485 | 0.3796 | 🔴+0.1688 |

## Settlement Ratio データ品質

- 学習済み: 4バンド / fallback: 13バンド
| bt | odds帯 | source | n | ratio |
|---|---|---|---|---|
| win | <3.0 | ✅learned | 224 | 0.811 |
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
_auto-generated by claude_snapshot.py at 2026-12-11T15:20:01.473204+09:00_