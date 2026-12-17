# ClaudeDebug スナップショット

## 🔴 現状: RED

**生成**: 2026-12-17T20:20:02.055381+09:00

### 次に取るべきアクション
> RED最優先: PSI_DRIFT_DETECTED×21 (24h) → ログ/DB確認

### 検出された問題
- 🟡 FINAL_MISSING×124 (24h)
- 🔴 PSI_DRIFT_DETECTED×21 (24h)
- 🔴 STRATEGY_CI_FAIL×17 (24h)
- 🟡 LARGE_ODDS_DRIFT×1 (24h)
- 🔴 alert_manager dispatch 失敗確定 1件（手動確認必要）

---

## 🔧 AI デバッグキュー（このClaudeが対処）

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-17T19:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 4 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🔴 PSI_DRIFT_DETECTED  ×44  [2026-12-17T19:24:04]
- key: `PSI_DRIFT_DETECTED|`
- **FIX**: ml_prob 分布の PSI>0.25→モデル入力の分布シフト。校正テーブル再生成 or モデル再学習を検討

### 🔴 STRATEGY_CI_FAIL  ×44  [2026-12-17T19:24:04]
- key: `STRATEGY_CI_FAIL|`
- **FIX**: grid戦略のOOS CI下限<1.0→論文基準で赤字リスク。strategies.json確認

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-17T19:00:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 7 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_SCRAPER_FAILURE_BURST  ×39  [2026-12-17T18:33:04]
- key: `ANOMALY_SCRAPER_FAILURE_BURST|`
- **FIX**: 直近1h でscraper 3-retry 全敗多発。boatrace.jp 側timeout / IP ban / DDoS

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-17T18:30:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 6 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×2  [2026-12-17T17:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 5 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-17T17:00:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 8 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-17T16:00:04]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 9 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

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


以下、詳細セクション（通常読み飛ばし可）

## 環境・コード状態
- git_sha: `<error: Command '['git', '-C', '/opt/boa` dirty=True
- config.json md5: `eb532e851a30cd2f7e69bdf0dfca3f2b`
- strategies.json md5: `06b22dd935785e7947bf9c0f170b69a3`
- numpy=2.4.4 lightgbm=4.6.0 scipy=1.17.1
- **calibration_applied**: True ← predictor.py が校正を呼んでるか
- DB: 19.91MB / last modified 2026-12-17T20:19:04.250342+09:00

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
aper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/odds3t?rno=12&jcd=07&hd=20261217: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-17 20:17:44,376 [WARNING] scraper: fetch error (2/3): https://www.boatrace.jp/owpc/pc/race/odds3t?rno=12&jcd=07&hd=20261217: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 3s
2026-12-17 20:17:56,781 [INFO] scraper: odds3t: 120/120 parsed
2026-12-17 20:18:07,793 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/odds3f?rno=12&jcd=07&hd=20261217: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-17 20:18:16,957 [INFO] scraper: odds3f: 20/20 parsed
2026-12-17 20:18:27,118 [INFO] scraper: odds2t: 30/30 parsed
2026-12-17 20:18:27,119 [INFO] scraper: odds2f: 15/15 parsed
2026-12-17 20:18:38,131 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/oddstf?rno=12&jcd=07&hd=20261217: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-17 20:18:47,301 [INFO] scraper: odds_win: 6/6 parsed
2026-12-17 20:18:47,301 [INFO] scraper: fetch_race 07/12: boats=6 odds=191/191
2026-12-17 20:18:47,304 [INFO] predictor: CALIBRATION_MODE=on
2026-12-17 20:18:47,304 [INFO] predictor: combos: {'win': 6, '2t': 30, '3t': 120}
2026-12-17 20:18:47,308 [INFO] run_cycle: fetched 07/12 [scan]: 156 combos
2026-12-17 20:18:47,406 [INFO] run_cycle: run_cycle done: 0 notifications
2026-12-17 20:19:03,661 [INFO] run_cycle: === run_cycle 20:19:03 ===
2026-12-17 20:19:03,661 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-17 20:19:03,661 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000
2026-12-17 20:19:03,693 [INFO] predictor: Models loaded OK
2026-12-17 20:19:03,791 [INFO] run_cycle: run_cycle done: 0 notifications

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
    "c": 30
  },
  {
    "target": "primary",
    "ok": 1,
    "c": 30
  }
]
```

## Phase別通知記録 (24h)
{'final': 8, 'result': 3, 'scan': 19}

## アラート件数 (24h・種類別)
```
  ANOMALY_SCRAPER_FAILURE_BURST: 208
  FINAL_MISSING: 124
  PSI_DRIFT_DETECTED: 21
  STRATEGY_CI_FAIL: 17
  ANOMALY_SCAN_FINAL_RATIO: 2
  ANOMALY_BET_VOLUME_DROP: 1
  LARGE_ODDS_DRIFT: 1
```

## 戦略別 ROI (7日)
| sid | n | hits | cost | payout | PL | ROI |
|---|---|---|---|---|---|---|
| S00 | 12 | 2 | 3,600 | 1,050 | -2,550 | 0.292 |
| S01_NAKAANA1 | 15 | 1 | 3,000 | 280 | -2,720 | 0.093 |
| S02_TETSUBAN | 8 | 8 | 1,600 | 2,680 | +1,080 | 1.675 |

## 直近アラート (24h・新しい順)
```
[20:19:03] FINAL_MISSING: {"deadline": "2026-12-17T13:30:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121717081330", "sid": "S01_NAKAANA1"}
[20:19:03] FINAL_MISSING: {"deadline": "2026-12-17T10:23:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121705011023", "sid": "S02_TETSUBAN"}
[20:05:03] PSI_DRIFT_DETECTED: {"bt": "win", "kind": "PSI_DRIFT_DETECTED", "n_baseline": 123, "n_recent": 35, "psi": 0.618}
[20:05:03] FINAL_MISSING: {"deadline": "2026-12-17T11:21:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121714071121", "sid": "S01_NAKAANA1"}
[19:54:40] FINAL_MISSING: {"deadline": "2026-12-17T11:09:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121710061109", "sid": "S01_NAKAANA1"}
[19:54:40] FINAL_MISSING: {"deadline": "2026-12-17T11:09:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121710061109", "sid": "S00"}
[19:40:12] FINAL_MISSING: {"deadline": "2026-12-17T12:03:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121717051203", "sid": "S00"}
[19:40:12] FINAL_MISSING: {"deadline": "2026-12-17T09:53:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121714040953", "sid": "S00"}
[19:40:12] FINAL_MISSING: {"deadline": "2026-12-17T16:06:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121707031606", "sid": "S00"}
[19:34:03] FINAL_MISSING: {"deadline": "2026-12-17T10:50:00+09:00", "kind": "FINAL_MISSING", "nid": "2026121714061050", "sid": "S01_NAKAANA1"}
```

## 本日残レース: 3件

## 本日nidレジャー（ID単位完遂突合せ）
- race_schedule: 144件 登録 / 141件 締切済
- 通知発射: scan=17 nid / final=8 nid / result=3 nid
- predictions: 3 / うち結果DB記録済: 3
- ✅ 結果DBあるが通知未発射: 0件 `tools/backfill_result_notifications.py` で救済可
- 🔴 scan後final無しのまま締切: 11件（FINAL_MISSING の温床）

## 直近送信失敗 (24h)
```
```

## 最新 predictions サンプル (計算spot-check用)
| sid | race | bt | combo | p | odds | ev | bet | at |
|---|---|---|---|---|---|---|---|---|
| S01_NAKAANA1 | 155R | win | 1 | 0.5476 | 4.6 | 2.52 | 200 | scan=3.9 drift=+17.9% | 17:01:39 |
| S02_TETSUBAN | 0310R | win | 1 | 0.5998 | 2.1 | 1.26 | 200 | scan=2.0 drift=+5.0% | 14:58:44 |
| S01_NAKAANA1 | 105R | win | 1 | 0.4111 | 3.3 | 1.36 | 200 | scan=4.1 drift=-19.5% | 10:36:11 |
| S01_NAKAANA1 | 128R | win | 1 | 0.4111 | 3.5 | 1.44 | 200 | scan=3.3 drift=+6.1% | 18:04:38 |
| S01_NAKAANA1 | 226R | win | 1 | 0.5123 | 3.2 | 1.64 | 200 | scan=- drift=- | 13:13:59 |
| S00 | 175R | win | 1 | 0.4989 | 6.0 | 2.99 | 300 | scan=4.1 drift=+46.3% | 12:01:26 |
| S00 | 032R | win | 1 | 0.1957 | 6.7 | 1.31 | 300 | scan=- drift=- | 11:24:23 |
| S00 | 106R | win | 1 | 0.2082 | 12.0 | 2.50 | 300 | scan=11.6 drift=+3.4% | 11:07:25 |
| S00 | 172R | win | 1 | 0.5123 | 9.0 | 4.61 | 300 | scan=6.7 drift=+34.3% | 10:40:11 |
| S01_NAKAANA1 | 155R | win | 1 | 0.4111 | 4.2 | 1.73 | 200 | scan=4.5 drift=-6.7% | 16:59:13 |

## オッズドリフト統計 (7日)

| bt | n | avg | min | max | down10 | collapse(≤-30%) | any_large(≥10%) |
|---|---|---|---|---|---|---|---|
| win | 21 | +7.8% | -26.1% | +115.6% | 5 | 0 | 11 |

## 校正テーブル合格状況

- total: 27 グループ
- passed: 19
- failed: 8 — `2f|4, 2f|5, 3f|2, 3f|3, 3f|4, 3t|1, 3t|4, 3t|5`
- 主力グループ状態: ✅ (全12グループ合格)

## SRE Golden Signals (24h)

| Signal | Value |
|---|---|
| **Latency** (scan→final avg) | 385.6s |
| **Latency** (scan→final max) | 514.9s |
| **Traffic** (notifications 24h) | 30 |
| **Errors** (send fail rate) | ✅ 0.0% |
| **Saturation** (S01_NAKAANA1) | 400円 used |
| **Saturation** (S02_TETSUBAN) | 200円 used |

## 信ぴょう性メトリクス（予測精度の証拠）

### bt別: 予測確率 vs 実的中率
| bt | n | 予測avg | 実的中率 | 校正誤差 | 過信度 | Brier |
|---|---|---|---|---|---|---|
| win | 158 | 0.4861 | 0.3354 | +0.1507 | 🟡+31% | 0.2289 |

### 戦略別: 校正精度 + Brier Skill Score
| sid | bt | n | pred | actual | Brier | BSS | ROI |
|---|---|---|---|---|---|---|---|
| S00 | win | 40 | 0.4422 | 0.1750 | 0.2032 | 🔴-0.41 | 0.36 |
| S01_NAKAANA1 | win | 79 | 0.4773 | 0.2911 | 0.2294 | 🔴-0.11 | 0.659 |
| S02_TETSUBAN | win | 39 | 0.5488 | 0.5897 | 0.2544 | 🔴-0.05 | 1.123 |

### 確率デシル別: 校正カーブ
| 確率帯 | n | 予測avg | 実的中率 | gap |
|---|---|---|---|---|
| 0.30-0.50 | 52 | 0.4082 | 0.2115 | 🔴+0.1967 |
| 0.50+ | 100 | 0.5483 | 0.4200 | 🔴+0.1283 |

## Settlement Ratio データ品質

- 学習済み: 4バンド / fallback: 13バンド
| bt | odds帯 | source | n | ratio |
|---|---|---|---|---|
| win | <3.0 | ✅learned | 230 | 0.807 |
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
_auto-generated by claude_snapshot.py at 2026-12-17T20:20:02.055381+09:00_