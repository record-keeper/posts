# ClaudeDebug スナップショット

## 🔴 現状: RED

**生成**: 2026-12-18T20:30:01.667696+09:00

### 次に取るべきアクション
> RED最優先: PSI_DRIFT_DETECTED×23 (24h) → ログ/DB確認

### 検出された問題
- 🟡 FINAL_MISSING×103 (24h)
- 🔴 PSI_DRIFT_DETECTED×23 (24h)
- 🔴 STRATEGY_CI_FAIL×16 (24h)
- 🔴 alert_manager dispatch 失敗確定 1件（手動確認必要）

---

## 🔧 AI デバッグキュー（このClaudeが対処）

### 🟡 ANOMALY_SCRAPER_FAILURE_BURST  ×1  [2026-12-18T20:03:04]
- key: `ANOMALY_SCRAPER_FAILURE_BURST|`
- **FIX**: 直近1h でscraper 3-retry 全敗多発。boatrace.jp 側timeout / IP ban / DDoS

### 🔴 PSI_DRIFT_DETECTED  ×46  [2026-12-18T19:26:24]
- key: `PSI_DRIFT_DETECTED|`
- **FIX**: ml_prob 分布の PSI>0.25→モデル入力の分布シフト。校正テーブル再生成 or モデル再学習を検討

### 🔴 STRATEGY_CI_FAIL  ×46  [2026-12-18T19:26:24]
- key: `STRATEGY_CI_FAIL|`
- **FIX**: grid戦略のOOS CI下限<1.0→論文基準で赤字リスク。strategies.json確認

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-18T17:00:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 5 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-18T16:00:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 10 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-18T15:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 7 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-18T14:30:04]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 8 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-18T14:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 6 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-18T13:30:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 4 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-18T12:00:04]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 9 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_SCAN_FINAL_RATIO  ×3  [2026-12-18T11:14:13]
- key: `ANOMALY_SCAN_FINAL_RATIO|`
- **FIX**: scan→final成立率が7日baselineから2σ逸脱。scan/final window設定・odds取得タイミング

### 🟡 ANOMALY_BET_VOLUME_DROP  ×15  [2026-12-18T10:00:11]
- key: `ANOMALY_BET_VOLUME_DROP|`
- **FIX**: 本日のbet数が7日baselineから2σ低下。戦略filter/ scan fix/run_cycle停止を疑え

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-18T06:00:10]
- key: `INSUFFICIENT_SAMPLE|S02_TETSUBAN: n=39<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-18T06:00:10]
- key: `INSUFFICIENT_SAMPLE|S01_NAKAANA1: n=79<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-18T06:00:10]
- key: `CALIBRATION_LIVE|decile 0.30-0.40: n=11 pred=0.3177 actual=0.0909 gap=+0.2268`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-18T06:00:10]
- key: `ROI_STAT|S00: n=40 hit%=17.5% hit_CI[Bonf]=[6.4,39.8]% ROI=0.36 ROI_boot95=[0.13,0.62]`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-18T06:00:10]
- key: `ROI_STAT|S01_NAKAANA1: n=79 hit%=29.1% hit_CI[Bonf]=[16.9,45.3]% ROI=0.66 ROI_boot95=[0.4`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-18T06:00:10]
- key: `ROI_STAT|S02_TETSUBAN: n=39 hit%=59.0% hit_CI[Bonf]=[36.7,78.1]% ROI=1.12 ROI_boot95=[0.7`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### 🟡 ORPHAN_SCAN  ×1  [2026-12-18T06:00:10]
- key: `ORPHAN_SCAN|306 件の scan に final/retreat 追従無し`
- **FIX**: scan 後 final も retreat も無い→当該レースの final 窓が短すぎ/fetch 失敗

### ℹ️ DRIFT_BUCKET  ×1  [2026-12-18T06:00:10]
- key: `DRIFT_BUCKET|drift -10%〜+10%: n=30 hit%=26.7% ROI=0.65 (コスト 6,600/回収 4,300)`
- **FIX**: ドリフト帯別 ROI 分析の情報。対策検討の材料


以下、詳細セクション（通常読み飛ばし可）

## 環境・コード状態
- git_sha: `<error: Command '['git', '-C', '/opt/boa` dirty=True
- config.json md5: `eb532e851a30cd2f7e69bdf0dfca3f2b`
- strategies.json md5: `06b22dd935785e7947bf9c0f170b69a3`
- numpy=2.4.4 lightgbm=4.6.0 scipy=1.17.1
- **calibration_applied**: True ← predictor.py が校正を呼んでるか
- DB: 19.99MB / last modified 2026-12-18T20:26:03.949294+09:00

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
[INFO] predictor: combos: {'win': 6, '2t': 30, '3t': 120}
2026-12-18 20:28:13,183 [INFO] run_cycle: fetched 07/12 [final]: 156 combos
2026-12-18 20:28:34,489 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/beforeinfo?rno=12&jcd=15&hd=20261218: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-18 20:28:52,841 [INFO] scraper: odds3t: 120/120 parsed
2026-12-18 20:29:03,853 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/odds3f?rno=12&jcd=15&hd=20261218: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-18 20:29:14,975 [WARNING] scraper: fetch error (2/3): https://www.boatrace.jp/owpc/pc/race/odds3f?rno=12&jcd=15&hd=20261218: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 3s
2026-12-18 20:29:28,056 [WARNING] scraper: fetch error (3/3): https://www.boatrace.jp/owpc/pc/race/odds3f?rno=12&jcd=15&hd=20261218: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 9s
2026-12-18 20:29:28,057 [ERROR] scraper: fetch failed after 3 retries: https://www.boatrace.jp/owpc/pc/race/odds3f?rno=12&jcd=15&hd=20261218
2026-12-18 20:29:38,222 [INFO] scraper: odds2t: 30/30 parsed
2026-12-18 20:29:38,224 [INFO] scraper: odds2f: 15/15 parsed
2026-12-18 20:29:47,390 [INFO] scraper: odds_win: 6/6 parsed
2026-12-18 20:29:47,391 [INFO] scraper: fetch_race 15/12: boats=6 odds=171/191
2026-12-18 20:29:47,393 [INFO] predictor: CALIBRATION_MODE=on
2026-12-18 20:29:47,393 [INFO] predictor: combos: {'win': 6, '2t': 30, '3t': 120}
2026-12-18 20:29:47,398 [INFO] run_cycle: fetched 15/12 [scan]: 156 combos
2026-12-18 20:29:58,512 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/racelist?rno=12&jcd=24&hd=20261218: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s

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
    "c": 37
  },
  {
    "target": "primary",
    "ok": 1,
    "c": 37
  }
]
```

## Phase別通知記録 (24h)
{'final': 14, 'result': 4, 'scan': 19}

## アラート件数 (24h・種類別)
```
  ANOMALY_SCRAPER_FAILURE_BURST: 221
  FINAL_MISSING: 103
  PSI_DRIFT_DETECTED: 23
  STRATEGY_CI_FAIL: 16
  ANOMALY_SCAN_FINAL_RATIO: 2
  ANOMALY_BET_VOLUME_DROP: 1
```

## 戦略別 ROI (7日)
| sid | n | hits | cost | payout | PL | ROI |
|---|---|---|---|---|---|---|
| S00 | 12 | 4 | 3,600 | 3,630 | +30 | 1.008 |
| S01_NAKAANA1 | 13 | 1 | 2,600 | 280 | -2,320 | 0.108 |
| S02_TETSUBAN | 6 | 6 | 1,200 | 1,780 | +580 | 1.483 |

## 直近アラート (24h・新しい順)
```
[20:25:12] FINAL_MISSING: {"deadline": "2026-12-18T11:31:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121813031131", "sid": "S01_NAKAANA1"}
[20:14:03] FINAL_MISSING: {"deadline": "2026-12-18T14:37:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121813091437", "sid": "S00"}
[20:05:04] FINAL_MISSING: {"deadline": "2026-12-18T11:21:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121814071121", "sid": "S00"}
[20:05:04] FINAL_MISSING: {"deadline": "2026-12-18T10:23:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121805011023", "sid": "S00"}
[20:03:03] PSI_DRIFT_DETECTED: {"bt": "win", "kind": "PSI_DRIFT_DETECTED", "n_baseline": 128, "n_recent": 31, "psi": 0.573}
[20:03:03] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 3, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 419}
[19:57:07] FINAL_MISSING: {"deadline": "2026-12-18T13:21:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121805071321", "sid": "S02_TETSUBAN"}
[19:52:36] FINAL_MISSING: {"deadline": "2026-12-18T12:05:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121821081205", "sid": "S00"}
[19:52:36] FINAL_MISSING: {"deadline": "2026-12-18T12:07:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121810081207", "sid": "S01_NAKAANA1"}
[19:41:03] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 3, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 406}
```

## 本日残レース: 2件

## 本日nidレジャー（ID単位完遂突合せ）
- race_schedule: 132件 登録 / 130件 締切済
- 通知発射: scan=16 nid / final=11 nid / result=4 nid
- predictions: 4 / うち結果DB記録済: 4
- ✅ 結果DBあるが通知未発射: 0件 `tools/backfill_result_notifications.py` で救済可
- 🔴 scan後final無しのまま締切: 8件（FINAL_MISSING の温床）

## 直近送信失敗 (24h)
```
```

## 最新 predictions サンプル (計算spot-check用)
| sid | race | bt | combo | p | odds | ev | bet | at |
|---|---|---|---|---|---|---|---|---|
| S00 | 073R | win | 1 | 0.0923 | 4.9 | 0.45 | 300 | scan=- drift=- | 16:06:00 |
| S01_NAKAANA1 | 1310R | win | 1 | 0.5053 | 3.4 | 1.72 | 200 | scan=4.6 drift=-26.1% | 15:05:49 |
| S02_TETSUBAN | 216R | win | 1 | 0.5990 | 2.6 | 1.56 | 200 | scan=- drift=- | 11:02:16 |
| S00 | 172R | win | 1 | 0.5123 | 11.2 | 5.74 | 300 | scan=- drift=- | 10:40:25 |
| S01_NAKAANA1 | 155R | win | 1 | 0.5476 | 4.6 | 2.52 | 200 | scan=3.9 drift=+17.9% | 17:01:39 |
| S02_TETSUBAN | 0310R | win | 1 | 0.5998 | 2.1 | 1.26 | 200 | scan=2.0 drift=+5.0% | 14:58:44 |
| S01_NAKAANA1 | 105R | win | 1 | 0.4111 | 3.3 | 1.36 | 200 | scan=4.1 drift=-19.5% | 10:36:11 |
| S01_NAKAANA1 | 128R | win | 1 | 0.4111 | 3.5 | 1.44 | 200 | scan=3.3 drift=+6.1% | 18:04:38 |
| S01_NAKAANA1 | 226R | win | 1 | 0.5123 | 3.2 | 1.64 | 200 | scan=- drift=- | 13:13:59 |
| S00 | 175R | win | 1 | 0.4989 | 6.0 | 2.99 | 300 | scan=4.1 drift=+46.3% | 12:01:26 |

## オッズドリフト統計 (7日)

| bt | n | avg | min | max | down10 | collapse(≤-30%) | any_large(≥10%) |
|---|---|---|---|---|---|---|---|
| win | 19 | +7.2% | -26.1% | +115.6% | 5 | 0 | 10 |

## 校正テーブル合格状況

- total: 27 グループ
- passed: 19
- failed: 8 — `2f|4, 2f|5, 3f|2, 3f|3, 3f|4, 3t|1, 3t|4, 3t|5`
- 主力グループ状態: ✅ (全12グループ合格)

## SRE Golden Signals (24h)

| Signal | Value |
|---|---|
| **Latency** (scan→final avg) | 438.0s |
| **Latency** (scan→final max) | 559.8s |
| **Traffic** (notifications 24h) | 37 |
| **Errors** (send fail rate) | ✅ 0.0% |
| **Saturation** (S00) | 600円 used |
| **Saturation** (S01_NAKAANA1) | 200円 used |
| **Saturation** (S02_TETSUBAN) | 200円 used |

## 信ぴょう性メトリクス（予測精度の証拠）

### bt別: 予測確率 vs 実的中率
| bt | n | 予測avg | 実的中率 | 校正誤差 | 過信度 | Brier |
|---|---|---|---|---|---|---|
| win | 159 | 0.4838 | 0.3459 | +0.1379 | 🟡+28% | 0.2318 |

### 戦略別: 校正精度 + Brier Skill Score
| sid | bt | n | pred | actual | Brier | BSS | ROI |
|---|---|---|---|---|---|---|---|
| S00 | win | 41 | 0.4332 | 0.2195 | 0.2172 | 🔴-0.27 | 0.561 |
| S01_NAKAANA1 | win | 78 | 0.4764 | 0.2821 | 0.2290 | 🔴-0.13 | 0.649 |
| S02_TETSUBAN | win | 40 | 0.5501 | 0.6000 | 0.2521 | 🔴-0.05 | 1.127 |

### 確率デシル別: 校正カーブ
| 確率帯 | n | 予測avg | 実的中率 | gap |
|---|---|---|---|---|
| 0.30-0.50 | 52 | 0.4082 | 0.2115 | 🔴+0.1967 |
| 0.50+ | 100 | 0.5486 | 0.4300 | 🔴+0.1186 |

## Settlement Ratio データ品質

- 学習済み: 4バンド / fallback: 13バンド
| bt | odds帯 | source | n | ratio |
|---|---|---|---|---|
| win | <3.0 | ✅learned | 231 | 0.805 |
| win | <5.0 | ✅learned | 402 | 0.732 |
| win | <10.0 | ✅learned | 161 | 0.449 |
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
_auto-generated by claude_snapshot.py at 2026-12-18T20:30:01.667696+09:00_