# ClaudeDebug スナップショット

## 🔴 現状: RED

**生成**: 2026-12-20T14:40:01.542256+09:00

### 次に取るべきアクション
> RED最優先: PSI_DRIFT_DETECTED×26 (24h) → ログ/DB確認

### 検出された問題
- 🟡 FINAL_MISSING×114 (24h)
- 🔴 PSI_DRIFT_DETECTED×26 (24h)
- 🔴 STRATEGY_CI_FAIL×17 (24h)
- 🟡 LARGE_ODDS_DRIFT×1 (24h)
- 🔴 alert_manager dispatch 失敗確定 1件（手動確認必要）

---

## 🔧 AI デバッグキュー（このClaudeが対処）

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-20T14:30:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 7 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🔴 PSI_DRIFT_DETECTED  ×5  [2026-12-20T14:18:58]
- key: `PSI_DRIFT_DETECTED|`
- **FIX**: ml_prob 分布の PSI>0.25→モデル入力の分布シフト。校正テーブル再生成 or モデル再学習を検討

### 🔴 STRATEGY_CI_FAIL  ×5  [2026-12-20T14:18:58]
- key: `STRATEGY_CI_FAIL|`
- **FIX**: grid戦略のOOS CI下限<1.0→論文基準で赤字リスク。strategies.json確認

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-20T14:00:03]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 8 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 ANOMALY_SCRAPER_FAILURE_BURST  ×9  [2026-12-20T13:59:41]
- key: `ANOMALY_SCRAPER_FAILURE_BURST|`
- **FIX**: 直近1h でscraper 3-retry 全敗多発。boatrace.jp 側timeout / IP ban / DDoS

### 🟡 ANOMALY_SCAN_FINAL_RATIO  ×9  [2026-12-20T13:59:41]
- key: `ANOMALY_SCAN_FINAL_RATIO|`
- **FIX**: scan→final成立率が7日baselineから2σ逸脱。scan/final window設定・odds取得タイミング

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-20T13:30:05]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 4 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-20T11:30:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 6 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### 🟡 CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH  ×1  [2026-12-20T11:00:02]
- key: `CODE_AUDIT_SCRAPER_FAILURE_RATE_HIGH|直近 500 log行 で 3-retry 全敗 5 件 (閾値 3)`
- **FIX**: scraper 3-retry 全敗多発。boatrace.jp timeout or IP ban 疑い

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-20T06:00:08]
- key: `INSUFFICIENT_SAMPLE|S02_TETSUBAN: n=41<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### ℹ️ INSUFFICIENT_SAMPLE  ×1  [2026-12-20T06:00:08]
- key: `INSUFFICIENT_SAMPLE|S01_NAKAANA1: n=76<300 — v17 要件未達、ROI判定保留`
- **FIX**: N<300→運用継続でサンプル蓄積、数週間は判定保留

### 🟡 ORPHAN_SCAN  ×1  [2026-12-20T06:00:08]
- key: `ORPHAN_SCAN|303 件の scan に final/retreat 追従無し`
- **FIX**: scan 後 final も retreat も無い→当該レースの final 窓が短すぎ/fetch 失敗

### ℹ️ ROI_STAT  ×1  [2026-12-20T06:00:08]
- key: `ROI_STAT|S00: n=42 hit%=21.4% hit_CI[Bonf]=[8.8,43.5]% ROI=0.55 ROI_boot95=[0.21,0.93]`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-20T06:00:08]
- key: `ROI_STAT|S01_NAKAANA1: n=76 hit%=28.9% hit_CI[Bonf]=[16.6,45.4]% ROI=0.67 ROI_boot95=[0.4`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ ROI_STAT  ×1  [2026-12-20T06:00:08]
- key: `ROI_STAT|S02_TETSUBAN: n=41 hit%=61.0% hit_CI[Bonf]=[39.0,79.3]% ROI=1.14 ROI_boot95=[0.7`
- **FIX**: 統計サマリ情報。判定ではなく参照用

### ℹ️ DRIFT_BUCKET  ×1  [2026-12-20T06:00:08]
- key: `DRIFT_BUCKET|drift -10%〜+10%: n=27 hit%=25.9% ROI=0.68 (コスト 5,900/回収 4,000)`
- **FIX**: ドリフト帯別 ROI 分析の情報。対策検討の材料

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-20T06:00:08]
- key: `CALIBRATION_LIVE|bt=win: n=159 pred=0.4850 actual=0.3522 error=+0.1328 (+27%) brier=0.2317 [OVERC`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-20T06:00:08]
- key: `CALIBRATION_LIVE|S00(win): n=42 pred=0.4327 hit=0.2143 cal_err=+0.2184 brier=0.2161 BSS=-0.28 ROI`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-20T06:00:08]
- key: `CALIBRATION_LIVE|S01_NAKAANA1(win): n=76 pred=0.4782 hit=0.2895 cal_err=+0.1887 brier=0.2304 BSS=`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用

### ℹ️ CALIBRATION_LIVE  ×1  [2026-12-20T06:00:08]
- key: `CALIBRATION_LIVE|S02_TETSUBAN(win): n=41 pred=0.5510 hit=0.6098 cal_err=-0.0587 brier=0.2501 BSS=`
- **FIX**: bt別の予測確率vs実的中率の定期報告。判定ではなく参照用


以下、詳細セクション（通常読み飛ばし可）

## 環境・コード状態
- git_sha: `<error: Command '['git', '-C', '/opt/boa` dirty=True
- config.json md5: `eb532e851a30cd2f7e69bdf0dfca3f2b`
- strategies.json md5: `06b22dd935785e7947bf9c0f170b69a3`
- numpy=2.4.4 lightgbm=4.6.0 scipy=1.17.1
- **calibration_applied**: True ← predictor.py が校正を呼んでるか
- DB: 20.06MB / last modified 2026-12-20T14:39:47.808741+09:00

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
] scraper: odds_win: 6/6 parsed
2026-12-20 14:39:10,101 [INFO] scraper: fetch_race 11/10: boats=6 odds=187/191
2026-12-20 14:39:10,105 [INFO] predictor: CALIBRATION_MODE=on
2026-12-20 14:39:10,105 [INFO] predictor: combos: {'win': 6, '2t': 29, '3t': 120}
2026-12-20 14:39:10,110 [INFO] run_cycle: fetched 11/10 [scan]: 155 combos
2026-12-20 14:39:10,364 [INFO] race_id: notif: nid=2026122011101445 sid=S01_NAKAANA1 phase=scan rank=B
2026-12-20 14:39:10,820 [INFO] notifier: Discord notify OK (status=204)
2026-12-20 14:39:11,470 [INFO] notifier: Discord notify OK (status=204)
2026-12-20 14:39:11,575 [INFO] run_cycle: SCAN S01_NAKAANA1 びわこ10R B
2026-12-20 14:39:22,706 [WARNING] scraper: fetch error (1/3): https://www.boatrace.jp/owpc/pc/race/racelist?rno=11&jcd=17&hd=20261220: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 1s
2026-12-20 14:39:33,744 [WARNING] scraper: fetch error (2/3): https://www.boatrace.jp/owpc/pc/race/racelist?rno=11&jcd=17&hd=20261220: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 3s
2026-12-20 14:39:46,777 [WARNING] scraper: fetch error (3/3): https://www.boatrace.jp/owpc/pc/race/racelist?rno=11&jcd=17&hd=20261220: HTTPSConnectionPool(host='www.boatrace.jp', port=443): Read timed out. (read timeout=10), retry in 9s
2026-12-20 14:39:46,777 [ERROR] scraper: fetch failed after 3 retries: https://www.boatrace.jp/owpc/pc/race/racelist?rno=11&jcd=17&hd=20261220
2026-12-20 14:39:46,778 [ERROR] scraper: racelist fetch failed: jcd=17 rno=11
2026-12-20 14:39:46,778 [WARNING] run_cycle: fetch None: 17/11
2026-12-20 14:39:46,778 [INFO] run_cycle: run_cycle done: 1 notifications
2026-12-20 14:40:05,491 [INFO] run_cycle: === run_cycle 14:40:05 ===
2026-12-20 14:40:05,491 [INFO] run_cycle: bet_amount_by_trust={'S': 300, 'A': 200, 'B': 100} default=100
2026-12-20 14:40:05,491 [INFO] run_cycle: daily_limit_by_trust={'S': 15000, 'A': 6000, 'B': 1500} default=5000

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
    "c": 39
  },
  {
    "target": "primary",
    "ok": 1,
    "c": 39
  }
]
```

## Phase別通知記録 (24h)
{'final': 8, 'result': 6, 'scan': 25}

## アラート件数 (24h・種類別)
```
  ANOMALY_SCRAPER_FAILURE_BURST: 212
  FINAL_MISSING: 114
  PSI_DRIFT_DETECTED: 26
  ANOMALY_SCAN_FINAL_RATIO: 17
  STRATEGY_CI_FAIL: 17
  LARGE_ODDS_DRIFT: 1
```

## 戦略別 ROI (7日)
| sid | n | hits | cost | payout | PL | ROI |
|---|---|---|---|---|---|---|
| S00 | 10 | 3 | 3,000 | 3,660 | +660 | 1.22 |
| S01_NAKAANA1 | 13 | 1 | 2,600 | 400 | -2,200 | 0.154 |
| S02_TETSUBAN | 6 | 5 | 1,200 | 1,500 | +300 | 1.25 |

## 直近アラート (24h・新しい順)
```
[14:39:46] FINAL_MISSING: {"deadline": "2026-12-20T11:00:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122023061100", "sid": "S01_NAKAANA1"}
[14:39:46] FINAL_MISSING: {"deadline": "2026-12-20T11:00:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122023061100", "sid": "S00"}
[14:39:46] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 7, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 516}
[14:39:46] ANOMALY_SCAN_FINAL_RATIO: {"abs_drop": 0.211, "baseline_mean": 0.422, "baseline_stdev": 0.09, "kind": "ANOMALY_SCAN_FINAL_RATIO", "today_ratio": 0.211, "today_scan_count": 19, "z_score": -2.34}
[14:35:29] FINAL_MISSING: {"deadline": "2026-12-20T11:55:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122014081155", "sid": "S01_NAKAANA1"}
[14:35:29] FINAL_MISSING: {"deadline": "2026-12-20T14:00:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122009081400", "sid": "S01_NAKAANA1"}
[14:35:29] FINAL_MISSING: {"deadline": "2026-12-20T14:00:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122009081400", "sid": "S00"}
[14:35:29] ANOMALY_SCRAPER_FAILURE_BURST: {"failures_1h": 7, "kind": "ANOMALY_SCRAPER_FAILURE_BURST", "log_lines_1h": 512}
[14:35:29] ANOMALY_SCAN_FINAL_RATIO: {"abs_drop": 0.199, "baseline_mean": 0.422, "baseline_stdev": 0.09, "kind": "ANOMALY_SCAN_FINAL_RATIO", "today_ratio": 0.222, "today_scan_count": 18, "z_score": -2.21}
[14:29:40] FINAL_MISSING: {"deadline": "2026-12-20T10:52:00+09:00", "kind": "FINAL_MISSING", "nid": "2026122014061052", "sid": "S01_NAKAANA1"}
```

## 本日残レース: 58件

## 本日nidレジャー（ID単位完遂突合せ）
- race_schedule: 168件 登録 / 110件 締切済
- 通知発射: scan=19 nid / final=7 nid / result=4 nid
- predictions: 4 / うち結果DB記録済: 4
- ✅ 結果DBあるが通知未発射: 0件 `tools/backfill_result_notifications.py` で救済可
- 🔴 scan後final無しのまま締切: 18件（FINAL_MISSING の温床）

## 直近送信失敗 (24h)
```
```

## 最新 predictions サンプル (計算spot-check用)
| sid | race | bt | combo | p | odds | ev | bet | at |
|---|---|---|---|---|---|---|---|---|
| S01_NAKAANA1 | 117R | win | 1 | 0.4111 | 3.6 | 1.48 | 200 | scan=4.0 drift=-10.0% | 13:19:14 |
| S02_TETSUBAN | 165R | win | 1 | 0.4989 | 2.1 | 1.05 | 200 | scan=- drift=- | 12:46:13 |
| S01_NAKAANA1 | 025R | win | 1 | 0.5891 | 3.0 | 1.77 | 200 | scan=- drift=- | 12:31:47 |
| S00 | 143R | win | 1 | 0.5476 | 7.0 | 3.83 | 300 | scan=- drift=- | 09:26:49 |
| S00 | 194R | win | 1 | 0.4111 | 9.6 | 3.95 | 300 | scan=- drift=- | 16:40:13 |
| S02_TETSUBAN | 169R | win | 1 | 0.5891 | 2.2 | 1.30 | 200 | scan=2.8 drift=-21.4% | 14:39:23 |
| S00 | 073R | win | 1 | 0.0923 | 4.9 | 0.45 | 300 | scan=- drift=- | 16:06:00 |
| S01_NAKAANA1 | 1310R | win | 1 | 0.5053 | 3.4 | 1.72 | 200 | scan=4.6 drift=-26.1% | 15:05:49 |
| S02_TETSUBAN | 216R | win | 1 | 0.5990 | 2.6 | 1.56 | 200 | scan=- drift=- | 11:02:16 |
| S00 | 172R | win | 1 | 0.5123 | 11.2 | 5.74 | 300 | scan=- drift=- | 10:40:25 |

## オッズドリフト統計 (7日)

| bt | n | avg | min | max | down10 | collapse(≤-30%) | any_large(≥10%) |
|---|---|---|---|---|---|---|---|
| win | 16 | +6.9% | -26.1% | +115.6% | 4 | 0 | 8 |

## 校正テーブル合格状況

- total: 27 グループ
- passed: 19
- failed: 8 — `2f|4, 2f|5, 3f|2, 3f|3, 3f|4, 3t|1, 3t|4, 3t|5`
- 主力グループ状態: ✅ (全12グループ合格)

## SRE Golden Signals (24h)

| Signal | Value |
|---|---|
| **Latency** (scan→final avg) | 371.9s |
| **Latency** (scan→final max) | 533.0s |
| **Traffic** (notifications 24h) | 39 |
| **Errors** (send fail rate) | ✅ 0.0% |
| **Saturation** (S00) | 300円 used |
| **Saturation** (S01_NAKAANA1) | 400円 used |
| **Saturation** (S02_TETSUBAN) | 200円 used |

## 信ぴょう性メトリクス（予測精度の証拠）

### bt別: 予測確率 vs 実的中率
| bt | n | 予測avg | 実的中率 | 校正誤差 | 過信度 | Brier |
|---|---|---|---|---|---|---|
| win | 161 | 0.4859 | 0.3602 | +0.1257 | 🟡+26% | 0.2311 |

### 戦略別: 校正精度 + Brier Skill Score
| sid | bt | n | pred | actual | Brier | BSS | ROI |
|---|---|---|---|---|---|---|---|
| S00 | win | 43 | 0.4353 | 0.2326 | 0.2158 | 🔴-0.21 | 0.619 |
| S01_NAKAANA1 | win | 76 | 0.4792 | 0.3026 | 0.2292 | 🔴-0.09 | 0.692 |
| S02_TETSUBAN | win | 42 | 0.5498 | 0.5952 | 0.2500 | 🔴-0.04 | 1.11 |

### 確率デシル別: 校正カーブ
| 確率帯 | n | 予測avg | 実的中率 | gap |
|---|---|---|---|---|
| 0.30-0.50 | 52 | 0.4100 | 0.2115 | 🔴+0.1985 |
| 0.50+ | 102 | 0.5497 | 0.4510 | 🔴+0.0987 |

## Settlement Ratio データ品質

- 学習済み: 4バンド / fallback: 13バンド
| bt | odds帯 | source | n | ratio |
|---|---|---|---|---|
| win | <3.0 | ✅learned | 232 | 0.805 |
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
_auto-generated by claude_snapshot.py at 2026-12-20T14:40:01.542256+09:00_