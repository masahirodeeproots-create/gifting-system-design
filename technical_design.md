# Gifting System 技術設計書

## 1. システム構成図

```
┌─────────────────────────────────────────────────────────────────┐
│  Cloud Scheduler (cron)                                         │
│  ├── 月水金 6:00  → collect_posts → judge_posts → send_thank_you│
│  ├── 火木土 6:00  → collect_perf                                │
│  ├── 日次  0:00   → check_status_transitions                    │
│  │                → check_unfound            │
│  │                → send_perf_request                            │
│  │                → check_needs_review_timeout                   │
│  │                → monitor_forms                                │
│  └── 日次  9:00   → process_pending_notifications                              │
└──────────────┬──────────────────────────────────────────────────┘
               │ 起動
               ▼
┌─────────────────────────────────────────────────────────────────┐
│  Cloud Run Jobs（全ジョブ共通コンテナ）                           │
│  Python 3.12 / ジョブ名を引数で切替                              │
│                                                                  │
│  ├── 外部API呼び出し ──→ IG API / YT API / X API                │
│  ├── BQ読み書き ──────→ BigQuery（16テーブル）                   │
│  ├── 認証情報取得 ────→ Secret Manager                           │
│  ├── Slack通知 ───────→ Slack API（3チャンネル）                 │
│  └── メール送信 ──────→ SendGrid                                 │
└──────────────────────────────────────────────────────────────────┘
               ▲
               │ Webhook
┌──────────────┴──────────────────────────────────────────────────┐
│  Google Forms + Apps Script                                      │
│  ├── 打診フォーム → BQ INSERT (GIFTING_REQUESTS)                 │
│  ├── 投稿確認フォーム → BQ INSERT (POST_MASTER, +TT: PERF)      │
│  ├── 成績提出フォーム(IG/TT/YT) → BQ INSERT (PERF_PRIVATE)      │
│  └── onFormSubmit → Webhook → send_incentive                     │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│  Slack App                                                        │
│  ├── #gifting-review: needs_review承認/却下ボタン                 │
│  ├── #gifting-system-alert: 監視アラート+修正案ボタン             │
│  └── #gifting-ops: 運用アラート（未提出KOL等）                    │
│                                                                   │
│  Interactivity Webhook → Cloud Run Service（常時起動）            │
│  → ボタンクリック → BQ UPDATE                                     │
└──────────────────────────────────────────────────────────────────┘
```

### GCPリソース一覧

| リソース | 用途 | 備考 |
|---------|------|------|
| Cloud Scheduler | cronジョブ4つ | 月水金6:00 / 火木土6:00 / 日次0:00 / 日次9:00 |
| Cloud Run Jobs | バッチジョブ実行 | 全ジョブ共通コンテナ。引数でジョブ名切替 |
| Cloud Run Service | Slack Interactivity webhook受信 | 常時起動。承認/却下ボタンのコールバック処理 |
| BigQuery | データストア（16テーブル） | データセット1つ |
| Secret Manager | API認証情報（3シークレット） | ig-access-token / yt-api-key / x-bearer-token |
| Artifact Registry | コンテナイメージ保管 | Cloud Run Jobs/Service用 |
| Cloud Logging | 補助ログ | BQのSYSTEM_LOGとは別にGCP側でもログ保持 |

---

## 2. ディレクトリ構成

```
gifting-system/
├── README.md
├── Dockerfile
├── requirements.txt
├── .env.example                    # 環境変数テンプレート
├── main.py                         # エントリポイント（引数でジョブ名を受け取る）
│
├── jobs/                            # 各ジョブの実装
│   ├── __init__.py
│   ├── collect_posts.py             # 月水金: IG/YT/X投稿収集
│   ├── judge_posts.py               # 月水金: 判定→昇格/削除/needs_review
│   ├── send_thank_you.py            # 月水金: お礼メール
│   ├── collect_perf.py              # 火木土: IG/YT/X成績収集
│   ├── check_status_transitions.py  # 日次: status自動遷移
│   ├── check_unfound.py             # 日次: 未発見KOL→post_confirm送信
│   ├── send_perf_request.py         # 日次: 成績提出依頼
│   ├── check_needs_review_timeout.py # 日次: needs_review放置検知
│   ├── process_pending_notifications.py # 日次9:00: email_auto pending一括送信+DM送信リスト同期
│   ├── send_incentive.py            # リアルタイム: インセンティブ通知
│   ├── monitor_api_health.py        # 収集ジョブ完了後: 監視
│   └── monitor_forms.py             # 日次: フォーム監視
│
├── collectors/                      # PF別API収集ロジック
│   ├── __init__.py
│   ├── instagram.py                 # IG Business Discovery API
│   ├── youtube.py                   # YT Data API v3
│   └── x_twitter.py                 # X API v2
│
├── lib/                             # 共通ライブラリ
│   ├── __init__.py
│   ├── bq_client.py                 # BigQueryクライアント（INSERT/SELECT/UPDATE共通）
│   ├── secret_manager.py            # Secret Manager読み書き
│   ├── slack_client.py              # Slack API（メッセージ送信、ボタンUI生成）
│   ├── email_client.py              # SendGrid経由メール送信
│   ├── template_engine.py           # COMM_TEMPLATEからの展開+フォームURL生成
│   ├── error_handler.py             # リトライ、指数バックオフ、エラーログ記録
│   └── logger.py                    # SYSTEM_LOG INSERTラッパー
│
├── slack_service/                   # Slack Interactivity受信用（Cloud Run Service）
│   ├── app.py                       # Flask/FastAPIアプリ
│   ├── handlers/
│   │   ├── needs_review.py          # 承認/却下ボタンハンドラ
│   │   └── monitor_alert.py         # 監視修正案ボタンハンドラ
│   └── Dockerfile                   # Service用（Jobsとは別イメージ）
│
├── gas/                             # Google Apps Scriptソース（参考用）
│   ├── offer_form.gs                # 打診フォーム→BQ
│   ├── post_confirm_form.gs         # 投稿確認フォーム→BQ
│   ├── perf_request_ig.gs           # 成績提出IG→BQ
│   ├── perf_request_tt.gs           # 成績提出TT→BQ
│   ├── perf_request_yt.gs           # 成績提出YT→BQ
│   └── webhook.gs                   # send_incentive Webhook送信
│
├── sql/                             # BQテーブル定義
│   └── create_tables.sql            # 16テーブルのCREATE TABLE文
│
└── tests/                           # テスト
    ├── test_collect_posts.py
    ├── test_judge_posts.py
    ├── test_template_engine.py
    └── fixtures/                    # テスト用モックデータ
        ├── ig_response.json
        ├── yt_response.json
        └── x_response.json
```

---

## 3. Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# ジョブ名を引数で受け取る
# 例: docker run gifting-system collect_posts
ENTRYPOINT ["python", "main.py"]
```

---

## 4. 依存パッケージ（requirements.txt）

```
google-cloud-bigquery==3.*
google-cloud-secret-manager==2.*
requests==2.*
slack-sdk==3.*
sendgrid==6.*
python-dateutil==2.*
```

---

## 5. エントリポイント（main.py 疑似コード）

```python
import sys
from jobs import (
    collect_posts, judge_posts, send_thank_you,
    collect_perf, check_status_transitions,
    check_unfound, send_perf_request,
    check_needs_review_timeout, process_pending_notifications,
    send_incentive, monitor_api_health, monitor_forms
)

JOB_MAP = {
    "collect_posts": collect_posts.run,
    "judge_posts": judge_posts.run,
    "send_thank_you": send_thank_you.run,
    "collect_perf": collect_perf.run,
    "check_status_transitions": check_status_transitions.run,
    "check_unfound": check_unfound.run,
    "send_perf_request": send_perf_request.run,
    "check_needs_review_timeout": check_needs_review_timeout.run,
    "process_pending_notifications": process_pending_notifications.run,
    "send_incentive": send_incentive.run,
    "monitor_api_health": monitor_api_health.run,
    "monitor_forms": monitor_forms.run,
}

if __name__ == "__main__":
    job_name = sys.argv[1]
    JOB_MAP[job_name]()
```

---

## 6. 環境変数定義

```
# GCP
GCP_PROJECT_ID=gifting-system-prod
BQ_DATASET=gifting
BQ_LOCATION=asia-northeast1

# Secret Manager（シークレット名）
SECRET_IG_TOKEN=ig-access-token
SECRET_YT_KEY=yt-api-key
SECRET_X_TOKEN=x-bearer-token

# Slack
SLACK_BOT_TOKEN=xoxb-xxxx
SLACK_CHANNEL_REVIEW=gifting-review
SLACK_CHANNEL_ALERT=gifting-system-alert
SLACK_CHANNEL_OPS=gifting-ops

# SendGrid
SENDGRID_API_KEY=SG.xxxx
SENDGRID_FROM_EMAIL=gifting@example.com
SENDGRID_FROM_NAME=Gifting System

# Cloud Run Service（Slack Interactivity受信用）
SLACK_WEBHOOK_SERVICE_URL=https://slack-service-xxxx-an.a.run.app

# 定数
RETRY_MAX=3
RETRY_BACKOFF_INITIAL=60
RETRY_BACKOFF_FACTOR=2
NEEDS_REVIEW_REALERT_DAYS=3
NEEDS_REVIEW_FINAL_DAYS=10
NEEDS_REVIEW_EXPIRE_DAYS=11
UNFOUND_CHECK_WEEKS=4
PERF_COLLECTION_MONTHS=1
OFFER_DECLINE_DAYS=14
```

---

## 7. 共通ライブラリ設計

### 7-1. bq_client.py

```python
# BigQuery操作の共通クライアント
class BQClient:
    def __init__(self, project_id, dataset):
        self.client = bigquery.Client(project=project_id)
        self.dataset = dataset

    def insert_rows(self, table_name, rows: list[dict]):
        """テーブルにレコードをINSERT"""

    def query(self, sql, params=None) -> list[dict]:
        """SELECTクエリ実行"""

    def update(self, table_name, set_values: dict, where: str):
        """レコードをUPDATE（DML）"""

    def delete(self, table_name, where: str):
        """レコードをDELETE（DML）"""
```

### 7-2. error_handler.py

```python
import time
from lib.logger import SystemLogger

def retry_with_backoff(func, max_retries=3, initial_wait=60, backoff_factor=2,
                       retriable_status_codes=(429, 500, 502, 503)):
    """
    指数バックオフ付きリトライデコレータ
    - 429 (Rate limit): リトライ
    - 5xx: リトライ
    - 4xx (429以外): リトライしない（即座にエラー）
    - max_retries回失敗: 例外をraiseしてスキップ or ジョブ停止
    """

def handle_api_error(error, kol_id, platform, logger: SystemLogger):
    """
    APIエラーのハンドリング共通処理
    - SYSTEM_LOGに記録
    - 重大度判定（severity: warn or error）
    """
```

### 7-3. template_engine.py

```python
class TemplateEngine:
    def __init__(self, bq_client):
        self.bq = bq_client

    def render(self, comm_type, language, placeholders: dict, form_params: dict) -> dict:
        """
        1. COMM_TEMPLATEからcomm_type+languageでテンプレート取得
        2. placeholders（{kol_name}, {product_name}等）を置換
        3. form_paramsからGoogle FormsのURLパラメータを生成
        4. COMMUNICATION_LOGにcomm_bodyを保存
        5. return {"subject": "...", "body": "...", "comm_id": "..."}
        """

    def _build_form_url(self, base_url, params: dict) -> str:
        """
        Google FormsのURLにhiddenフィールド値をパラメータ付与
        例: https://docs.google.com/forms/d/xxx/viewform?entry.123=KOL_001&entry.456=REQ_001
        """
```

### 7-4. logger.py

```python
class SystemLogger:
    def __init__(self, bq_client, agent_name):
        self.bq = bq_client
        self.agent_name = agent_name

    def info(self, action_type, detail, entity_type=None, entity_id=None):
        self._log("info", action_type, detail, entity_type, entity_id)

    def warn(self, action_type, detail, entity_type=None, entity_id=None):
        self._log("warn", action_type, detail, entity_type, entity_id)

    def error(self, action_type, detail, entity_type=None, entity_id=None):
        self._log("error", action_type, detail, entity_type, entity_id)

    def _log(self, severity, action_type, detail, entity_type, entity_id):
        self.bq.insert_rows("SYSTEM_LOG", [{
            "log_id": str(uuid4()),
            "agent_name": self.agent_name,
            "action_type": action_type,
            "severity": severity,
            "detail": detail,
            "related_entity_type": entity_type,
            "related_entity_id": entity_id,
            "created_at": datetime.utcnow().isoformat(),
        }])
```

---

## 8. APIフィールドマッピング定義

### 8-1. Instagram → POST_RAW

| APIレスポンスフィールド | POST_RAWカラム | 型変換 | 備考 |
|----------------------|---------------|--------|------|
| media.id | platform_post_id | そのまま(string) | |
| media.permalink | post_url | そのまま(string) | |
| media.caption | post_text | そのまま(string) | @メンション除外の可能性あり |
| media.media_product_type | media_type | FEED/REELS/CAROUSEL_ALBUM→そのまま | media_typeではなくmedia_product_typeを使用 |
| media.timestamp | posted_at | ISO 8601→TIMESTAMP | |
| (generated) | platform | 固定値 "ig" | |
| (generated) | kol_id | JOINで取得 | |
| (generated) | request_id | JOINで取得 | |
| (generated) | match_status | NULLで初期INSERT→judge_postsで更新 | |
| (generated) | collected_at | 収集実行時刻 | |
| (generated) | expires_at | NULL（IGにストーリーズはAPI取得不可） | |

### 8-2. Instagram → PERF_COMMON + PERF_IG_EXT

| APIレスポンスフィールド | テーブル.カラム | 備考 |
|----------------------|--------------|------|
| media.like_count | PERF_COMMON.likes | hidden likes時はNULL |
| media.comments_count | PERF_COMMON.comments | |
| business_discovery.followers_count | PERF_COMMON.followers_at_time | |
| media.view_count | PERF_IG_EXT.view_count | Reelsのみ。FEED/CAROUSEL_ALBUMの場合はNULL |
| (generated) | PERF_COMMON.collected_by | 固定値 "api" |

### 8-3. YouTube → POST_RAW

| APIレスポンスフィールド | POST_RAWカラム | 型変換 | 備考 |
|----------------------|---------------|--------|------|
| playlistItems.snippet.resourceId.videoId | platform_post_id | そのまま | |
| (constructed) youtube.com/watch?v={id} | post_url | 構築 | |
| videos.snippet.title + "\n" + videos.snippet.description | post_text | 結合 | タイトル+説明文を改行で結合 |
| (inferred) duration<=60s + HEAD /shorts/ | media_type | "video" or "short" | |
| videos.snippet.publishedAt | posted_at | ISO 8601→TIMESTAMP | |

### 8-4. YouTube → PERF_COMMON + PERF_YT_EXT

| APIレスポンスフィールド | テーブル.カラム | 備考 |
|----------------------|--------------|------|
| videos.statistics.likeCount | PERF_COMMON.likes | string→INTEGER変換 |
| videos.statistics.commentCount | PERF_COMMON.comments | string→INTEGER変換 |
| channels.statistics.subscriberCount | PERF_COMMON.followers_at_time | 丸め値。string→INTEGER変換 |
| videos.statistics.viewCount | PERF_YT_EXT.views | string→INTEGER変換 |

### 8-5. X → POST_RAW

| APIレスポンスフィールド | POST_RAWカラム | 型変換 | 備考 |
|----------------------|---------------|--------|------|
| data.id | platform_post_id | そのまま | |
| (constructed) x.com/{username}/status/{id} | post_url | 構築 | |
| data.text | post_text | そのまま | |
| includes.media[].type | media_type | "tweet" 固定（media有無は別途判定） | |
| data.created_at | posted_at | ISO 8601→TIMESTAMP | |

### 8-6. X → PERF_COMMON + PERF_X_EXT

| APIレスポンスフィールド | テーブル.カラム | 備考 |
|----------------------|--------------|------|
| data.public_metrics.like_count | PERF_COMMON.likes | |
| data.public_metrics.reply_count | PERF_COMMON.comments | repliesをcommentsにマッピング |
| user.public_metrics.followers_count | PERF_COMMON.followers_at_time | |
| data.public_metrics.impression_count | PERF_X_EXT.impressions | |
| data.public_metrics.retweet_count | PERF_X_EXT.reposts | |
| data.public_metrics.reply_count | PERF_X_EXT.replies | |
| data.public_metrics.quote_count | PERF_X_EXT.quotes | |
| data.public_metrics.bookmark_count | PERF_X_EXT.bookmarks | |
| includes.media[].public_metrics.view_count | PERF_X_EXT.video_views | 動画付きツイートのみ |

### 8-7. TikTok（フォーム/手動入力）

TTはAPI不使用。投稿確認フォーム+成績提出フォームからBQに直接格納。マッピングはGAS側で実装。

| フォーム入力 | テーブル.カラム | 備考 |
|------------|--------------|------|
| post_url | POST_MASTER.post_url | oEmbedでバリデーション |
| posted_at | POST_MASTER.posted_at | フォーム入力値 |
| likes | PERF_COMMON.likes | TT投稿確認フォームのみ |
| comments | PERF_COMMON.comments | TT投稿確認フォームのみ |
| views | PERF_TT_EXT.views | TT投稿確認フォームのみ |
| shares | PERF_TT_EXT.shares | TT投稿確認フォームのみ |
| fyp_rate | PERF_PRIVATE_TT.fyp_rate | 成績提出フォーム |
| profile_views | PERF_PRIVATE_TT.profile_views | 成績提出フォーム |

---

## 9. Slack App実装仕様

### 9-1. needs_review メッセージUI（Block Kit）

```json
{
  "channel": "#gifting-review",
  "blocks": [
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*要確認投稿* :mag:\n*KOL:* {kol_name}\n*PF:* {platform}\n*URL:* {post_url}\n*テキスト:* {post_text_excerpt}\n*判定理由:* {ai_match_reason}"
      }
    },
    {
      "type": "actions",
      "elements": [
        {
          "type": "button",
          "text": {"type": "plain_text", "text": "承認"},
          "style": "primary",
          "action_id": "approve_review",
          "value": "{raw_id}"
        },
        {
          "type": "button",
          "text": {"type": "plain_text", "text": "却下"},
          "style": "danger",
          "action_id": "reject_review",
          "value": "{raw_id}"
        }
      ]
    }
  ]
}
```

### 9-2. Interactivity Webhook受信（Cloud Run Service）

```
POST /slack/interactions
Content-Type: application/x-www-form-urlencoded
payload={"type":"block_actions","actions":[{"action_id":"approve_review","value":"raw_123"}],...}
```

**処理フロー:**
1. **署名検証**: リクエストヘッダの `X-Slack-Signature` と `X-Slack-Request-Timestamp` を検証（Slack公式推奨。HMAC-SHA256でSlack Signing Secretを使い署名を再計算し一致確認。タイムスタンプが5分以上古い場合はリプレイ攻撃とみなして拒否）
2. payloadをパース → action_id + value(raw_id)を取得
3. approve_review:
   - POST_RAW → POST_MASTER昇格（Section 8の変換ルール適用）
   - POST_RAW.match_status = "matched" に更新
   - Slackメッセージを「承認済み」に更新（`chat.update` API使用）
4. reject_review:
   - POST_RAW.match_status = "unmatched" に更新
   - Slackメッセージを「却下済み」に更新（`chat.update` API使用）

---

## 10. 未確定事項（API実測後に記載）

以下はAPIアカウント取得後、実際にAPIを叩いて確認してから記載する。

| # | 項目 | 確認方法 |
|---|------|---------|
| **T1** | IG Business Discovery APIのページネーション仕様 | 実際にmedia一覧を取得し、nextカーソルの挙動を確認 |
| **T2** | IG Rate limitの実測値 | X-App-Usageヘッダの値を10回程度叩いて推移を確認 |
| **T3** | IG media_product_typeの全パターン | テスト投稿（FEED, REELS, CAROUSEL_ALBUM）で各値を確認 |
| **T4** | YT Shorts判定の精度 | duration<=60sの動画でHEAD /shorts/{id}を100件叩いて正解率を計測 |
| **T5** | YT subscriberCountの丸め精度 | 実際のチャンネルで確認（例: 123,456人 → API返却値は何？） |
| **T6** | X APIの従量課金の単価 | 開発者コンソールでクレジット残高の減り方を確認 |
| **T7** | X 24h Dedupの挙動 | 同一ツイートを24h以内に2回取得し、課金が1回分か確認 |
| **T8** | Google FormsのhiddenフィールドのentryID | 各フォーム作成後にURLパラメータのentryIDを取得 |
| **T9** | 判定ロジックの部分一致精度 | 実際のKOL投稿データで完全一致/部分一致/不一致の分布を確認 |
| **T10** | SendGridの到達率 | テスト送信で迷惑メールフォルダに入らないか確認 |

---

## 11. CI/CD（方針）

- **リポジトリ**: GitHub（プライベート）
- **ブランチ戦略**: main（本番）/ develop（開発）/ feature/* 
- **CI**: GitHub Actions
  - pushごとにpytest実行
  - mainマージ時にコンテナビルド→Artifact Registry push→Cloud Run Jobs/Serviceデプロイ
- **詳細はリポジトリ作成時に決定**

---

## 12. テスト戦略（方針）

| レベル | 対象 | 方法 |
|--------|------|------|
| **単体テスト** | 各ジョブのロジック | pytest + APIレスポンスのモック（fixtures/内のJSONを使用） |
| **統合テスト** | BQ読み書き | BQテスト用データセット（gifting_test）を使用 |
| **E2Eテスト** | 全パイプライン | テスト用KOLアカウント+実API。next_actions.md Phase C参照 |
| **詳細はPhase B実装時に決定** |
