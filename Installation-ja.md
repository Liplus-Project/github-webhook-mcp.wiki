# インストール

## クイックスタート

プレビューインスタンスを使えばすぐに試せます:

1. [GitHub Webhook MCP](https://github.com/apps/liplus-webhook-mcp) アプリを GitHub アカウントまたは Organization にインストール
2. MCP クライアントを設定（下記 [MCP クライアント設定](#mcp-クライアント設定) を参照）:
   - Worker URL: `https://github-webhook.smgjp.com`
3. Webhook 通知の受信を開始

> **注意:** `github-webhook.smgjp.com` のプレビューインスタンスは評価目的で提供されています。SLA はなく、予告なく変更・停止される場合があります。本番利用の場合は [セルフホスティングガイド](#セルフホスティングガイド) をご覧ください。

## MCP クライアント設定

### Claude Desktop -- デスクトップ拡張 (.mcpb)

[Releases](https://github.com/Liplus-Project/github-webhook-mcp/releases) から `mcp-server.mcpb` をダウンロードし:

1. Claude Desktop -> **設定** -> **拡張機能** -> **拡張機能をインストール...**
2. `.mcpb` ファイルを選択
3. Worker URL を入力（例: `https://github-webhook-mcp.example.workers.dev`）

### Claude Code CLI -- npx

```json
{
  "mcpServers": {
    "github-webhook-mcp": {
      "command": "npx",
      "args": ["github-webhook-mcp"],
      "env": {
        "WEBHOOK_WORKER_URL": "https://github-webhook-mcp.example.workers.dev",
        "WEBHOOK_CHANNEL": "1"
      }
    }
  }
}
```

`WEBHOOK_CHANNEL=1` でリアルタイムチャンネル通知を有効化（Claude Code CLI のみ）。

### Codex -- config.toml

```toml
[mcp.github-webhook-mcp]
command = "npx"
args = ["github-webhook-mcp"]

[mcp.github-webhook-mcp.env]
WEBHOOK_WORKER_URL = "https://github-webhook-mcp.example.workers.dev"
WEBHOOK_CHANNEL = "0"
```

## セルフホスティングガイド

独自の Cloudflare Worker インスタンスをデプロイして、Webhook 処理とデータを完全に管理できます。

### 前提条件

| 要件 | 用途 |
|------|------|
| **Cloudflare アカウント** | Worker と Durable Object のホスティング |
| **Node.js 18+** | ビルド・デプロイツール |
| **wrangler CLI** | Cloudflare デプロイ（`npm install -g wrangler`） |

### 1. Worker のデプロイ

```bash
cd worker
npm install
npx wrangler deploy
```

Worker と Durable Object が Cloudflare アカウントにデプロイされます。出力に表示される Worker URL（例: `https://github-webhook-mcp.example.workers.dev`）をメモしてください。

### 2. Webhook シークレットの設定

強力なシークレットを生成し、Cloudflare シークレットとして保存:

```bash
npx wrangler secret put GITHUB_WEBHOOK_SECRET
```

プロンプトに従ってシークレット値を入力してください。この値は GitHub App の設定時に必要になります。

### 3. GitHub App の作成と設定

1. **GitHub Settings** -> **Developer settings** -> **GitHub Apps** -> **New GitHub App**
2. アプリの設定:
   - **Webhook URL:** `https://github-webhook-mcp.example.workers.dev/webhooks/github`
   - **Webhook secret:** ステップ 2 で設定した値
   - **Content type:** `application/json`
3. 受信したいイベントに基づいてパーミッションを設定:
   - **Repository permissions:** Issues (Read), Pull requests (Read), Contents (Read) など
4. イベントを購読:
   - Issues, Pull request, Push, Check run, Workflow run など
5. 作成後、アカウントまたは Organization にアプリをインストールし、監視するリポジトリを選択

> **重要:** 同じエンドポイントに別途リポジトリ Webhook を作成しないでください。GitHub App がすべての Webhook 配信を処理します。リポジトリ Webhook を追加すると重複や不正なリクエストが発生します。

### 4. OAuth 設定（オプション）

OAuth ベースの認証を使用する場合:

1. GitHub App の設定で **Callback URL** を設定:
   `https://github-webhook-mcp.example.workers.dev/oauth/callback`
2. クライアントシークレットを生成し、Cloudflare シークレットとして保存

### 5. カスタムドメイン（オプション）

デフォルトの `*.workers.dev` URL の代わりにカスタムドメインを使用するには:

1. Cloudflare ダッシュボードで **Workers & Pages** -> Worker -> **Settings** -> **Domains & Routes**
2. カスタムドメインを追加（例: `github-webhook.example.com`）
3. GitHub App の設定で Webhook URL をカスタムドメインに更新
4. MCP クライアント設定の `WEBHOOK_WORKER_URL` を更新

### 6. チャンネル通知（オプション）

ローカル MCP ブリッジは Claude Code の `claude/channel` 機能をサポートしています。有効にすると、新しい Webhook イベントが SSE 経由でリアルタイムにセッションにプッシュされます。この機能は Claude Code CLI でのみ利用可能です。

チャンネル通知を有効にするには、MCP クライアント設定で `WEBHOOK_CHANNEL=1` を設定し（上記 [Claude Code CLI](#claude-code-cli----npx) を参照）、チャンネルをロード:

```bash
claude --dangerously-load-development-channels server:github-webhook-mcp
```
