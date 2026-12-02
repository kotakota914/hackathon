<div align="center">
  <img src="tetote/assets/onboarding_asset/name.svg" width="300" alt="fitt0 のロゴ">

  # fitt0（フィット）— あなたと地域が、ピタッとハマる。

  **高齢者の「業者を呼ぶほどではない困りごと」と、学生の「誰かを助けたい」を、近所・単発・30分単位でつなぐ地域たすけあいサービス**

  [![Tornado 2026](https://img.shields.io/badge/Tornado%202026-企業賞-eca12c?style=for-the-badge)](#チームんすんす)
  [![Expo](https://img.shields.io/badge/Expo-React%20Native%20Web-1f853b?style=for-the-badge&logo=expo&logoColor=white)](#活用した技術)
  [![FastAPI](https://img.shields.io/badge/FastAPI-Python%203.12-009688?style=for-the-badge&logo=fastapi&logoColor=white)](#活用した技術)
  [![Tests](https://img.shields.io/badge/自動テスト-500件超-4f46e5?style=for-the-badge)](#テスト)

  [![アプリを開く](https://img.shields.io/badge/アプリを開く-fitt0--app.vercel.app-eca12c?style=for-the-badge)](https://fitt0-app.vercel.app)
  [![画面一覧](https://img.shields.io/badge/画面一覧-ギャラリー-16a34a?style=for-the-badge)](docs/gallery.md)
</div>

ハッカソン **Tornado 2026** チームD「んすんす」の作品です（旧名 TeToTe）。

- 本番: https://fitt0-app.vercel.app （スマートフォン向け。PC は F12 → スマートフォン表示）
- 登録しなくても、最初の画面の「登録前に使い方を体験する」から **練習モード** で一通り試せます

---

## 目次

- [デモ動画](#デモ動画)
- [製品概要](#製品概要)
  - [背景（製品開発のきっかけ・課題）](#背景製品開発のきっかけ課題)
  - [製品説明](#製品説明)
  - [特長](#特長)
  - [解決出来ること](#解決出来ること)
  - [今後の展望](#今後の展望)
  - [注力したこと（こだわり等）](#注力したことこだわり等)
- [画面](#画面)
- [開発技術](#開発技術)
  - [システム構成](#システム構成)
  - [活用した技術](#活用した技術)
  - [独自技術](#独自技術)
- [技術仕様書](#技術仕様書)
- [開発・検証](#開発検証)
- [チーム「んすんす」](#チームんすんす)

---

## デモ動画

<div align="center">
  <a href="https://www.youtube.com/watch?v=nB_QOWTI4G8">
    <img src="https://img.youtube.com/vi/nB_QOWTI4G8/maxresdefault.jpg" width="720" alt="fitt0 のプレゼン動画（クリックすると YouTube で再生）">
  </a>
  <br>
  <strong><a href="https://www.youtube.com/watch?v=nB_QOWTI4G8">▶ fitt0 のプレゼン動画を見る（YouTube・5分）</a></strong>
</div>

## 製品概要

### 背景（製品開発のきっかけ・課題）

- 高齢者の **51.0%** に日常生活の困りごとがあり（買い物・庭の手入れ・ゴミ出し）、**44.4%** は身内や友人を頼れない（板橋区 介護保険ニーズ調査 / 内閣府 令和5年度調査）。
- 学生の **57.5%** は「ボランティアに参加したい」のに、実績にできた学生は **2.5%**（日本財団ボランティアセンター 2023）。
- 私たち自身が **45自治体にアンケート**を送り、14件（約30%）の回答を得た。多くの自治体が「些細な困りごとは最重要ではないが解決したい」「既存の地域アプリでは十分ではない」と答えた。横須賀市は「町内会へ紹介する」と明言。

「最重要ではないから役所では後回し」「既存アプリでは不十分」。その空白を埋めるのが fitt0 です。

### 製品説明

> **「助けて」と「助けたい」をコネクト**
>
> 高齢者は話すだけで依頼でき、近くの学生が手を挙げる。終わった支援は、学生の実績として残る。

依頼から実績までは、次の 5 ステップで進みます。

| STEP 1 | STEP 2 | STEP 3 | STEP 4 | STEP 5 |
|:---:|:---:|:---:|:---:|:---:|
| **声で依頼** | **AI が整理** | **学生が応募** | **支援・トーク** | **実績に変換** |
| マイクに向かって話すだけ | 足りない情報だけを聞き返す | 近くの学生が一覧から手を挙げる | 待ち合わせから完了まで、アプリの中で | AI が実績を文章にまとめ、キャラクターも育つ |

<div align="center">
  <img src="docs/images/screens/app-home.png" width="220" alt="依頼する側のホーム画面">
  <img src="docs/images/screens/app-voice.png" width="220" alt="音声で依頼する画面。マイクの使い方と個人情報の扱いを説明している">
  <img src="docs/images/screens/requester-3-choose.png" width="220" alt="応募者を選ぶ画面">
  <img src="docs/images/screens/requester-6-character.png" width="220" alt="キャラクターが育つ画面">
  <p><sub>左から：ホーム ／ 音声で依頼 ／ 応募者を選ぶ ／ キャラクターが育つ。ほかの画面は <a href="docs/gallery.md">画面一覧</a> にあります。</sub></p>
</div>

### 特長

#### 1. 話すだけで依頼できる、いちばんやさしい入り口

文字を打たなくても、マイクに向かって話すだけで依頼が作れます。AI は足りない情報だけを聞き返します。うまく話せないときは、いつでも手入力に切り替えられます。

#### 2. AI より固定のルールを優先する、安全第一の設計

電話番号や住所は、送る前に自動で伏せます。危険な作業は受け付けず、連絡先を送ろうとすると警告を出します。判断を AI だけに任せず、人が書いたルールを重ねて利用者を守ります。

#### 3. 支援が実績になり、学生が地域に戻ってくる

完了した支援は回数とポイントとして記録され、AI が実績を文章にまとめます。キャラクターも育つので、「またやろう」と思える仕組みになっています。

#### 機能の一覧

| 依頼する側（高齢者） | 支援する側（学生） |
|---|---|
| **話すだけで依頼**（ブラウザ標準の音声認識）。AI が足りない情報を1問だけ聞き返す | 近所の依頼を一覧・詳細で確認し、理由を書いて応募 |
| 電話番号や住所は **送る前に自動で伏せる**。本人が確認してから公開 | 依頼者に選ばれるとトークが開く（3秒ポーリングの疑似リアルタイム） |
| 依頼の **危険度を AI とルールで判定**。危険な作業は受け付けず、判断が難しいものは審査へ | 連絡先を送ろうとすると警告。通報・ブロック・学生証による本人確認 |
| 応募者を選び、マッチ成立。完了は双方が確認 | 完了した支援で **キャラクターが育ち**、AI が実績を文章にまとめる（「実際に行動した証明」） |
| 応募者の **公開プロフィール**（本人確認・回数・評価の要約）を見てから選べる | **実績プロフィール公開ページ** で自分の見え方を確認できる |
| **プッシュ通知** と **お知らせ一覧** で、応募・選出・メッセージを見逃さない | 予定日を過ぎた依頼は自動で募集終了（毎日の定期処理） |

共通: 登録前に **練習モード**（依頼者編・支援者編）で一通り体験できる。**PWA**（ホーム画面に追加、オフラインでも殻が開く）。**アカウント削除**（進行中の支援があれば断る）。**パスワード再設定**。利用規約・プライバシーポリシー・ヘルプ。
運営: **自治体ダッシュボード**（期間別の依頼数・完了率・地域別・カテゴリ別、CSV 出力、少人数は伏せる）、**通報の確認**（対応済み・利用停止）、管理者の自動付与。

デザインは 1画面1操作、文字サイズ3段階。ブランドカラーはオレンジ `#eca12c` × グリーン `#1f853b`。名前は fit（ぴったり合う）+ to + 0（ゼロから始まるコミュニティ）。

### 解決出来ること

- 高齢者は、身内や業者に頼むほどではない困りごとを、近所の学生に気軽に頼める
- 学生は、短い時間でできるボランティアを見つけられ、活動が「実際に行動した証明」として残る
- 自治体は、役所では後回しになりがちな小さな困りごとの受け皿を持てる。ダッシュボードで依頼数や完了率を把握できる

### 今後の展望

- 本人確認画像・プロフィール画像の Storage 管理（Supabase Storage）。未設定のあいだは「準備中」表示
- 大学メール確認の送信サービス設定（Cloudflare Email）
- 自治体ロール（市区町村ごとに自分の地域だけを見る）
- iOS / Android アプリ化とネイティブのプッシュ通知

### 注力したこと（こだわり等）

- **1 画面 1 操作。** 高齢者が迷わないように、1 つの画面でやることを 1 つに絞りました。文字サイズは 3 段階で変えられます。
- **登録前に試せる練習モード。** 依頼する側・手伝う側のどちらも、本物そっくりの画面で一通り体験できます。練習では本当の依頼は作られません。
- **個人情報を残さない。** 電話番号や住所は入力の瞬間に伏せ、AI に渡す文・ログ・URL に生の値を残しません。
- **AI が止まっても使える。** AI の API が使えないときは、手入力とルールだけで動きます。
- **自動テスト 500 件超。** 安全のルールとマッチングの整合を、PR ごとに自動で確かめています。

## 画面

実際に動いているアプリ（ https://fitt0-app.vercel.app ）の画面です。出てくる名前はすべて架空のサンプルです。
**全 27 画面は [画面一覧（ギャラリー）](docs/gallery.md) にまとめています。**

### 依頼する側（高齢者）

| ホーム | 依頼の入口 | 音声で依頼 | 手で入力 |
|:---:|:---:|:---:|:---:|
| <img src="docs/images/screens/app-home.png" width="200" alt="ホーム画面"> | <img src="docs/images/screens/app-request-entry.png" width="200" alt="音声で入力か手で入力かを選ぶ画面"> | <img src="docs/images/screens/app-voice.png" width="200" alt="音声で依頼する画面"> | <img src="docs/images/screens/app-manual.png" width="200" alt="手で入力する依頼フォーム"> |
| やることは 3 つのボタンだけ | 大きな 2 つのボタンから選ぶ | 録音の前に、マイクと個人情報の扱いを説明 | 4 つの質問に順に答える |

### 依頼から完了まで（練習モード）

| 困りごとを書く | 応募者を選ぶ | トークでやり取り | キャラクターが育つ |
|:---:|:---:|:---:|:---:|
| <img src="docs/images/screens/requester-1-write.png" width="200" alt="依頼を書く画面"> | <img src="docs/images/screens/requester-3-choose.png" width="200" alt="応募者を選ぶ画面"> | <img src="docs/images/screens/requester-4-chat.png" width="200" alt="応募者とのトーク画面"> | <img src="docs/images/screens/requester-6-character.png" width="200" alt="キャラクターが育つ画面"> |
| 例を押すだけで入力できる | 本人確認済みのマークと回数を見て選ぶ | 都合のよい時間をアプリの中で伝える | 助け合うほどポイントがたまる |

### 手伝う側（学生・練習モード）

| 近くの依頼を見る | 応募する | 選ばれる | 実績になる |
|:---:|:---:|:---:|:---:|
| <img src="docs/images/screens/helper-1-nearby.png" width="200" alt="近くの依頼の一覧"> | <img src="docs/images/screens/helper-2-apply.png" width="200" alt="ひとことを添えて応募する画面"> | <img src="docs/images/screens/helper-3-chosen.png" width="200" alt="依頼者に選ばれたことを知らせる画面"> | <img src="docs/images/screens/helper-6-achievement.png" width="200" alt="お手伝い回数とポイントが記録される画面"> |
| 徒歩の分数つきで並ぶ | ひとことを添えると選ばれやすい | 選ばれるとトークが開く | 回数とポイントが記録される |

## 開発技術

### システム構成

```mermaid
flowchart LR
  subgraph Client["スマートフォン / ブラウザ"]
    RN["React Native (Expo) + React Native Web<br/>TypeScript / expo-router"]
    WS["Web Speech API<br/>（音声認識はブラウザ内で完結）"]
  end
  subgraph API["FastAPI（Vercel）"]
    EP["約40エンドポイント<br/>Pydantic で入出力を検証 → OpenAPI"]
    SAFE["マスキング / 危険度判定 / 権限判定"]
    REPO["Repository 層<br/>Memory（テスト）/ Postgres（本番）"]
  end
  ST["SuperTokens<br/>登録・ログイン・セッション"]
  DB["Supabase (PostgreSQL)<br/>RLS で行単位の権限制御"]
  AI1["Claude API<br/>依頼文の構造化・追加質問"]
  AI2["Gemini API<br/>危険度判定"]

  RN -->|HTTPS| EP
  RN <-->|/auth/*| ST
  EP --> ST
  EP --> SAFE --> REPO --> DB
  SAFE --> AI1
  SAFE --> AI2
```

個人情報（電話番号・住所など）は入力の瞬間に伏せ、**AI に渡す文・ログ・URL に生の値を残さない**設計です。

### 活用した技術

| 層 | 技術 |
|---|---|
| フロントエンド | React Native / Expo (expo-router), React Native Web, TypeScript, supertokens-web-js, Vitest |
| バックエンド | Python 3.12, FastAPI, Pydantic, asyncpg, supertokens-python, pytest |
| データ | Supabase (PostgreSQL, RLS, forward-only migration) |
| 認証 | SuperTokens（Email/Password、ヘッダー方式のセッション） |
| AI | Claude API（構造化・追加質問）, Gemini API（危険度判定）, Web Speech API（音声入力） |
| インフラ | Vercel（フロント・API）, GitHub Actions（CI） |

### 独自技術

| 技術 | 概要 | コード・資料 |
|---|---|---|
| 音声での依頼と聞き返し | ブラウザの音声認識で文字にし、AI が足りない情報だけを聞き返す。状態の移り変わりを画面から切り離してテストしている | [tetote/src/voice/](tetote/src/voice/) ・ [docs/voice-input.md](docs/voice-input.md) |
| 個人情報のマスキング | 電話番号・住所・メールアドレスを、AI に渡す前に伏せる | [tetote/src/voice/masking.ts](tetote/src/voice/masking.ts) ・ [app/services/safety.py](app/services/safety.py) |
| 依頼文の構造化 | 自由な文を、決まった項目のデータに変換する。AI の出力は形式を検証してから使い、自由文をそのまま保存しない | [app/services/request_structuring.py](app/services/request_structuring.py) |
| 危険度の判定 | AI とルールの両方で判定し、危険な作業は受け付けない。判断が難しいものは審査に回す | [app/services/safety.py](app/services/safety.py) ・ [docs/risk-assessment.md](docs/risk-assessment.md) |
| キャラクターの育成 | 完了した支援の回数とポイントから、キャラクターの成長段階を決める | [app/services/character.py](app/services/character.py) |
| 保存先の切り替え | テストはメモリ、本番は PostgreSQL。API は共通の窓口（Repository）だけを使う | [app/repositories/](app/repositories/) |

## 技術仕様書

- [docs/api-development.md](docs/api-development.md) — API 開発ガイドと実装状況
- [docs/openapi.json](docs/openapi.json) — API 契約（自動生成）
- [docs/risk-assessment.md](docs/risk-assessment.md) — 危険度判定の方針
- [docs/voice-input.md](docs/voice-input.md) — 音声入力の状態遷移
- [docs/request-publish-flow.md](docs/request-publish-flow.md) — 依頼の公開・取消の状態遷移
- [docs/safety-reporting.md](docs/safety-reporting.md) — 通報・ブロック
- [docs/account-deletion.md](docs/account-deletion.md) — アカウント削除（退会）の方針と処理順
- [docs/municipality-dashboard.md](docs/municipality-dashboard.md) — 自治体ダッシュボード（集計の方針と段階計画）
- [docs/pwa.md](docs/pwa.md) — PWA 対応（ホーム画面に追加・オフラインの殻・確認方法）
- [docs/push-notifications.md](docs/push-notifications.md) — プッシュ通知（鍵の作り方・何をいつ送るか・確認方法）
- [docs/request-expiry.md](docs/request-expiry.md) — 古い依頼の自動期限切れ（期限の決め方・定期処理）
- [docs/operations.md](docs/operations.md) — 運用手順（通報の確認、利用停止、本番の動作確認 `scripts/smoke_production.py`）
- [docs/cross-team-coordination.md](docs/cross-team-coordination.md) — フロント・DB 担当との調整事項
- [docs/infra-setup.md](docs/infra-setup.md) — 自前インフラ（Supabase / SuperTokens / Vercel）の構築手順
- [dbtodo.md](dbtodo.md) — Supabase 永続化の進捗
- [AGENTS.md](AGENTS.md) — 開発ルール（PR 単位・OpenAPI 同期・レビュー）

## 開発・検証

### ディレクトリ構成

```
app/                 FastAPI アプリ
  cruds/main.py      エンドポイント定義
  schemas/           Pydantic モデル（API 契約）
  services/          業務ロジック（安全判定・構造化・キャラクター進捗 など）
  repositories/      Memory / Postgres の永続化実装
  auth.py            SuperTokens 連携・CurrentUser
tetote/              Expo アプリ
  src/app/           画面（help = 依頼者側, helper = 支援者側, auth, onboarding）
  src/features/      API クライアントと画面ロジック（画面から切り離してテスト）
  src/api/           共通 HTTP クライアント・型
  src/voice/         音声入力の状態遷移とマスキング
supabase/            マイグレーション・DB テスト
tests/               バックエンドテスト（pytest）
docs/                API 契約（openapi.json）、設計メモ、調整事項、提出前チェックリスト
scripts/             OpenAPI 書き出しなど
```

### ローカルで動かす

前提: Python 3.12（`uv` 推奨）、Node.js 20 以上。

```bash
# バックエンド（認証をモックにして起動）
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python -e ".[dev]"
SUPERTOKENS_ENABLED=false AUTH_MOCK_ENABLED=true MOCK_RESET_ENABLED=true \
REQUEST_REPOSITORY=memory WEBSITE_DOMAIN=http://localhost:8081 \
.venv/bin/python -m uvicorn app.main:app --reload --port 8000
# Swagger UI: http://localhost:8000/docs
```

```bash
# フロントエンド
cd tetote
npm ci
EXPO_PUBLIC_API_URL=http://localhost:8000 npx expo start --web
```

Windows の場合は `.venv/Scripts/python.exe` を使ってください。`AUTH_MOCK_ENABLED=true` のときは `X-Mock-User-Id` ヘッダーで利用者を切り替えられます（既定 `usr_101`）。

### テスト

```bash
# バックエンド（実 API キーが環境にあっても外部へは出ない）
.venv/bin/python -m pytest -q
# API 契約の同期確認
.venv/bin/python scripts/export_openapi.py && git diff --exit-code docs/openapi.json

# フロントエンド
cd tetote && npx tsc --noEmit && npm test
```

自動テストは 500 件超（バックエンド約260、フロントエンド約280）。PR ごとに GitHub Actions で pytest・vitest・型チェック・OpenAPI 同期・Web ビルドを実行します。

### 主要な環境変数（本番）

| 変数 | 用途 |
|---|---|
| `APP_ENV=production` | 本番モード。`AUTH_MOCK_ENABLED` / `MOCK_RESET_ENABLED` が有効なら起動を拒否 |
| `REQUEST_REPOSITORY=postgres`, `DATABASE_URL` | Supabase への接続 |
| `SUPERTOKENS_ENABLED=true`, `SUPERTOKENS_CONNECTION_URI`, `SUPERTOKENS_API_KEY` | 認証 |
| `WEBSITE_DOMAIN`, `API_DOMAIN`, `AUTH_COOKIE_SAME_SITE` | フロントのオリジン（CORS）と Cookie 設定 |
| `CRON_SECRET` | 定期処理（期限切れの確定）を呼ぶための合言葉。Vercel Cron が自動で付ける。未設定なら定期処理は無効 |
| `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT` | Web Push（プッシュ通知）の鍵と連絡先。未設定なら通知機能は静かに無効 |
| `ADMIN_AUTH_SUBJECTS` | 管理者にする SuperTokens ユーザーID（カンマ区切り）。ログイン時に `role=admin` へ。自治体ダッシュボードなどの管理者機能に必要 |
| `ANTHROPIC_API_KEY`, `GEMINI_API_KEY` | AI（未設定ならルールのみで動作） |
| `EXPO_PUBLIC_API_URL`（フロント） | API の URL。未設定・http・localhost だとビルドを止める |

提出前の確認手順は [docs/submission-checklist.md](docs/submission-checklist.md) を参照。

自分のアカウントで Supabase / SuperTokens / Vercel を用意する手順は [docs/infra-setup.md](docs/infra-setup.md)、
DB への migration 適用は `scripts/apply_migrations.py` を使う。

## チーム「んすんす」

| 名前 | 役割 |
|---|---|
| 永井 晃太朗 ([@kotakota914](https://github.com/kotakota914)) | PM / 発表資料 / フロント・バックエンド |
| 佐々木 初 ([@Ui-Sasaki](https://github.com/Ui-Sasaki)) | リポジトリ管理 / UI |
| 柳 雅楽 ([@masa-yo-shi](https://github.com/masa-yo-shi)) | バックエンド / DB / デプロイ |
| 尾宮 健斗 | バックエンド（個人情報保護） |
| 田中 来海 | UI/UX・キャラクターデザイン |
| グエン・トアンキエト | エンジニア |

---

<div align="center">
  <strong>fitt0 — あなたと地域が、ピタッとハマる。</strong><br>
  <sub>Tornado 2026 チームD「んすんす」</sub>
</div>
