
# LlamaBank React

TypeScript + React (Frontend) と Go (Backend) で構築された、デモ用の銀行アプリケーションです。

## プロジェクトの構成

- `frontend/`: React + TypeScript + Vite によるフロントエンド
- `backend/`: Go + go-chi + SQLite3 によるバックエンド

## 構築・起動方法

### a. Backend の起動

1. バックエンドのアーカイブを解凍します。
   ```bash
   tar -xvf backend.tar
   cd backend
   ```
2. サーバーを起動します（3001番ポートで待機します）。
   ```bash
   go run main.go
   ```

### b. Frontend の起動

1. フロントエンドのアーカイブを解凍します。
   ```bash
   tar -xvf frontend.tar
   cd frontend
   ```
2. 依存関係をインストールし、開発サーバーを起動します。
   ```bash
   npm install
   npm run dev
   ```
3. ブラウザで [http://localhost:5173](http://localhost:5173) にアクセスします。

## 動作確認用アカウント

ログインページから以下のアカウントを使用して、すぐに動作を確認できます。

- **ユーザー名:** `esato`
- **パスワード:** `123esato`

## 主な機能

- 新規口座開設（ユーザー登録）
- ログイン・ログアウト
- 残高照会
- 他口座への送金
- 取引履歴の表示
- パスワード変更
- 本人確認写真のアップロード
