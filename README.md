# common-workflows

複数の GitHub リポジトリで共通利用する **Reusable Workflows（再利用可能なワークフロー）** と、自動化スクリプトを管理するリポジトリです。

## 概要

現在、以下の 2 つの仕組みを提供しています。

1. **SNS 投稿下書きの自動生成＆Slack 通知 (`sns-draft.yml`)**
   - `main` ブランチへの `push` を検知し、コミット履歴から Gemini API で X / Threads 用の告知文案を生成して Slack に投稿します（ワンクリック投稿ボタン付き）。
   - **Public リポジトリ**：投稿文の末尾にリポジトリ URL を自動付与します。
   - **Private リポジトリ**：URL を付与せず、リポジトリ名のみで文案を生成します。
2. **Public リポジトリへの Secrets 自動同期 (`sync-secrets.yml`)**
   - 毎日 1 回（JST 09:00）に自身の Public リポジトリを巡回し、未登録のリポジトリへ必要な Secrets を自動配布します（Private リポジトリは対象外）。
   - Secrets 配布前の初回 `push` で通知が呼ばれた場合は、その場で自動登録＆ワークフローの再実行（リトライ）を行います。

---

## ディレクトリ構成

```text
common-workflows/
├── .github/
│   └── workflows/
│       ├── sns-draft.yml      # SNS投稿下書き生成（Reusable Workflow）
│       └── sync-secrets.yml   # PublicリポジトリへのSecrets自動同期
├── scripts/
│   └── slack_notify.py        # Gemini API 連携・Slack Block Kit 送信スクリプト
└── README.md
```

---

## 初期セットアップ（管理者向け）

### 1. Personal Access Token (Fine-grained PAT) の発行
他リポジトリへの Secrets 登録と、ワークフローの再実行を行うためのトークンを発行します。

1. GitHub の **Settings** ＞ **Developer settings** ＞ **Personal access tokens** ＞ **Fine-grained tokens** から新規作成します。
2. **Repository access** で **All repositories** を選択します。
3. **Repository permissions** で以下を設定します。
   - **Actions**: `Read and write`
   - **Metadata**: `Read-only`
   - **Secrets**: `Read and write`

### 2. `common-workflows` への Secrets 登録
本リポジトリの **Settings** ＞ **Secrets and variables** ＞ **Actions** に以下を登録します。

| Secret 名 | 内容 |
| :--- | :--- |
| `REPO_ADMIN_TOKEN` | 上記で発行した Fine-grained PAT |
| `COMMON_WORKFLOW_TRIGGER_TOKEN` | 上記と同じ Fine-grained PAT（初回 push 時の自動リトライ起動用） |
| `TARGET_GEMINI_API_KEY` | 各リポジトリへ配布する Gemini API キー |
| `TARGET_SLACK_WEBHOOK_URL` | 各リポジトリへ配布する Slack Incoming Webhook URL |

---

## 新規・既存リポジトリへの導入方法

対象リポジトリに `.github/workflows/slack-notify.yml` を作成し、以下の内容を配置します。

```yaml
name: Slack Notify (SNS Draft)

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read

jobs:
  call-draft:
    uses: <ユーザー名>/common-workflows/.github/workflows/sns-draft.yml@main
    with:
      project_name: \${{ vars.PROJECT_NAME }}
      project_description: \${{ vars.PROJECT_DESCRIPTION }}
    secrets: inherit
```

### オプション設定（呼び出し元リポジトリの Variables）
呼び出し元リポジトリの **Settings** ＞ **Secrets and variables** ＞ **Actions** ＞ **Variables** に以下を設定すると、生成される文案の精度を向上できます（未設定でも動作します）。

| Variable 名 | 説明 | 既定値 |
| :--- | :--- | :--- |
| `PROJECT_NAME` | 投稿文に表示するプロジェクト名 | リポジトリ名 |
| `PROJECT_DESCRIPTION` | AI プロンプトに渡すプロジェクトの概要説明 | なし |

また、呼び出し元の `with:` ブロックで以下のパラメータも上書き可能です。

| パラメータ名 | 説明 | 既定値 |
| :--- | :--- | :--- |
| `post_char_limit` | 生成文案の目標文字数 | `"100"` |
| `enable_threads` | Threads 投稿ボタンを表示するか (`"true"` / `"false"`) | `"true"` |
| `gemini_model` | 使用する Gemini モデル名 | `"gemini-2.5-flash"` |

---

## 運用・メンテナンス

- **新しい Public リポジトリを作ったとき**
  - 上記 `slack-notify.yml` を配置して `main` へ `push` すれば、自動的に Secrets が登録されて通知が動きます（または翌日 09:00 の定期実行で自動登録されます）。
- **API キーや Webhook URL を更新したいとき**
  1. 本リポジトリの `TARGET_GEMINI_API_KEY` または `TARGET_SLACK_WEBHOOK_URL` を更新します。
  2. **Actions** タブ ＞ **Auto Sync Secrets (Public Only)** ＞ **Run workflow** を開き、`force_update` にチェックを入れて実行すると、全 Public リポジトリの Secrets が一斉に上書きされます。
- **PAT の有効期限切れ対策**
  - Fine-grained PAT の有効期限（最大 1 年）が近づいたらトークンを再発行し、`REPO_ADMIN_TOKEN` と `COMMON_WORKFLOW_TRIGGER_TOKEN` を更新してください。
