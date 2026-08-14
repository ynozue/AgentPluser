# CLAUDE.md

このファイルは、本リポジトリで作業する Claude Code (claude.ai/code) への指針を提供する。

## プロジェクト

`AgentPluser` — ネイティブ **macOS** SwiftUI アプリ（`SDKROOT = macosx`、`MACOSX_DEPLOYMENT_TARGET = 26.5`、Swift 5.0 言語モード、bundle id `app.noz.macos.AgentPluser`）。複数の AI エージェント（Claude Code 等）の起動・状態監視・ログ閲覧を行う macOS ユーティリティを目指す。

現状は Xcode テンプレート直後の状態で、`AgentPluserApp.swift`（`@main`、単一の `WindowGroup`）と `ContentView.swift` のみ。テストターゲットもパッケージ依存も未追加であり、どちらを足す場合も Xcode プロジェクトの編集が必要になる。

## ビルドと実行

ターゲットもスキームも `AgentPluser` の 1 つだけ。

```bash
# ビルド（Debug）
xcodebuild -project AgentPluser.xcodeproj -scheme AgentPluser -configuration Debug build

# クリーンビルド
xcodebuild -project AgentPluser.xcodeproj -scheme AgentPluser clean build

# ビルド済みアプリの起動
open ~/Library/Developer/Xcode/DerivedData/AgentPluser-*/Build/Products/Debug/AgentPluser.app
```

コード署名は `Automatic` で `DEVELOPMENT_TEAM = 4XR9TBE78W`。別のマシンやアカウントでビルドする場合は、この値を変更するか、起動を伴わないビルド確認なら `CODE_SIGNING_ALLOWED=NO` を付ける。

### テスト

テストターゲットは未作成。追加後（例: `AgentPluserTests`）は次で実行する。

```bash
xcodebuild -project AgentPluser.xcodeproj -scheme AgentPluser -destination 'platform=macOS' test
# 単一テストのみ
xcodebuild ... test -only-testing:AgentPluserTests/SomeTests/testSomething
```

## Spec Kit ワークフロー

本リポジトリは **Spec Kit 0.15.0** で初期化されている（`.specify/`、integration = `claude`、シェルスクリプトは bash）。機能開発は場当たり的な編集ではなく `speckit-*` スキルを通すことを前提とする。

`speckit-constitution` → `speckit-specify` → `speckit-clarify` → `speckit-plan` → `speckit-tasks` → `speckit-implement`（`speckit-analyze` / `speckit-checklist` / `speckit-converge` をゲートとして併用）

これらのスキルを実行・デバッグする前に押さえておくべき挙動:

- `.specify/scripts/bash/` にシェル側の実体がある（`create-new-feature.sh`、`setup-plan.sh`、`setup-tasks.sh`、`check-prerequisites.sh`、`common.sh`）。スキルはこれらを呼び出すので、同じロジックをインラインで再実装しないこと。
- 機能コンテキストの解決順は、`SPECIFY_FEATURE_DIRECTORY` 環境変数 → `.specify/feature.json` → 現在の git ブランチ名。スキルが "Feature directory not found" を報告した場合は、`SPECIFY_FEATURE_DIRECTORY` を設定するか、先に specify ステップを実行する。
- 機能番号は `sequential`。仕様は `specs/<NNN-feature-name>/` 配下に `spec.md`、`plan.md`、`tasks.md` として置かれる。
- `.specify/memory/constitution.md` は **v1.0.0** として批准済みであり、本リポジトリのすべての作業を拘束する。`speckit-plan` / `speckit-analyze` はこれをゲートとして参照する。5 つの原則は次のとおり。
  1. **レイヤ分離（MVVM + Repository）** — View に副作用を置かない。Repository はプロトコルとして定義し、ViewModel へ注入する。
  2. **テスト規律** — ロジック層（ViewModel・Repository・パーサ等）はテスト必須、SwiftUI View は任意。バグ修正は失敗する再現テストから始める。
  3. **ネイティブファースト / 依存最小** — Apple 標準を優先し、SPM パッケージ追加には `plan.md` での正当化が必要。
  4. **エージェント実行の安全性** — App Sandbox を有効に保つ。プロセス起動はユーザー操作起点かつ監査ログを残す。資格情報は Keychain に保存し、ログでは秘密をマスクする。
  5. **仕様駆動開発** — 新機能・挙動変更・モデル変更は Spec Kit を通す。小さな修正は直接実装してよい。

  改正は手編集ではなく `speckit-constitution` 経由で行う。
- `.claude/skills/` と `.agents/skills/` は Spec Kit が管理する同一スキル定義の複製。同期を保つため、手作業ではなく Spec Kit のツール経由で編集する。
