# Project Tasks

このファイルに記載したタスクは自動的にGitHub Projectsに同期されます。

## 📋 TODO

### タスク1: PropAppプロジェクト初期構築
- [ ] リポジトリの作成と基本設定
- **詳細**: 
  - GitHub上にpropappリポジトリを作成
  - READMEとLICENSEの追加
  - .gitignoreの設定
- **期限**: 2025-01-16
- **担当**: @RikuNomura0710

### タスク2: フロントエンド構築
- [ ] Reactアプリケーションのセットアップ
- **詳細**:
  ```javascript
  // 必要な技術スタック
  - React 18
  - TypeScript
  - Tailwind CSS
  - Vite
  ```
- **作業項目**:
  - プロジェクト初期化
  - ESLint/Prettier設定
  - 基本コンポーネント作成
- **期限**: 2025-01-18

## 🚧 IN PROGRESS

### タスク3: データベース設計
- [ ] ER図の作成とスキーマ定義
- **詳細**:
  ```
  - Userテーブル
  - Projectテーブル
  - Taskテーブル
  - Commentテーブル
  ```
- **進捗**: スキーマの70%完了
- **ブロッカー**: Projectテーブルのリレーション設計で検討中

## ✅ DONE

### タスク4: 開発環境構築
- [x] Docker環境のセットアップ
- **完了日**: 2025-01-15
- **詳細**: 
  - PostgreSQLコンテナ
  - Redisキャッシュ
  - 開発用seed data

---

### 使い方
1. 各タスクに詳細説明、期限、担当者を記載可能
2. Markdownの全機能（コードブロック、リンク、画像等）が使用可能
3. 完了したタスクは `- [x]` でチェック
4. GitHubにpushすると自動的にProjectsに反映されます