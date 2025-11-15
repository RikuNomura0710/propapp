# Project Tasks

このファイルに記載したタスクは自動的にGitHub Projectsと双方向同期されます。
- ローカルの変更 → GitHub Projects  
- GitHub Projectsの変更 → このファイル

## 📋 TODO

### Figmaでデザインを作成する
- [ ] Figma Makeを使う
- [ ] Figmaファイルとの連携設定
- **詳細**: 
  - スマホでも見られるようにする
  - コメントを残す
  - FigmaとGitHubの連携を設定
- **担当**: @RikuNomura0710
- **リポジトリ**: *未作成（新規リポジトリ作成予定）*
- **プロジェクト**: kurasaku/propapp

### iPadをスマホで見られるUIにする  
- [ ] スマホ版UIを導入する
- **詳細**: 
  - iPadのカミイラズをスマホ版にする
  - スマホ版UIの導入
  - iPadAppとの連携実装
- **担当**: @Nanami-Kurata, @RikuNomura0710
- **リポジトリ**: kurasaku/iPadApp
- **プロジェクト**: kurasaku/propapp
- **連携**: iPadAppとの統合

### テストマーケティング: マニュアル動画作成サービス
- [ ] 簡単なLPを作成
- [ ] Meta広告の設定
- [ ] 申し込みフォームの実装
- **詳細**:
  - SmartHRの例を参考にしたテストマーケティング
  - マニュアル動画作成サービスの需要検証
  - Meta広告で申し込みが来るかテスト
- **参考**: SmartHRのLP戦略
- **目標**: CVR測定と需要検証
- **プロジェクト**: kurasaku/propapp

### テストマーケティング: 会計士向けAI講座
- [ ] 会計士向けLP作成
- [ ] Meta広告キャンペーン設定
- [ ] 講座コンテンツの概要作成
- **詳細**:
  - 会計士向けのAI活用講座
  - AI等を使った業務自動化の提案
  - Meta広告での集客可能性をテスト
- **ターゲット**: 会計士、税理士
- **提供内容**: 
  - AI基礎講座
  - 業務自動化ツールの使い方
  - 実務での活用事例
- **プロジェクト**: kurasaku/propapp

## 🚧 IN PROGRESS

<!-- 作業中のタスクはここに移動 -->

## ✅ DONE

<!-- 完了したタスクはここに移動 -->

---

## 使い方

1. **タスクの追加**: `TASK_TEMPLATE.md`を参考に新しいタスクを追加
2. **進捗管理**: タスクをセクション間で移動して状態を管理
3. **同期**:
   - 手動: `npm run sync-projects` または `yarn sync-projects`
   - 自動: ファイル保存時に自動同期（GitHub Actions経由）
4. **GitHub Projects連携**: 
   - このファイルの変更が自動的にProjectsに反映
   - Projectsでの変更も定期的にこのファイルに反映