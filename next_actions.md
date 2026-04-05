# Gifting System ネクストアクションシート

## 全体像

```
Phase A: 実装準備（API申請・インフラ構築・フォーム）      ← 最初にやる
Phase B: コア実装 + 技術設計書の未確定部分を埋める        ← Aの完了後
Phase C: テスト・試運転                                   ← Bの完了後
Phase D: スコープ外機能の設計・実装                       ← Cと並行可能
Phase E: 改善・拡張                                       ← 運用安定後
```

**依存関係:** A → B → C。DはC以降いつでも着手可。EはC以降。

**ドキュメント体系:**
| ファイル | 内容 | 状態 |
|---------|------|------|
| requirements.md | 要件定義書（何を作るか） | 完成 |
| technical_design.md | 技術設計書（どう作るか） | 骨格完成、未確定事項T1〜T10はPhase A/Bで埋める |
| bigquery_schema_erd_v2.html | ERD図 | 完成 |
| ai_agent_architecture_v2.svg | 自動処理エージェント構成図 | 完成 |
| gifting_business_flow_v2.svg | ビジネスフロー図 | 完成 |
| next_actions.md | 本シート | 随時更新 |

---

## Phase A: 実装準備（目安: 3〜5週間）

### A-1. API開発者アカウント申請

| # | タスク | 詳細 | 所要時間 | 依存 |
|---|--------|------|---------|------|
| A-1-1 | Meta開発者アカウント作成 + IG App作成 | developers.facebook.com でApp作成、instagram_basic/instagram_manage_insights/pages_read_engagement権限を設定 | 1日 | - |
| A-1-2 | Meta App Review申請 | Advanced Accessが必要。スクリーンキャスト撮影+ユースケース説明文を提出。**審査に数週間かかる可能性あり** | 申請1日+審査待ち2〜4週 | A-1-1 |
| A-1-3 | Google Cloud Console + YouTube Data API有効化 | プロジェクト作成→YouTube Data API v3有効化→APIキー発行 | 1時間 | - |
| A-1-4 | X開発者アカウント作成 + App作成 | developer.x.com でアカウント申請→App作成→Bearer Token発行→クレジット購入（初期$50〜$100程度） | 1〜3日 | - |
| A-1-5 | Slack App作成 | api.slack.com でApp作成。Bot Token Scopes（chat:write, chat:update, chat:write.public）。※ `chat:update` は承認/却下後のメッセージ更新に必須。Interactivity有効化（Signing Secretを取得してCloud Run Serviceの署名検証に使用）。3チャンネル作成: #gifting-review, #gifting-system-alert, #gifting-ops | 半日 | - |

**クリティカルパス: A-1-2のMeta App Review（2〜4週）。Phase A開始と同時に着手し、審査待ちの間にA-2/A-3を進める。**

### A-2. GCPインフラ構築

| # | タスク | 詳細 | 所要時間 | 依存 |
|---|--------|------|---------|------|
| A-2-1 | GCPプロジェクト作成 | プロジェクトID決定、課金アカウント紐付け、リージョン（asia-northeast1想定） | 1時間 | - |
| A-2-2 | BigQuery 16テーブル作成 | requirements.md Section 4 + technical_design.md sql/create_tables.sql に基づきCREATE TABLE実行 | 半日 | A-2-1 |
| A-2-3 | Secret Manager設定 | シークレット3つ作成: ig-access-token, yt-api-key, x-bearer-token。初期値はA-1完了後に投入 | 1時間 | A-2-1 |
| A-2-4 | サービスアカウント+IAM | Cloud Run Jobs用サービスアカウント作成。BigQuery Data Editor + Secret Manager Secret Accessor権限を付与 | 1時間 | A-2-1 |
| A-2-5 | Cloud Run Jobsの実行環境 | technical_design.md のDockerfile+requirements.txtでコンテナビルド→Artifact Registryにpush | 1日 | A-2-4 |
| A-2-6 | Cloud Scheduler設定 | cron 4つ: `0 6 * * 1,3,5`(月水金6:00), `0 6 * * 2,4,6`(火木土6:00), `0 0 * * *`(日次0:00), `0 9 * * *`(日次9:00) | 1時間 | A-2-5 |

### A-3. フォーム・メール基盤

| # | タスク | 詳細 | 所要時間 | 依存 |
|---|--------|------|---------|------|
| A-3-1 | Google Forms 5つ作成 | (1)打診（email+line_url欄追加） (2)投稿確認 (3)成績提出IG (4)成績提出TT (5)成績提出YT。hiddenフィールド設定 | 1日 | - |
| A-3-2 | GASスクリプト実装 | 5フォームのonFormSubmit→BQ INSERT（打診フォームはKOL_MASTER.email/line_url更新も含む）、バリデーション、send_incentive Webhook | 2〜3日 | A-2-2, A-3-1 |
| A-3-3 | メール送信基盤 | SendGrid推奨（無料: 100通/日）。SPF/DKIM設定 | 半日 | - |
| A-3-4 | COMM_TEMPLATEの初期データ投入 | 7種 x 日本語+英語 = 14レコード。dm_manual用(1,2,4)はDMコピペ用文面、email_auto用(3,5,6,7)はメール文面 | 1〜2日 | A-2-2 |
| A-3-5 | Secret ManagerにAPI認証情報を投入 | A-1で取得したtokenを保存 | 30分 | A-1完了, A-2-3 |
| A-3-6 | DM送信リスト用スプレッドシート+GAS構築 | COMMUNICATION_LOG(channel=dm_manual, response_status=pending)をBQから自動同期するスプレッドシート。送信済みチェック→BQ更新のGAS | 1〜2日 | A-2-2, A-1-5 |

### A-4. 技術設計書の未確定事項を埋める（API取得後）

**A-1完了後に各APIを実際に叩いて、technical_design.md Section 10の未確定事項を埋める。**

| # | 未確定事項 | 確認方法 | 依存 |
|---|-----------|---------|------|
| T1 | IG Business Discovery APIのページネーション仕様 | media一覧を取得し、nextカーソルの挙動を確認 | A-1-2 |
| T2 | IG Rate limitの実測値 | X-App-Usageヘッダを10回程度叩いて推移確認 | A-1-2 |
| T3 | IG media_product_typeの全パターン | テスト投稿（FEED/REELS/CAROUSEL）で各値確認 | A-1-2 |
| T4 | YT Shorts判定の精度 | duration<=60s + HEAD /shorts/{id} を100件テスト | A-1-3 |
| T5 | YT subscriberCountの丸め精度 | 実チャンネルでAPI返却値を確認 | A-1-3 |
| T6 | X APIの従量課金の単価 | クレジット残高の減り方を確認 | A-1-4 |
| T7 | X 24h Dedupの挙動 | 同一ツイートを24h内に2回取得して課金確認 | A-1-4 |
| T8 | Google FormsのhiddenフィールドentryID | 各フォーム作成後にURLのentryIDを取得 | A-3-1 |
| T9 | 判定ロジックの部分一致精度 | 実KOL投稿データで分布確認 | Phase B以降 |
| T10 | SendGridの到達率 | テスト送信で迷惑メール判定を確認 | A-3-3 |

---

## Phase B: コア実装（目安: 3〜4週間）

### B-1. 収集エージェント

| # | タスク | 詳細 | 所要時間 | 依存 |
|---|--------|------|---------|------|
| B-1-1 | IG収集ジョブ | collectors/instagram.py + jobs/collect_posts.py（IG部分）。T1〜T3の実測結果を反映 | 2〜3日 | A-1-2, A-4(T1〜T3) |
| B-1-2 | YT収集ジョブ | collectors/youtube.py。T4の実測結果でShorts判定ロジック確定 | 2日 | A-1-3, A-4(T4) |
| B-1-3 | X収集ジョブ | collectors/x_twitter.py。T6〜T7の実測結果でコスト最適化 | 1〜2日 | A-1-4, A-4(T6〜T7) |
| B-1-4 | collect_postsジョブ統合 | 3PFを順次実行。1PF失敗でも他PF継続 | 1日 | B-1-1〜B-1-3 |
| B-1-5 | エラーハンドリング | lib/error_handler.py。リトライ、バックオフ、スキップ | 1日 | B-1-4 |

### B-2. 判定エージェント

| # | タスク | 詳細 | 所要時間 | 依存 |
|---|--------|------|---------|------|
| B-2-1 | 判定ロジック | jobs/judge_posts.py。商品名/ハッシュタグマッチング | 2日 | B-1-4 |
| B-2-2 | POST_RAW→POST_MASTER昇格 | 変換ルール実装 | 1日 | B-2-1 |
| B-2-3 | unmatchedレコード削除 | BQ DELETE処理 | 半日 | B-2-1 |
| B-2-4 | needs_review→Slack通知 | lib/slack_client.py + Block Kit UI（technical_design.md Section 9参照） | 2日 | A-1-5, B-2-1 |
| B-2-5 | Slack Interactivity受信Service | slack_service/app.py。承認/却下ボタン→BQ更新 | 2日 | B-2-4 |
| B-2-6 | judge_postsジョブ統合+チェーン接続 | collect_posts完了後に自動起動 | 半日 | B-2-1〜B-2-5 |

### B-3. 通知エージェント

| # | タスク | 詳細 | 所要時間 | 依存 |
|---|--------|------|---------|------|
| B-3-1 | テンプレート展開エンジン | lib/template_engine.py。T8のentryID反映 | 2日 | A-3-4, A-4(T8) |
| B-3-2 | メール送信共通モジュール | lib/email_client.py。T10の到達率結果反映 | 1日 | A-3-3, A-4(T10) |
| B-3-3 | send_thank_youジョブ | judge_posts完了後チェーン | 1日 | B-2-6, B-3-1, B-3-2 |
| B-3-4 | process_pending_notificationsジョブ | email_auto+pendingを一括送信。dm_manualはスプレッドシート同期のみ（送信しない） | 2日 | B-3-1, B-3-2, A-3-6 |
| B-3-5 | send_incentiveジョブ | GAS Webhook受信→通知 | 1日 | B-3-1, B-3-2, A-3-2 |

### B-4. 成績収集

| # | タスク | 詳細 | 所要時間 | 依存 |
|---|--------|------|---------|------|
| B-4-1 | IG/YT/X成績収集 | collect_perf.py。PF別にcollectorsを再利用 | 3〜4日 | B-1-1〜B-1-3 |
| B-4-2 | collect_perfジョブ統合 | TTスキップ明記 | 半日 | B-4-1 |
| B-4-3 | エラーハンドリング+投稿削除検知 | 404→SYSTEM_LOG(info) | 半日 | B-4-2 |

### B-5. オーケストレーター

| # | タスク | 詳細 | 所要時間 | 依存 |
|---|--------|------|---------|------|
| B-5-1 | check_status_transitions | 4遷移ルール | 1日 | A-2-2 |
| B-5-2 | check_unfound | IG/YT/X: 4週後、TT: 即時 | 1日 | B-3-1 |
| B-5-3 | send_perf_request | confirmed_at+2週 IG/TT/YT | 1日 | B-3-1 |
| B-5-4 | check_needs_review_timeout | 3日/10日/自動unmatched | 1日 | B-2-4 |
| B-5-5 | 全チェーン接続 | Cloud Run Jobs間のコールバック | 半日 | 全B完了 |

### B-6. 監視エージェント

| # | タスク | 詳細 | 所要時間 | 依存 |
|---|--------|------|---------|------|
| B-6-1 | monitor_api_health | M1〜M4チェック+自動修正+Slackアラート | 2〜3日 | B-1-4, B-4-2 |
| B-6-2 | monitor_forms | M5チェック | 半日 | A-3-2 |

---

## Phase C: テスト・試運転（目安: 2〜3週間）

### C-1. テスト準備

| # | タスク | 詳細 | 所要時間 |
|---|--------|------|---------|
| C-1-1 | テスト用KOLアカウント準備 | IG Business/Creator、YT、Xの3アカウント。テスト投稿3パターン（完全一致/部分一致/無関係） | 1日 |
| C-1-2 | テスト用データINSERT | BQにCAMPAIGN_MASTER+KOL_MASTER+GIFTING_REQUESTSのテストデータ | 1時間 |

### C-2. 単体テスト（各ジョブ）

| # | ジョブ | 確認ポイント |
|---|--------|------------|
| C-2-1 | collect_posts | IG/YT/Xの投稿がPOST_RAWに入るか。デデュプが効くか |
| C-2-2 | judge_posts | 3分類が正しいか。昇格変換ルールが正しいか |
| C-2-3 | send_thank_you | テンプレート展開+言語切替+メール到達 |
| C-2-4 | collect_perf | PERF_COMMON+EXTに正しい値。IG view_count(Reels)取得 |
| C-2-5 | check_status_transitions | 4遷移ルール |
| C-2-6 | Slack承認/却下 | ボタンクリック→BQ更新 |
| C-2-7 | 5フォーム→BQ連携 | バリデーション+正しいテーブルに格納 |
| C-2-8 | send_incentive | フォーム提出→即時通知 |

### C-3. E2Eテスト

| # | シナリオ | 確認ポイント |
|---|---------|------------|
| C-3-1 | 正常系全パイプライン | 打診→承諾→発送→collecting→収集→判定→お礼→成績→completed |
| C-3-2 | TT手動フロー | post_confirm即時送信→フォーム回答→POST_MASTER+PERF格納 |
| C-3-3 | 異常系 | hidden likes/subscriberCount非表示/Rate limit/needs_reviewタイムアウト |
| C-3-4 | 監視 | monitor_api_healthの検知+自動修正+Slackアラート |

### C-4. 試運転（実環境）

| # | タスク | Go/No-Go判断基準 |
|---|--------|-----------------|
| C-4-1 | 少数KOL（5〜10名）で1キャンペーン、2〜3週間観察 | 全ジョブがエラーなく完走。POST_MASTERに想定通りの投稿が入る |
| C-4-2 | 運用マニュアル作成 | Slack承認手順、TT手動確認手順、手入力手順 |
| C-4-3 | KOL数段階拡大（10→50→100） | ジョブ1時間以内完走。X月額コスト予算内 |

### C-5. 技術設計書の最終確定

| # | タスク | 内容 |
|---|--------|------|
| C-5-1 | T1〜T10の全結果を技術設計書に反映 | Phase A/Bで得たAPI実測値、判定精度、コスト実績を確定値として記載 |
| C-5-2 | 運用で発見した追加仕様を反映 | 試運転で判明した例外パターン、エッジケースの対応 |

---

## Phase D: スコープ外機能の設計・実装

Phase Cと並行で着手可能。ビジネス優先度で順序を決める。

### D-1. KOLピックアップ（Step 1）

| # | タスク | 推奨案 |
|---|--------|--------|
| D-1-1 | KOL登録方法 | 初期CSV一括（スプレッドシート→GAS→BQ）。規模拡大後に管理画面 |
| D-1-2 | tier判定基準 | nano(<10K), micro(10K-100K), macro(100K-1M), mega(1M+) |
| D-1-3 | category体系 | beauty/food/tech/lifestyle/fashion/fitness/travel/entertainment/other |
| D-1-4 | KOL_MASTER.status enum | active/inactive/blacklisted |
| D-1-5 | IG ig_account_type確認 | Business Discovery APIを1回叩いて判定 |

### D-2. キャンペーン管理（Step 2）

| # | タスク | 推奨案 |
|---|--------|--------|
| D-2-1 | キャンペーン作成方法 | スプレッドシート→GAS→BQ |
| D-2-2 | CAMPAIGN_MASTER.status enum | planning/active/completed/cancelled |
| D-2-3 | 予算管理 | SUM(product_cost*quantity)/budget。80%超でSlackアラート |
| D-2-4 | GIFTING_REQUESTSの一括作成 | スプレッドシート→GAS一括INSERT |

### D-3. 発送管理（Step 4）

| # | タスク | 推奨案 |
|---|--------|--------|
| D-3-1 | shipped_at/tracking_number入力 | スプレッドシート→GAS→BQ UPDATE + collection_start_at/end_at自動計算 |
| D-3-2 | 配送確認 | 初期不要。将来配送API連携 |

### D-4. ダッシュボード

| # | タスク | 推奨案 | 優先度 |
|---|--------|--------|--------|
| D-4-1 | 基盤 | Looker Studio（無料、BQ直結） | - |
| D-4-2 | キャンペーンサマリ | 投稿率・平均likes・コスト効率 | 高 |
| D-4-3 | KOLランキング | likes+comments上位N名 | 高 |
| D-4-4 | 運用モニタリング | 未投稿KOL、needs_review滞留、データ提出率 | 高 |
| D-4-5 | 成績推移 | PF別likes/comments時系列 | 中 |
| D-4-6 | ROI | 合計likes / 合計コスト | 中 |

**指標の計算式:**

| 指標 | 計算式 |
|------|--------|
| Gifting投稿率 | COUNT(DISTINCT POST_MASTER.kol_id) / COUNT(DISTINCT GIFTING_REQUESTS.kol_id WHERE status IN ('collecting','completed')) |
| PF別 平均likes | AVG(likes) WHERE collected_at = MAX(collected_at) per post_id, GROUP BY platform |
| KOLランキング | SUM(likes + comments) WHERE collected_at = MAX(collected_at) per post_id, GROUP BY kol_id |
| データ提出率 | COUNT(PERF_PRIVATE_*.post_id) / COUNT(COMMUNICATION_LOG WHERE comm_type='perf_request') |
| キャンペーンROI | SUM(最新likes) / SUM(product_cost * quantity) per campaign_id |

### D-5. 管理画面（任意）

| # | タスク | 推奨案 |
|---|--------|--------|
| D-5-1 | 必要性判断 | KOL数100超 or 担当者2名以上で検討 |
| D-5-2 | 技術選定 | Retool（BQ直結、月$10/ユーザー） |

---

## Phase E: 改善・拡張

| # | タスク | トリガー | 優先度 |
|---|--------|---------|--------|
| E-1 | 判定ロジックのLLM化 | needs_review発生率が高すぎる場合 | 中 |
| E-2 | TikTok API商用開放対応 | TikTokがAPI解禁した場合 | API次第 |
| E-3 | X DM自動送信 | メール開封率が低い場合 | 低 |
| E-4 | IG Story対応 | Meta APIが対応した場合 | API次第 |
| E-5 | マルチテナント | 2社目のクライアント時 | スケール後 |
| E-6 | KOL同意管理(GDPR) | 海外KOL増加時 | 海外展開時 |
| E-7 | Cloud Composer移行 | KOL数500超 | 大規模化時 |
| E-8 | スクレイピング導入 | APIが使えなくなった場合 | 最終手段 |
