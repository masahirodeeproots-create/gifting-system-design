# Gifting System 要件定義書

## 1. システム概要

KOL（インフルエンサー）へのGifting施策を管理するシステム。  
商品発送 → 投稿の自動検知 → 成績収集 → レポーティングの一連を、自動処理エージェント群（ルールベース）で自律的に処理する。

### スコープ
- **対象PF**: Instagram / TikTok / YouTube / X（Twitter）
- **スコープ内**: 投稿の自動収集・判定、成績収集、KOLへの通知、人間レビュー、自動処理エージェント群の設計
- **スコープ外（後日設計）**: KOLピックアップ（Step 1）、キャンペーン管理（Step 2）、発送管理（Step 4）、ダッシュボード指標定義

---

## 2. ビジネスフロー（7ステップ）

### Step 1. KOLピックアップ（スコープ外）
KOL_MASTERへの登録。PF・カテゴリ・ティア・language・各アカウントURL・フォロワー数。

### Step 2. キャンペーン登録 + Gifting依頼作成（スコープ外）
CAMPAIGN_MASTER + GIFTING_REQUESTS登録。status=draftedで作成。

### Step 3. KOL打診・承諾
- **方法**: メッセージ + フォームURL送信 → KOLがフォーム入力 → BQ自動連携
- **フロー**: offered → accepted → 住所取得 / declined → 終了
- **打診時にKOLへ伝達する内容**: ハッシュタグ付与ルール（例: 「商品名 Gif」）
- **GIFTING_REQUESTS status遷移**: drafted → offered → accepted → address_collected

### Step 4. 発送 → ステータス更新（スコープ外）
status=shipped + tracking_number登録。1週間後にcollection_start_atを自動セット。

### Step 5. 投稿の発見（自動収集ループ）
- **頻度**: 週3回（月・水・金）
- **期間**: collection_start_at（発送1週間後）〜 最大3ヶ月
- **フロー**:
  1. 収集エージェントがPF別APIで対象KOLの投稿を取得
  2. POST_RAWに格納（platform_post_idでデデュプ）
  3. 判定エージェントがGift合致を判定
  4. match_status=matched → POST_MASTERに自動昇格
  5. match_status=unmatched → POST_RAWから削除
  6. match_status=needs_review → Slackアラート → 人間レビュー
     - 承認 → POST_MASTER昇格
     - 却下 → POST_RAWに残留（expires_atで自然消滅）
     - 一定期間レビューなし → Slackで再アラート

#### 自動判定ロジック（ルールベース）
- **入力シグナル**:
  - タイトル / ハッシュタグ / 概要欄に「商品名」or「ハッシュタグ付与ルールで指定したワード」が含まれるか
  - 投稿時期と発送時期（shipped_at）の整合性
- **出力**: matched / unmatched / needs_review の3分類
- **ai_match_reason**: 判定根拠をテキストで記録

#### 投稿削除検知
- PERF定期収集時にAPIからデータが取れなくなったら削除と判定
- 特別な後続アクションは不要

#### 収集終了条件
- collection_start_atから3ヶ月経過 → GIFTING_REQUESTS.status=expired
- そのKOLに対する収集活動を自動終了

### Step 6. お礼 + データ提出依頼

すべてhuman_review_status=approved確定後にトリガー。

#### 6-1. お礼メール自動送信
- **トリガー**: POST_MASTER確定（approved）時
- **テンプレート**: COMM_TEMPLATEから comm_type=thank_you + KOLのcountryに基づく言語で取得

#### 6-2. 投稿確認依頼
- **対象**: APIで投稿が未発見のKOL
- **方法**: フォームURL送信 → KOLが入力 → POST_MASTERに直接格納（source=kol_submitted、human_review_status=approvedを自動セット）
- **期限**: collection_end_at（収集終了日）
- **リマインド**: 送信2週後（中間）+ collection_end_at 1週前（期限直前）、未提出者のみ

#### 6-3. 成績提出依頼（非公開指標）
- **対象PF**: IG / TT / YT のみ（Xは全指標API取得可のため不要）
- **タイミング**: POST_MASTER確定から2週間後に1回だけ依頼
- **複数投稿時の送信単位**: 1KOLにつき1通のメールにまとめて送信。同一KOLが複数投稿を確定している場合、1通のメール内にPF別・投稿別のフォームURLを列挙する（投稿ごとに別メールは送らない）。このとき COMMUNICATION_LOG に作成するレコードは1件とし、`post_id=NULL`（KOLレベルの通知のため特定の投稿に紐づかない）、comm_body 内に全投稿分のフォームURLを列挙する
- **対象指標**: API取得不可の非公開指標のみ（PF別、後述）
- **方法**: フォームURL送信 → KOLがスクショ or 数値入力 → PERF_*に格納（collected_by=kol_submitted）
- **リマインド**: 1回
- **未回答時**: 社内Slackアラート → 担当者がKOLにスクショ依頼 → 手入力（collected_by=manual）
- **最終的に取得不可**: 公開指標のみで確定。PERF_PRIVATE_*のレコードが存在しない状態。

#### 6-4. インセンティブ通知
- **対象**: 投稿確認（6-2）と成績提出（6-3）の両方
- **トリガー**: 提出確認即時に自動送信

### Step 7. 公開指標の定期自動収集（API）
- **対象**: POST_MASTERの全確定投稿
- **頻度**: 週3回（火・木・土）
- **期間**: POST_MASTER確定（confirmed_at）から1ヶ月
- **格納先**: PERF_COMMON + PERF_{IG,YT,X}_EXT（collected_by=api）。TTは定期API収集対象外（Step 6のフォーム/手動で対応）
- **時系列管理**: collected_atのタイムスタンプのみ（snapshot_typeは不使用）
- ※ 非公開指標はStep 6-3のフォーム経由でPERF_PRIVATE_{IG,TT,YT}に格納（本Stepの対象外）

---

## 3. PF別 公開/非公開指標（公式ドキュメント確認済み）

2026年4月時点の公式ドキュメントに基づき確認済み。

| PF | 格納先 | API取得可（公開） | KOL/手動のみ（非公開） |
|----|--------|-------------------|----------------------|
| **IG** | PERF_COMMON + IG_EXT / PERF_PRIVATE_IG | likes(※1), comments, followers, view_count(※2) | reach, impressions, saves, shares |
| **TT** | PERF_COMMON + TT_EXT / PERF_PRIVATE_TT | likes, comments, views, shares, followers(※3) | fyp_rate, profile_views |
| **YT** | PERF_COMMON + YT_EXT / PERF_PRIVATE_YT | likes, comments, views, followers(※4) | subscribers_gained, watch_time_hours, avg_view_duration |
| **X** | PERF_COMMON + X_EXT | likes, comments, impressions, reposts, replies, quotes, bookmarks, video_views, followers | なし（PRIVATEテーブルなし・成績提出フォーム不要） |

**注記:**
- ※1 IG like_count: オーナーがhidden likesにしている場合、値が欠落（omitted）する
- ※2 IG view_count: Reels専用。有料+オーガニック。FBクロス投稿分は含まない
- ※3 TT: API自動収集不可（Section 5-2/7-4参照）。公開指標はKOLフォーム or 担当者手入力で取得
- ※4 YT subscriberCount: 3桁有効数字で丸め（切り下げ）。非表示設定時は取得不可

---

## 4. データベーススキーマ（BigQuery 16テーブル）

### 4-1. CAMPAIGN_MASTER
| カラム | 型 | 説明 |
|--------|-----|------|
| campaign_id | STRING | PK |
| campaign_name | STRING | |
| brand_name | STRING | |
| budget | FLOAT | キャンペーン予算 |
| cost_per_gift | FLOAT | 1ギフトあたりコスト |
| currency | STRING | 通貨（JPY, USD等） |
| start_date | DATE | |
| end_date | DATE | |
| status | STRING | ※スコープ外のため未定義 |
| description | STRING | |
| created_at | TIMESTAMP | |
| updated_at | TIMESTAMP | |

### 4-2. KOL_MASTER
| カラム | 型 | 説明 |
|--------|-----|------|
| kol_id | STRING | PK |
| name | STRING | |
| email | STRING | |
| language | STRING | KOLの母語（参考情報） |
| country | STRING | 通知の言語切替に使用（このカラムが言語選択の基準） |
| category | STRING | |
| tier | STRING | |
| status | STRING | ※スコープ外のため未定義 |
| ig_handle | STRING | |
| ig_account_type | STRING | business / creator / personal。Business Discovery APIはbusiness/creatorのみ対応。personalの場合IG自動収集不可 |
| ig_followers | INTEGER | 登録時点のフォロワー数 |
| tt_handle | STRING | |
| tt_followers | INTEGER | |
| yt_channel_id | STRING | |
| yt_subscribers | INTEGER | |
| x_handle | STRING | |
| x_followers | INTEGER | |
| ig_dm_url | STRING | `https://ig.me/{ig_handle}` から自動構築。DMページを直接開くディープリンク |
| x_user_id | STRING | Xの数値ID（x_handleとは別）。collect_posts初回実行時にX API User lookupで取得して保存 |
| x_dm_url | STRING | `https://x.com/messages/compose?recipient_id={x_user_id}` から自動構築 |
| tt_profile_url | STRING | `https://tiktok.com/@{tt_handle}` から自動構築。TikTokにDM直接URLは存在しないためプロフィールURL（メッセージボタンは手動クリック） |
| line_url | STRING | KOLのLINE連絡先URL（打診フォームで取得 or 手動登録。YT KOL等DM不可PFとの連絡用） |
| created_at | TIMESTAMP | |
| updated_at | TIMESTAMP | |

### 4-3. GIFTING_REQUESTS
| カラム | 型 | 説明 |
|--------|-----|------|
| request_id | STRING | PK |
| kol_id | STRING | FK → KOL_MASTER |
| campaign_id | STRING | FK → CAMPAIGN_MASTER |
| product_name | STRING | |
| hash_tag_rule | STRING | KOLに依頼するハッシュタグルール（例: 「商品名 Gif」「#商品名」）。判定エージェントの入力に使用 |
| product_sku | STRING | |
| product_cost | FLOAT | |
| quantity | INTEGER | |
| currency | STRING | |
| shipping_address | STRING | |
| status | STRING | enum後述 |
| offered_at | TIMESTAMP | 打診日時 |
| accepted_at | TIMESTAMP | 承諾日時 |
| shipped_at | DATE | 発送日 |
| tracking_number | STRING | |
| collection_start_at | DATE | shipped_at + 7日で自動セット |
| collection_end_at | DATE | collection_start_at + 3ヶ月で自動セット |
| created_at | TIMESTAMP | |
| updated_at | TIMESTAMP | |

**status enum:**
- `drafted` — 依頼作成済み、未打診
- `offered` — KOLに打診済み
- `accepted` — KOLが承諾
- `address_collected` — 住所取得済み
- `shipped` — 発送済み
- `collecting` — 投稿収集中（collection_start_atに達したら自動遷移）
- `completed` — 完了（投稿1件以上確定 かつ Step 7のPERF収集1ヶ月が終了 → オーケストレーターがPERF収集最終実行後に自動判定・遷移）
- `expired` — 3ヶ月経過、収集終了
- `declined` — KOLが辞退

※ declined / expired への遷移日時は専用カラムを持たず、`updated_at` で代替する（例: `status='declined' AND updated_at` で辞退日時を取得）。分析クエリの可読性が下がる場合は将来 `declined_at` / `expired_at` カラムを追加すること。

### 4-4. POST_RAW
| カラム | 型 | 説明 |
|--------|-----|------|
| raw_id | STRING | PK |
| kol_id | STRING | FK → KOL_MASTER |
| request_id | STRING | FK → GIFTING_REQUESTS |
| platform | STRING | ig / yt / x（TTはPOST_RAWを経由せずPOST_MASTERに直接格納。将来TT APIが商用開放された場合にttも使用） |
| platform_post_id | STRING | PF側の投稿ID（デデュプキー） |
| post_url | STRING | |
| post_text | STRING | タイトル / キャプション / 概要欄 |
| media_type | STRING | IG: FEED/REELS/CAROUSEL_ALBUM（media_product_typeベース）、TT: video、YT: video/short、X: tweet |
| posted_at | TIMESTAMP | 投稿日時 |
| match_status | STRING | enum後述 |
| ai_match_reason | STRING | 判定エージェントが出力した判定根拠テキスト（例:「商品名部分一致: 'XYZ'」）。needs_review時はSlackアラートに表示し、再アラート（3日後・10日後）でも参照するため永続保存が必要 |
| collected_at | TIMESTAMP | 収集日時 |
| expires_at | TIMESTAMP | ストーリーズ等の消失期限 |

**match_status enum:**
- `matched` — Gift合致（自動昇格 → POST_MASTER）
- `unmatched` — 非合致（POST_RAWから削除）
- `needs_review` — 要確認（人間レビュー待ち）

### 4-5. POST_MASTER
| カラム | 型 | 説明 |
|--------|-----|------|
| post_id | STRING | PK |
| kol_id | STRING | FK → KOL_MASTER |
| request_id | STRING | FK → GIFTING_REQUESTS |
| campaign_id | STRING | FK → CAMPAIGN_MASTER |
| raw_id | STRING | FK → POST_RAW（KOL提出の場合はNULL） |
| platform | STRING | ig / tt / yt / x |
| post_url | STRING | |
| post_text | STRING | |
| post_type | STRING | feed / story / reel / short / tweet 等 |
| media_type | STRING | |
| source | STRING | api_matched / kol_submitted / manual ※kol_submittedの場合はhuman_review_status=approvedを自動セット（URLバリデーションのみ実施） |
| pr_disclosed | BOOLEAN | PR表記の有無 |
| ai_match_reason | STRING | 自動判定の根拠テキスト（カラム名はai_だが実態はルールベース） |
| human_review_status | STRING | approved / rejected / pending |
| confirmed_at | TIMESTAMP | 確定日時 |
| created_at | TIMESTAMP | |

**1つのGIFTING_REQUESTSに対して複数のPOST_MASTERが紐づく（1:N）。** 同一KOLが複数PF・複数回投稿した場合、それぞれが個別のレコードとして蓄積される。

### 4-6. PERF_COMMON（公開指標・時系列）
| カラム | 型 | 説明 |
|--------|-----|------|
| perf_id | STRING | PK |
| post_id | STRING | FK → POST_MASTER |
| platform | STRING | ig / tt / yt / x |
| collected_at | TIMESTAMP | 収集日時（時系列管理はこのカラムのみ） |
| likes | INTEGER | |
| comments | INTEGER | |
| followers_at_time | INTEGER | 収集時点のフォロワー数 |
| collected_by | STRING | api / kol_submitted / manual（IG/YT/Xは基本api、TTはkol_submitted or manual） |

※ engagement_rateカラムは不採用。必要に応じてダッシュボード/クエリ側で計算する。

### 4-7〜4-10. PERF_{IG,TT,YT,X}_EXT（PF固有の公開指標）

perf_id(FK)でPERF_COMMONと1:1結合。

**PERF_IG_EXT**: view_count（Reels専用。有料+オーガニック。FBクロス投稿分は含まない）  
**PERF_TT_EXT**: views, shares  
**PERF_YT_EXT**: views  
**PERF_X_EXT**: impressions, reposts, replies, quotes, bookmarks, video_views

### 4-11〜4-13. PERF_PRIVATE_{IG,TT,YT}（非公開指標・1投稿1レコード）

post_id(FK)でPOST_MASTERと結合。KOLフォーム提出または担当者手入力で格納。  
1投稿につき1レコード（時系列ではない）。  
最終的に取得不可の場合、レコード自体が存在しない。  
Xは全指標が公開のためPRIVATEテーブルなし。

| テーブル | カラム |
|---------|--------|
| **PERF_PRIVATE_IG** | private_perf_id(PK), post_id(FK), reach, impressions, saves, shares, collected_at, collected_by |
| **PERF_PRIVATE_TT** | private_perf_id(PK), post_id(FK), fyp_rate, profile_views, collected_at, collected_by |
| **PERF_PRIVATE_YT** | private_perf_id(PK), post_id(FK), subscribers_gained, watch_time_hours, avg_view_duration, collected_at, collected_by |

collected_by: kol_submitted（KOLがフォーム提出） / manual（担当者がスクショから手入力）

### 4-14. COMM_TEMPLATE
| カラム | 型 | 説明 |
|--------|-----|------|
| template_id | STRING | PK |
| comm_type | STRING | offer / offer_reminder / thank_you / post_confirm / perf_request / reminder / incentive |
| language | STRING | ja / en / ko / zh 等 |
| subject | STRING | メール件名等 |
| body | STRING | テンプレート本文 |
| channel | STRING | email_auto / dm_manual |
| updated_at | TIMESTAMP | |

### 4-15. COMMUNICATION_LOG
| カラム | 型 | 説明 |
|--------|-----|------|
| comm_id | STRING | PK |
| kol_id | STRING | FK → KOL_MASTER |
| request_id | STRING | FK → GIFTING_REQUESTS |
| post_id | STRING | FK → POST_MASTER（該当する場合） |
| comm_type | STRING | COMM_TEMPLATEと同値 |
| channel | STRING | email_auto（メール自動送信）/ dm_manual（担当者がDMで手動送信） |
| subject | STRING | |
| comm_body | STRING | 送信時点でテンプレートを展開した実文面（フォームURL込み。担当者はこれをコピペしてDMで送信） |
| dm_url | STRING | DM送信対象の場合、該当PFのDMページURL。メール自動送信の場合はNULL |
| template_id | STRING | FK → COMM_TEMPLATE |
| scheduled_send_at | TIMESTAMP | 送信予定日時（email_auto: 9:00に自動送信、dm_manual: 担当者がこの日時までに送信すべき目安） |
| sent_at | TIMESTAMP | 実際の送信日時 |
| sent_by | STRING | email_auto→"system"、dm_manual→担当者名 |
| response_status | STRING | pending / sent / failed |
| responded_at | TIMESTAMP | |

### 4-16. SYSTEM_LOG
| カラム | 型 | 説明 |
|--------|-----|------|
| log_id | STRING | PK |
| agent_name | STRING | collector / matcher / communicator / monitor / orchestrator |
| action_type | STRING | |
| severity | STRING | info / warn / error |
| detail | STRING | |
| related_entity_type | STRING | post_raw / post_master / gifting_request 等 |
| related_entity_id | STRING | |
| created_at | TIMESTAMP | |

---

## 5. PF別 API仕様（公式ドキュメント確認済み・2026年4月時点）

### 5-1. Instagram（Graph API: Business Discovery）

- **エンドポイント**: `GET /<IG_USER_ID>?fields=business_discovery.username(<USERNAME>){media{...fields}}`
- **認証**: Facebook Login for Business (OAuth 2.0 / User access token)。APIキー不可
- **必要権限**: `instagram_basic`, `instagram_manage_insights`, `pages_read_engagement`。Business Manager経由なら `ads_management` or `ads_read` も必要
- **Advanced Access**: 自社管理外のアカウントを扱う場合に必要
- **対象制約**: Instagram Business/Creatorアカウントのみ。Age-gated（年齢制限）アカウントは取得不可
- **Rate limit**: Platform Rate Limits（具体値非公開。X-App-Usageヘッダで使用率確認）
- **料金**: 無料（Meta Graph APIの利用料金はなし）
- **投稿発見時の注意**:
  - media_typeはIMAGE/VIDEO/CAROUSEL_ALBUMのみ返却。Reel/Story判別には `media_product_type`（FEED/STORY/REELS/AD）の併用が必須
  - 他人のStoryはBusiness Discovery経由で取得不可
  - captionの@メンションは管理権限がないと除外される
- **成績指標の注意**:
  - like_count: オーナーがhidden likesにしている場合は値が欠落（omitted）
  - view_count: Reels専用。有料+オーガニック。FBクロス投稿分は含まない
  - reach/impressions/saves/shares: GET /insights 領域のため、KOL本人のOAuthなしでは取得不可

### 5-2. TikTok（Research API vs Display API）

**Research API（商用利用不可）:**
- **認証**: Client Credentials（`research.data.basic`スコープ）
- **利用資格**: 非営利の学術研究者のみ。Advertiser/Commercial userは対象外と明記
- **エンドポイント**: `POST /v2/research/video/query/`
- **取得可能フィールド**: video_id, video_description, create_time, like_count, comment_count, share_count, view_count, hashtag_names, username 等
- **Rate limit**: 1,000リクエスト/日、100レコード/リクエスト（最大100,000レコード/日）
- **データ鮮度**: 新規投稿反映に最大48h、統計更新に最大10日の遅延
- **結論: 商用利用不可のため本システムでは使用不可**

**Display API（KOL本人のOAuth必須）:**
- **認証**: ユーザーOAuth（`video.list` スコープ等。フォロワー数取得は `user.info.stats` スコープ）
- **エンドポイント**: `POST /v2/video/list/`（動画一覧）、`GET /v2/user/info/`（ユーザー情報）
- **取得可能フィールド**: video_id, title, video_description, duration, share_url, like/comment/share/view count
- **hashtag_names**: Display APIでは取得不可（descriptionからのテキスト抽出で対応）
- **Rate limit**: 公式ドキュメントに具体値の記載なし
- **料金**: 無料（OAuth認証ベース）
- **結論: KOL本人のOAuth取得は現実的でないため、TikTokはAPI自動収集の対象外。投稿確認フォーム（KOLに投稿URL+公開指標を送ってもらう）or 担当者手動確認で対応（Section 7-4参照）**

### 5-3. YouTube（Data API v3）

- **取得フロー**: `channels.list`（uploads playlist ID取得）→ `playlistItems.list`（動画列挙）→ `videos.list`（詳細+統計）
- **認証**: APIキーのみで全公開データ取得可（OAuth不要）
- **Quota**: 10,000 units/日（デフォルト）。playlistItems.list=1 unit、videos.list=1 unit、channels.list=1 unit
- **料金**: 無料（Quota内であれば）。Quota拡張申請も可能
- **注意事項**:
  - video_url: 公式フィールドなし。videoIdから `youtube.com/watch?v={id}` で構築
  - Shorts判定: APIにisShortフィールドなし。duration（ISO 8601）+ URL確認（`/shorts/{id}`）のヒューリスティック
  - subscriberCount: 3桁有効数字で丸め（切り下げ）。非表示設定時は取得不可
  - subscribers_gained / watch_time / avgViewDuration: YouTube Analytics API（本人OAuth `yt-analytics.readonly` スコープ）でのみ取得可

### 5-4. X / Twitter（API v2）

- **エンドポイント**: `GET /2/users/:id/tweets`（User posts timeline）
- **認証**: Bearer Token（App-Only）で他人の公開投稿・公開指標すべて取得可
- **料金**: Pay-per-usage（従量課金制、クレジット購入制）。サブスクリプション制ではない。具体的な単価は開発者コンソールで確認
- **24h Dedup**: 同一リソースの24時間以内（UTC）の再取得は課金対象外
- **Rate limit**: 10,000リクエスト/15分 per app（Bearer Token）。ユーザー情報取得（`GET /2/users/:id`）は300リクエスト/15分
- **月間上限**: 2,000,000 Post reads/月
- **必要パラメータ**:
  - `tweet.fields=id,text,created_at,public_metrics`
  - `expansions=attachments.media_keys`
  - `media.fields=type,public_metrics`（video_viewsは`media.public_metrics.view_count`）
  - `user.fields=public_metrics`（followers_countは`user.public_metrics.followers_count`）
- **tweet_url**: 公式フィールドなし。`{username}/status/{id}`で構築
- **non_public_metrics / organic_metrics / promoted_metrics**: User context（本人認可）が必要。Bearer Tokenでは取得不可

---

## 6. 自動処理エージェント構成

全てルールベース（LLM/機械学習は不使用）。「エージェント」は「自律的に定期実行されるプログラム」の意味。

### 6-1. 4エージェント + オーケストレーター

| エージェント | 責務 | 詳細設計 |
|-------------|------|---------|
| **収集エージェント** | PF別APIで投稿取得、POST_RAW格納、デデュプ | Section 7で設計済み |
| **判定エージェント** | 商品名+時期整合性でGift合致判定、3分類出力 | Section 8で設計済み |
| **通知エージェント** | DM手動(打診/打診リマインド/投稿確認)+メール自動(お礼/成績提出/リマインド/インセンティブ) | Section 9で設計済み |
| **監視エージェント** | API変更/エラー率検知、軽微→自動修正、重大→人間承認（ルールベース、LLM不使用） | Section 11で設計済み |
| **オーケストレーター** | スケジューリング/状態管理/エラーハンドリング/SYSTEM_LOG（純粋なスケジューラー+状態管理マシン） | Section 10で設計済み |

### 6-2. 人間介入ポイント（5箇所）

1. **DM送信** — 打��/打診リマインド/投稿確認をDM送信リスト（スプレッドシート）からKOLにDMで連絡
2. **Gift合致レビュー** — needs_review投���の承認/却下（Slack）
3. **重大変更の���認** — 監視エージェン��が検知した重大変更への修正案承認（Slack）
4. **未提出KOLフォロー** — ���限後の手動対応（スクショ依頼 → PERF手入力）
5. **投稿の定性評価** — トーン・PR表記の確認

---

## 7. 収集エージェント詳細設計（Phase 2）

### 7-1. PFごとの投稿取得フロー（Step 5）

**Instagram（Business Discovery API）:**
1. `GET /<IG_USER_ID>?fields=business_discovery.username(<KOL>){media{id,permalink,caption,media_type,media_product_type,timestamp,like_count,comments_count}}`
2. 前回収集済みのplatform_post_id（=media id）と比較 → 新規投稿のみPOST_RAWに格納
3. POST_RAW.media_type には `media_product_type` の値（FEED/REELS）を格納。CAROUSEL_ALBUMの場合は `media_type` の値をそのまま使用
4. StoryはAPI取得不可のため自動収集対象外（KOLフォーム提出でのみ対応）

**TikTok（API自動収集不可 → フォーム/手動のみ）:**
- Research APIは商用不可、Display APIはKOL本人のOAuth必須（現実的に取得不可）のため、TikTokはAPI自動収集の対象外
- 投稿の発見: Step 6-2の投稿確認フォームでKOLに投稿URLを教えてもらう or 担当者が手動確認→POST_MASTERに直接登録（source=kol_submitted or manual）
- 公開指標: 投稿確認フォームでURL+公開指標（likes, comments, views, shares）も一緒に送ってもらう → PERF_COMMON + PERF_TT_EXT（collected_by=kol_submitted）。未回答時は担当者が投稿ページを目視確認→手入力（collected_by=manual）
- POST_RAWを経由しない（API収集→判定のフローがないため）

**YouTube（Data API v3 / APIキーのみ）:**
1. `playlistItems.list`（playlistId=UU{channel_id}）で最新動画一覧を取得（1 quota unit）
2. 新規videoIdをバッチで `videos.list`（part=snippet,contentDetails,statistics、最大50件）に投げる（1 quota unit）
3. Shorts判定: `contentDetails.duration` <= 60s かつ `https://youtube.com/shorts/{videoId}` へのHEADリクエストが200
4. POST_RAWに格納。video_urlは `youtube.com/watch?v={videoId}` で構築

**X（API v2 / Bearer Token）:**
1. 初回実行時: KOL_MASTER.x_user_idが空の場合、`GET /2/users/by/username/{x_handle}` でユーザー数値IDを取得→KOL_MASTER.x_user_id/x_dm_urlを保存
2. `GET /2/users/:id/tweets` で最新ツイートを取得（`since_id`で前回取得の最新tweet_id以降のみ差分取得）
3. `tweet.fields=id,text,created_at,public_metrics`、`expansions=attachments.media_keys`、`media.fields=type,public_metrics`
4. POST_RAWに格納。tweet_urlは `x.com/{username}/status/{id}` で構築

### 7-2. 公開指標の取得フロー（Step 7）

POST_MASTERに確定済みの投稿に対して、confirmed_atから1ヶ月間、週3回（火・木・土）実行。

**IG:** Business Discovery APIで同一media idの `like_count`, `comments_count` を再取得 + `followers_count`。Reelsの場合は `view_count` も取得。→ PERF_COMMON + PERF_IG_EXT
**TT:** API自動収集不可。投稿確認フォーム or 担当者手入力で公開指標を取得済み（Step 6-2で一括対応）。定期収集の対象外
**YT:** `videos.list`（part=statistics）で再取得 + `channels.list`（part=statistics）でsubscriberCount → PERF_COMMON + PERF_YT_EXT
**X:** `GET /2/tweets/:id`（tweet.fields=public_metrics）で再取得 + user.public_metrics → PERF_COMMON + PERF_X_EXT。24h Dedupルールを活用し、同日中の重複取得を避けることでコスト最適化

### 7-3. スケジューリング設計

- **投稿発見（Step 5）**: 月・水・金の早朝（JST 6:00）に全KOLを一括実行
- **成績収集（Step 7）**: 火・木・土の早朝（JST 6:00）に全確定投稿を一括実行
- **投稿発見と成績収集を別日にする理由**: Rate limit分散。特にIGのPlatform Rate Limitは具体値非公開のため、同日に両方を叩くとリスクがある
- **KOL数が増えた場合**: バッチを時間帯ごとに分割（例: 6:00〜8:00の間に100KOLを10分割で10KOLずつ）
- **X固有**: X APIの24h Dedupルール（同一リソースの24時間以内の再取得は課金対象外）により、Step 5とStep 7が仮に同日実行になった場合でも課金は1回分。なお現行スケジュール（Step 5: 月水金、Step 7: 火木土）では隣接日実行となりUTC換算でほぼ24時間差になるため、24h Dedup窓の適用可否はT7（技術設計書 Section 10 未確定事項）で実測確認すること

### 7-4. TikTokの収集方針

TikTokはAPI自動収集が不可能なため、以下の手動ルートで対応:
- **投稿の発見+公開指標**: Step 6-2の投稿確認フォームでKOLにURL+公開指標を送ってもらう。未回答なら担当者が手動確認
- **非公開指標**: Step 6-3の成績提出フォームでKOLに送ってもらう。未回答なら担当者がスクショ依頼→手入力
- **Step 5の自動収集ループ（月水金）ではTikTokはスキップ**
- **Step 7の定期成績収集（火木土）でもTikTokはスキップ**
- TikTokの投稿確認依頼は、他PFの「4週間未発見」とは異なり、**全TikTok KOLに対してcollection_start_at到達時点で即座に送信**（APIで見つかる可能性がゼロのため待つ意味がない）

---

## 8. 判定エージェント詳細設計（Phase 2）

### 8-1. 判定ロジック

収集エージェントがPOST_RAWに格納した投稿に対して、以下のルールで3分類する。

**入力:**
- POST_RAW.post_text（キャプション / タイトル / 説明文）
- POST_RAW.posted_at（投稿日時）
- GIFTING_REQUESTS.product_name（商品名）
- GIFTING_REQUESTS.shipped_at（発送日）
- Step 3で伝達したハッシュタグルール（例: 「商品名 Gif」「#商品名」等）

**ルール:**

| 条件 | 判定 |
|------|------|
| post_textに商品名 or 指定ハッシュタグが含まれる **かつ** posted_atがshipped_at以降 | **matched** → POST_MASTERに自動昇格（※昇格時の変換ルール後述） |
| post_textに商品名もハッシュタグも含まれない **かつ** posted_atがshipped_at以降 | **unmatched** → POST_RAWから削除 |
| 商品名の部分一致あり（表記揺れ・略称等）**または** 商品カテゴリに関連するキーワードあり **だが** 完全一致ではない | **needs_review** → Slackアラート → 人間レビュー |
| posted_atがshipped_atより前 | **unmatched**（発送前の投稿は対象外） |

**商品名マッチングの具体ロジック:**
1. 完全一致チェック（product_name そのまま）
2. 指定ハッシュタグチェック（Step 3で伝達したルール通りのハッシュタグ）
3. 部分一致チェック（product_nameを含む、大文字小文字無視）→ 部分一致のみの場合は needs_review
4. 将来的にはLLMベースの意味的マッチングに拡張可能（Phase E（E-1）で検討）

**POST_RAW → POST_MASTER昇格時の変換ルール:**
- POST_RAW.media_type → POST_MASTER.post_type の対応: FEED→feed、REELS→reel、CAROUSEL_ALBUM→carousel、video(TT)→video、video(YT)→video、short(YT)→short、tweet(X)→tweet
- POST_RAW.media_type → POST_MASTER.media_type はそのままコピー
- POST_RAW.post_text → POST_MASTER.post_text はそのままコピー
- source = api_matched、human_review_status = approved、confirmed_at = now()

### 8-2. needs_review → Slackフロー

1. 判定エージェントが needs_review を出力
2. Slackの専用チャンネル（例: #gifting-review）にメンション付きアラート送信
   - 内容: KOL名、PF、投稿URL、post_textの抜粋、判定理由（ai_match_reason）
3. 担当者がSlack上で「承認」or「却下」をリアクション or ボタンで回答
4. 承認 → POST_MASTER昇格（human_review_status=approved）
5. 却下 → POST_RAW.match_status=unmatched に更新（レコードはexpires_atまで残留）
6. **初回アラートから3日間レビューなし** → 同チャンネルに再アラート送信
7. **初回アラートから10日間レビューなし** → 最終アラート送信（計2回まで）
8. **初回アラートから11日後もレビューなし**（`NEEDS_REVIEW_EXPIRE_DAYS=11`）→ `POST_RAW.match_status=unmatched` に自動更新（Slack通知なし、SYSTEM_LOG記録）。万が一の取りこぼしはStep 6-2の投稿確認フォームでカバー

### 8-3.「APIで未発見」の判断タイミングと投稿確認依頼

- **判断タイミング**: collection_start_atから**4週間後**に、POST_MASTERに1件もレコードがないKOLを「未発見」と判定
- **理由**: 4週間あれば週3回の収集で12回APIを叩いている。それでも見つからないなら自動検知は困難
- **後続アクション**: 通知エージェントが投稿確認依頼（Step 6-2）を送信
- **4週間待たずに見つかった場合**: 通常のmatched/needs_reviewフローで処理（投稿確認依頼は送信しない）

---

## 9. 通知エージェント + フォーム詳細設計（Phase 3）

### 9-1. フォーム基盤

**Google Forms + Apps Script** を採用。
- GASからBigQueryへ直接INSERT（中継サーバー不要）
- GASの認証: スクリプトオーナーのGoogleアカウントOAuth（GASはスクリプトを作成・デプロイしたGoogleアカウントの権限でBQに書き込む）。本番運用では退職・権限変更リスクを避けるため、GAS実行用の専用Googleアカウントまたはサービスアカウントキーを使用すること（詳細はA-3-2で決定）
- コストゼロ
- 多言語対応はフォームをlanguage別に複製して対応

### 9-2. 通知チャネル

通知種別により2つのチャネルを使い分ける。

**dm_manual（担当者がDMで手動送信）:**
- 対象: offer(打診), offer_reminder(打診リマインド), post_confirm(投稿確認依頼)
- 理由: 初回打診・フォローは人間関係構築が重要。自動メールだと無視されやすい
- フロー: 通知エージェントがメッセージ生成→COMMUNICATION_LOGにpendingでINSERT→DM送信リスト（スプレッドシート）に表示→担当者がDM URLクリック→comm_bodyコピペ→送信
- DM URL: IG=`ig.me/{handle}`, X=`x.com/messages/compose?recipient_id={id}`, TT=`tiktok.com/@{handle}`（プロフィール→メッセージボタンの2ステップ）, YT=line_url

**email_auto（9:00にメール自動送信）:**
- 対象: thank_you(お礼), perf_request(成績提出依頼), reminder(リマインド), incentive(インセンティブ)
- 理由: 定型通知。自動送信で十分
- フロー: 通知エージェントがメッセージ生成→COMMUNICATION_LOGにpendingでINSERT(scheduled_send_at=9:00)→9:00のprocess_pending_notificationsジョブでSendGrid経由一括送信
- 宛先: KOL_MASTER.email（打診フォームで取得）

### 9-3. フォーム設計（3種類）

#### A. 打診フォーム（Step 3 / comm_type=offer）

| フィールド | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| request_id | hidden | - | URLパラメータで埋め込み |
| kol_id | hidden | - | 同上 |
| response | 選択 | 必須 | 承諾する / 辞退する |
| email | テキスト | 必須 | メール自動送信用。承諾・辞退どちらでも入力 |
| line_url | テキスト | 任意 | LINE連絡先URL（YT KOL等DM不可PFとの連絡用） |
| shipping_name | テキスト | 承諾時必須 | 配送先氏名 |
| shipping_address | テキスト | 承諾時必須 | 配送先住所 |
| shipping_phone | テキスト | 承諾時必須 | 配送先電話番号 |

**BQ連携:**
- 承諾 → GIFTING_REQUESTS: status=accepted → address_collected、accepted_at=now()、shipping_address更新
- 辞退 → GIFTING_REQUESTS: status=declined
- 共通 → KOL_MASTER.email更新、KOL_MASTER.line_url更新（入力があれば）

※ TikTokはAPI自動収集対象外のためOAuth連携は不要（Section 7-4参照）

#### B. 投稿確認フォーム（Step 6-2 / comm_type=post_confirm）

| フィールド | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| request_id | hidden | - | URLパラメータで埋め込み |
| kol_id | hidden | - | 同上 |
| posted | 選択 | 必須 | 投稿した / まだ投稿していない |
| platform | 選択 | 投稿時必須 | IG / TikTok / YouTube / X（複数回答可） |
| post_url | テキスト | 投稿時必須 | 投稿のURL（PFごとに1つ） |
| posted_at | 日付 | 投稿時必須 | 投稿日 |

**BQ連携:**
- 投稿した → POST_MASTERにINSERT（source=kol_submitted、human_review_status=approved自動セット）
- まだ投稿していない → COMMUNICATION_LOGに回答記録のみ。以降はStep 5の自動収集ループで引き続き監視。collection_end_atまでに投稿が見つからなければexpired扱い

**バリデーション:**
- post_urlのドメインが instagram.com / tiktok.com / youtube.com / x.com であること
- post_urlにアクセスして200が返ること（GAS UrlFetchAppで確認）
- 選択したplatformとpost_urlのドメインが一致すること

#### C. 成績提出フォーム（Step 6-3 / comm_type=perf_request）

PFごとに別フォーム。全数値フィールドは任意。ただし「最低1項目入力 or スクショアップロード」のバリデーションあり。

**IG用:**
post_id(hidden), kol_id(hidden), reach(数値), impressions(数値), saves(数値), shares(数値), screenshot(ファイル)
→ PERF_PRIVATE_IG にINSERT（collected_by=kol_submitted）

**TT用:**
post_id(hidden), kol_id(hidden), fyp_rate(数値%), profile_views(数値), screenshot(ファイル)
→ PERF_PRIVATE_TT にINSERT（collected_by=kol_submitted）

**YT用:**
post_id(hidden), kol_id(hidden), subscribers_gained(数値), watch_time_hours(数値), avg_view_duration(テキスト 例:2:34。GASがMM:SS形式を秒数（FLOAT）に変換してBQに格納。例: "2:34" → 154.0）, screenshot(ファイル)
→ PERF_PRIVATE_YT にINSERT（collected_by=kol_submitted）

### 9-4. 通知テンプレート（7種）

| # | comm_type | チャネル | トリガー | 概要 |
|---|-----------|---------|---------|------|
| 1 | **offer** | dm_manual | GIFTING_REQUESTS.status=offered | Gifting打診。商品説明+打診フォームURL+ハッシュタグルール |
| 2 | **offer_reminder** | dm_manual | offer送信1週間後、未回答KOL | 打診リマインド。2週間未回答→status=declined自動遷移 |
| 3 | **thank_you** | email_auto | POST_MASTER.human_review_status=approved | お礼メール。投稿への感謝 |
| 4 | **post_confirm** | dm_manual | IG/YT/X: collection_start_at+4週後。TT: collection_start_at到達時 | 投稿確認依頼+投稿確認フォームURL |
| 5 | **perf_request** | email_auto | POST_MASTER.confirmed_at+2週後（IG/TT/YTのみ） | 成績提出依頼+PF別成績提出フォームURL |
| 6 | **reminder** | email_auto | post_confirm/perf_request送信後、未回答KOL | リマインド（タイミングは下記） |
| 7 | **incentive** | email_auto | KOLがpost_confirm or perf_requestフォーム提出直後 | 優先選定通知。次回キャンペーンの優先案内 |

全テンプレート共通: KOL_MASTER.countryに基づき言語切替、COMMUNICATION_LOGに送信記録

### 9-5. リマインドタイミング

| 通知種別 | 初回送信 | リマインド1回目 | リマインド2回目 | 未回答時の最終対応 |
|---------|---------|---------------|---------------|-----------------|
| **打診(offer)** | status=offered時 | 1週間後 | なし | 2週間未回答→status=declined自動遷移 |
| **投稿確認(post_confirm)** | collection_start_at+4週 | 送信2週後 | collection_end_at 1週前 | 期限後→社内Slackアラート→手動フォロー |
| **成績提出(perf_request)** | confirmed_at+2週 | 送信2週後 | なし | 未回答→社内Slackアラート→担当者スクショ依頼→手入力 or NULL確定 |

### 9-6. テンプレート展開とフォームURL生成

通知エージェントが通知生成時に以下の処理を行う（dm_manual/email_auto共通）:

1. COMM_TEMPLATEからcomm_type + languageでテンプレートを取得
2. テンプレート内のプレースホルダー（KOL名、商品名、ハッシュタグルール等）を実データで置換
3. フォームURLにkol_id/request_id/post_idをURLパラメータとして付与（例: `?entry.123=KOL_001&entry.456=REQ_001`）→ Google FormsのhiddenフィールドにKOL側の入力なしで事前セットされる
4. COMMUNICATION_LOGにINSERT:
   - comm_body: 展開済みの文面（フォームURL込み）
   - channel: email_auto or dm_manual（COMM_TEMPLATEのchannel値に従う）
   - dm_url: dm_manualの場合、KOL_MASTERからPFに応じたDM URLを取得（IG→ig_dm_url, X→x_dm_url, TT→tt_profile_url, YT→line_url）。email_autoの場合はNULL
   - scheduled_send_at: email_autoは当日9:00、dm_manualは条件に応じた送信目安日時
   - response_status: pending

**チャネル別の後続処理:**
- **email_auto**: 9:00のprocess_pending_notificationsジョブがpending+email_autoのレコードをSendGrid経由で一括送信→sent_at更新→response_status=sent
- **dm_manual**: メール送信はしない。DM送信リスト（スプレッドシート）に自動表示される。担当者がDM URLクリック→comm_bodyコピペ→PFのDMで送信→スプレッドシートで送信済みチェック→response_status=sent, sent_by=担当者名に更新

### 9-7. 担当者向けDM送信リスト

COMMUNICATION_LOG(channel=dm_manual, response_status=pending)のレコードを担当者が確認・送信するためのスプレッドシート。GASでBQと自動同期。

**表示カラム:**

| カラム | データソース | 説明 |
|--------|------------|------|
| KOL名 | KOL_MASTER.name | |
| PF | KOL_MASTERのhandle有無から判定 | IG/TT/X/YT |
| 通知種別 | COMMUNICATION_LOG.comm_type | offer/offer_reminder/post_confirm |
| 送信予定日 | COMMUNICATION_LOG.scheduled_send_at | この日までに送信すべき目安 |
| メッセージ本文 | COMMUNICATION_LOG.comm_body | コピペ用。フォームURL込み |
| DM URL | COMMUNICATION_LOG.dm_url | クリックでPFのDM画面が開く |
| 送信済み | COMMUNICATION_LOG.response_status | pending→担当者がsentに更新 |

**担当者のワークフロー:**
1. スプレッドシートを開く
2. 「送信予定日」が今日以前のpending行を確認
3. 「DM URL」をクリック → PFのDM画面が開く
   - IG: ig.meリンクでDM画面直接
   - X: x.comリンクでDM作成画面直接
   - TT: プロフィールページが開く → 「メッセージ」ボタンを手動クリック（DM直接URLが存在しないため）
   - YT: LINEのURLが開く
4. 「メッセージ本文」をコピペ → 送信
5. スプレッドシートの「送信済み」をsentに変更 → GASがCOMMUNICATION_LOG.response_status=sent, sent_by=担当者名, sent_at=now()に更新

### 9-8. TikTok投稿確認フォームの補足

TikTokはAPI自動収集が不可能なため、投稿確認フォーム（Section 9-3B）で投稿URLだけでなく公開指標も一緒に収集する。

**TikTok KOLの投稿確認フォームに追加する入力欄:**
- likes(数値), comments(数値), views(数値), shares(数値), followers(数値)
- ※ 他PF（IG/YT/X）の投稿確認フォームにはこれらの欄は不要（API自動収集で取れるため）

**BQ連携:**
- 投稿URL → POST_MASTERにINSERT（source=kol_submitted）
- likes/comments/views/shares → PERF_COMMON（followers_at_time含む） + PERF_TT_EXTにINSERT（collected_by=kol_submitted）
- 一度の提出で投稿確定+公開指標格納が同時に完了

**担当者が手動確認する場合:**
- TikTokの投稿ページ+プロフィールからlikes/comments/views/shares/followersを確認
- これを目視で確認しPOST_MASTER（source=manual）+ PERF_COMMON（followers_at_time含む） + PERF_TT_EXT（collected_by=manual）に手入力

---

## 10. オーケストレーター詳細設計（Phase 4）

オーケストレーターは純粋なスケジューラー+状態管理マシン（ルールベース）。
ジョブの起動順序制御、GIFTING_REQUESTSのstatus自動遷移、エラーハンドリングを担当。

### 10-1. 実行基盤

**Cloud Scheduler + Cloud Run Jobs**
- Cloud SchedulerがcronでCloud Run Jobsを起動
- Cloud Run Jobsはタイムアウト最大1時間（Rate limit待ちに対応可能）
- ジョブ間の依存はチェーン実行（ジョブAの完了コールバックでジョブBを起動）
- GCPネイティブでBQとの親和性が高い
- 将来KOL数が大幅に増えたらCloud Composer（Airflow）に移行検討

### 10-2. ジョブ一覧

**週次バッチ（月水金）:**

| ジョブ名 | 時刻 | 担当 | 内容 | 依存 |
|---------|------|------|------|------|
| collect_posts | 6:00 JST | 収集 | 全collectingステータスのKOLの投稿をIG/YT/XのみPF別APIで取得→POST_RAW。※IG:Business/Creatorアカウントのみ対象。TTはAPI不可のためスキップ（Section 7-4参照） | なし（Schedulerが起動） |
| judge_posts | collect_posts完了後 | 判定 | POST_RAW内の未判定レコードを3分類→昇格/削除/アラート | collect_postsに依存 |
| send_thank_you | judge_posts完了後 | 通知 | 新規approved投稿があればお礼メール送信 | judge_postsに依存 |

**週次バッチ（火木土）:**

| ジョブ名 | 時刻 | 担当 | 内容 | 依存 |
|---------|------|------|------|------|
| collect_perf | 6:00 JST | 収集 | 全確定投稿（confirmed_at+1ヶ月以内）の公開指標を再取得→PERF_COMMON+EXT | なし（独立実行） |

**日次バッチ:**

| ジョブ名 | 時刻 | 担当 | 内容 | 依存 |
|---------|------|------|------|------|
| check_status_transitions | 0:00 JST | オーケストレーター | GIFTING_REQUESTS全件のstatus自動遷移を判定 | なし |
| check_unfound | 0:00 JST | オーケストレーター | collection_start_at+4週経過(IG/YT/X) or collection_start_at到達(TT) かつ POST_MASTER 0件のKOLを特定→COMMUNICATION_LOGにpost_confirm INSERTのみ（channel=dm_manual, response_status=pending）。メール/DM送信はしない | なし |
| send_perf_request | 0:00 JST | 通知 | confirmed_at+2週経過 かつ PERF_PRIVATE未作成の投稿を特定→COMMUNICATION_LOGにperf_request INSERTのみ（channel=email_auto, scheduled_send_at=当日9:00, response_status=pending）。メール送信は9:00のprocess_pending_notificationsで実行 | なし |
| check_needs_review_timeout | 0:00 JST | オーケストレーター | needs_reviewの放置を検知（初回アラートから起算: 3日後→再アラート、10日後→最終アラート、10日後以降レビューなし→自動unmatched） | なし |
| process_pending_notifications | 9:00 JST | 通知 | COMMUNICATION_LOG(channel=email_auto, response_status=pending)を一括送信。dm_manual対象はスプレッドシートに表示されるだけ（送信しない） | なし |

**リアルタイム（イベント駆動）:**

| ジョブ名 | トリガー | 担当 | 内容 |
|---------|---------|------|------|
| send_incentive | GAS onFormSubmit → Webhook | 通知 | フォーム提出直後にインセンティブ通知 |

### 10-3. 依存グラフ

```
【月水金 6:00】
  Scheduler → collect_posts → judge_posts → send_thank_you
                                               ↑チェーン実行

【火木土 6:00】
  Scheduler → collect_perf（独立）

【日次 0:00】
  Scheduler → check_status_transitions（独立）
           → check_unfound（COMMUNICATION_LOGにINSERTまで一括処理）
           → send_perf_request（独立）
           → check_needs_review_timeout（独立）

【日次 9:00】
  Scheduler → process_pending_notifications（独立。email_auto+pendingのみ一括送信）

【リアルタイム】
  GAS Webhook → send_incentive
```

### 10-4. status自動遷移ルール

check_status_transitionsジョブが日次0:00に全GIFTING_REQUESTSをスキャンし、以下を実行:

| 現status | 遷移先 | 条件 |
|----------|--------|------|
| shipped | **collecting** | collection_start_at ≦ 当日 |
| offered | **declined** | offered_at + 14日 ≦ 当日 かつ 打診フォーム未回答 |
| collecting | **expired** | collection_end_at ≦ 当日 |
| collecting | **completed** | POST_MASTERに1件以上 かつ 全確定投稿の最新confirmed_at + 1ヶ月 ≦ 当日（PERF収集完了） |

※ completedとexpiredの両方の条件を満たす場合はcompletedを優先（投稿があった場合は成功扱い）

### 10-5. エラーハンドリング

| エラー種別 | 対応 | リトライ |
|-----------|------|---------|
| API Rate limit超過 | 指数バックオフ（1分→2分→4分）で待機後リトライ。SYSTEM_LOG(warn) | 最大3回 |
| APIトークン期限切れ | トークンリフレッシュ→リトライ。リフレッシュ失敗→Slackアラート(#gifting-system-alert) | 1回 |
| API 5xxエラー | リトライ。3回失敗→そのKOL/投稿をスキップして次へ。SYSTEM_LOG(error) | 最大3回 |
| BQ書き込みエラー | リトライ。3回失敗→ジョブ停止→Slackアラート | 最大3回 |
| 判定エージェント例外 | そのPOST_RAWをneeds_reviewに設定→Slackアラート。他レコードの処理は継続 | なし |
| メール送信失敗 | リトライ。失敗→COMMUNICATION_LOG.response_status=failed。次回process_pending_notificationsで再送対象 | 最大2回 |
| ジョブタイムアウト | SYSTEM_LOG(error)→Slackアラート。次回スケジュールで未処理分から再開（各ジョブは処理済みレコードを記録） | 自動（次回実行） |

### 10-6. SYSTEM_LOG記録ルール

| severity | 記録内容 |
|----------|---------|
| **info** | ジョブ開始/完了、処理件数サマリ（例: 「collect_posts完了: IG 45件, YT 8件, X 30件」） |
| **warn** | Rate limit待機発生、hidden likesで値欠落、IG personalアカウントスキップ |
| **error** | API認証失敗、BQ書き込み失敗、ジョブタイムアウト、判定例外 |

---

## 11. 監視エージェント詳細設計（Phase 5）

監視エージェントは、収集/判定/通知/オーケストレーターが正常に動いている前提の上で、
**「何かが壊れたとき」に気づいて対処する**役割。API仕様変更の検知と自動/手動修正を担当。

### 11-1. 監視対象と検知ロジック

| # | 監視対象 | 検知方法 | 閾値 | チェックタイミング |
|---|---------|---------|------|-----------------|
| **M1** | API応答エラー率の上昇 | collect_posts/collect_perfの実行ごとに、PF別のHTTPエラー率（4xx/5xx）を集計 | 直近3回の平均エラー率 > 20% | 各ジョブ実行後 |
| **M2** | 取得件数の急減 | collect_postsの実行ごとに、PF別の取得投稿件数を前回と比較 | 前回比50%未満に急減 | 各ジョブ実行後 |
| **M3** | API認証の連続失敗 | トークンリフレッシュの失敗を検知 | 2回連続失敗 | リアルタイム（エラーハンドリング内） |
| **M4** | PERF収集のデータ欠損 | collect_perfの実行後、取得できたpost_id数 vs 対象post_id数を比較 | 取得率 < 80% | 各ジョブ実行後 |
| **M5** | フォームバリデーション失敗率 | GASのバリデーションで弾かれた提出の割合 | 直近1週間で > 30% | 日次 |

### 11-2. 軽微/重大の判定基準

**自動判定ルール:**

| 条件 | 判定 |
|------|------|
| 異常が1PFのみ かつ 初検知から24時間以内 | **軽微** |
| 異常が1PFのみ かつ 3日以上継続 | **軽微→重大に自動昇格** |
| 異常が2PF以上で同時発生 | **重大** |
| API認証の連続失敗（M3） | **即座に重大** |

### 11-3. 軽微→自動修正アクション

人間の承認なしでシステムが自動で行う修正。全てSYSTEM_LOG(info)に記録。

| # | アクション | 条件 |
|---|-----------|------|
| **F1** | リトライ間隔の拡大 | エラー率上昇時に指数バックオフの初期値を1分→5分に引き上げ |
| **F2** | バッチ分割の縮小 | Rate limit超過頻発時に1バッチあたりのKOL数を自動的に半減 |
| **F3** | トークン自動リフレッシュ | 認証エラー時にリフレッシュトークンで再取得（1回のみ） |
| **F4** | スキップ&次回再試行 | 特定KOL/投稿でのみエラーが発生する場合、スキップして次のジョブで再試行 |

### 11-4. 自動修正の禁止事項

以下は必ず人間の承認が必要。システムが勝手に行ってはならない。

| # | 禁止事項 | 理由 |
|---|---------|------|
| **X1** | APIエンドポイントURLの変更 | 間違ったURLでデータが壊れる |
| **X2** | APIパラメータ（取得フィールド）の変更 | DBスキーマとの整合性が崩れる |
| **X3** | 認証方式の変更 | セキュリティに関わる |
| **X4** | スケジューリング頻度の変更（週3回→週1回等） | ビジネス要件に影響 |
| **X5** | 新しいPFの追加/既存PFの削除 | テーブル設計の変更が伴う |

### 11-5. 重大→人間承認フロー

1. 監視エージェントが重大判定
2. Slack #gifting-system-alert に詳細レポート送信:
   - 異常の内容（どのPF、どのエンドポイント、いつから、エラー内容）
   - 影響範囲（何件のKOL/投稿に影響しているか）
   - 修正案を1〜3個提示（ルールベースで定型の選択肢を生成）
     - 例:「IG APIのエラー率が3日間20%超。(A) 24時間収集停止して状況を見る (B) Rate limit対策としてバッチサイズを1/4に縮小 (C) 手動調査を開始」
3. 担当者がSlack上でボタンで選択 or テキストでカスタム指示
4. 承認された修正を適用 → SYSTEM_LOG(info)記録 → 該当ジョブ再開
5. カスタム指示の場合 → 担当者が手動で対応 → 完了報告をSlackで送信

**修正案の生成はルールベース（LLMは使わない）。** 異常パターンごとに定型の選択肢テンプレートを用意。

### 11-6. 監視ジョブ（Section 10に追加）

| ジョブ名 | 時刻 | 担当 | 内容 | 依存 |
|---------|------|------|------|------|
| monitor_api_health | collect_posts/collect_perf完了後 | 監視 | M1〜M4のチェック。軽微→自動修正(F1〜F4)、重大→Slackアラート | collect_posts or collect_perfに依存 |
| monitor_forms | 日次 0:00 JST | 監視 | M5のチェック。バリデーション失敗率が高ければSlackアラート | なし |

**依存グラフへの追加:**
```
【月水金 6:00】
  Scheduler → collect_posts → judge_posts → send_thank_you
                    ↓
              monitor_api_health（collect_posts完了後に実行）

【火木土 6:00】
  Scheduler → collect_perf
                    ↓
              monitor_api_health（collect_perf完了後に実行）

【日次 0:00】
  （既存ジョブに加えて）
  → monitor_forms
```

---

## 12. 実装準備（方針のみ）

### 12-1. API認証情報の保存（R3）

- **保存場所**: GCP Secret Manager
- **保存対象**:
  - IG: Facebook Login access token + refresh token
  - YT: API Key（静的、リフレッシュ不要）
  - X: Bearer Token（App-Only、アプリ作成時に発行）
- **トークンリフレッシュ**: IG access tokenは有効期限あり。オーケストレーターが日次でSecret Managerから取得→有効期限チェック→期限切れ前にリフレッシュ→Secret Managerに再保存
- **詳細はGCP実装時に決定**

### 12-2. Slack App設計（R4）

- **Slack App 1つ**で以下を全てカバー:
  - #gifting-review: needs_review投稿の承認/却下ボタン
  - #gifting-system-alert: 監視エージェントの重大アラート+修正案ボタン
  - #gifting-ops: 未提出KOLフォロー、成績未回答等の社内アラート
- **Slack Interactivity**: ボタンクリック → Cloud Run Serviceへのwebhookで処理
- **詳細はSlack API実装時に決定**

### 12-3. GCPプロジェクト構成（R5）

- **単一GCPプロジェクト**内に全リソースを配置（初期規模では分割不要）
  - Cloud Scheduler: cron定義
  - Cloud Run Jobs: 全ジョブの実行コンテナ
  - BigQuery: 16テーブル
  - Secret Manager: API認証情報
  - Cloud Logging: SYSTEM_LOGの補助（BQのSYSTEM_LOGとは別にGCP側でもログ保持）
- **IAM**: Cloud Run Jobs → BigQuery/Secret Managerへのサービスアカウント権限
- **詳細はインフラ構築時に決定**

---

## 13. 全設計ステータス

| # | トピック | 設計場所 | ステータス |
|---|---------|---------|-----------|
| 1 | 自動収集ロジック + 収集エージェント | Section 7 | **Phase 2で完了** |
| 2 | 人力収集 + 判定エージェント | Section 8 | **Phase 2で完了** |
| 3 | KOLフィードバック→DB + 通知エージェント | Section 9 | **Phase 3で完了** |
| 4 | オーケストレーター | Section 10 | **Phase 4で完了** |
| 5 | 監視エージェント | Section 11 | **Phase 5で完了** |
| 6 | 実装準備（認証/Slack/GCP） | Section 12 | **方針のみ記載、詳細は実装時** |
