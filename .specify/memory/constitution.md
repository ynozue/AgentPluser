<!--
Sync Impact Report
- Version change: (template, unversioned) → 1.0.0
- Bump rationale: 初回批准。全プレースホルダーを具体値へ置換し、原則5本とガバナンスを新規定義。
- Modified principles:
  - [PRINCIPLE_1_NAME] → I. レイヤ分離 (MVVM + Repository)
  - [PRINCIPLE_2_NAME] → II. テスト規律 (ロジック必須・UI任意)
  - [PRINCIPLE_3_NAME] → III. ネイティブファースト / 依存最小
  - [PRINCIPLE_4_NAME] → IV. 安全なエージェント実行と秘密情報の保護
  - [PRINCIPLE_5_NAME] → V. 仕様駆動開発 (Spec Kit)
- Added sections:
  - 追加制約 (プラットフォームと技術スタック)   ← [SECTION_2_NAME]
  - 開発ワークフローと品質ゲート                 ← [SECTION_3_NAME]
- Removed sections: なし
- Deferred TODOs: なし
-->

# AgentPluser Constitution

AgentPluser は、複数の AI エージェント (Claude Code 等) の起動・状態監視・ログ閲覧を行う
ネイティブ macOS ユーティリティである。本憲法は、そのコードベースが従う非交渉的な規範を定める。

## Core Principles

### I. レイヤ分離 (MVVM + Repository)

コードは View / ViewModel / Repository の 3 層に分離しなければならない (MUST)。

- View (SwiftUI) は表示とユーザー入力の受け渡しに限定する。View 内で永続化・プロセス起動・
  ネットワーク呼び出しを直接行ってはならない (MUST NOT)。
- ViewModel は画面状態と表示ロジックを保持し、`@Observable` を用いて View に公開する。
  副作用は Repository 経由でのみ発生させる (MUST)。
- Repository はデータ源 (ファイル、プロセス、外部 API、ユーザー設定) を抽象化し、
  プロトコルとして定義する (MUST)。ViewModel は具象型ではなくプロトコルに依存する。
- Repository の具象実装は依存性注入で差し替え可能にする (MUST)。

**根拠**: エージェント監視はプロセスやファイル監視という「本物の環境」に強く依存する。
Repository 境界がなければ ViewModel をテストできず、UI 変更のたびに回帰確認が手作業になる。

### II. テスト規律 (ロジック必須・UI 任意)

ビジネスロジックを含むコードにはテストを付けなければならない (MUST)。

- ViewModel、Repository 実装、パーサ、状態機械、日付・整形などの純粋ロジックは
  自動テスト必須 (MUST)。
- SwiftUI View 自体の自動テストは任意 (MAY)。SwiftUI Preview と実機動作確認で代替してよい。
- バグ修正時は、まず失敗する再現テストを追加してから修正する (MUST)。
- 外部プロセス・ファイルシステムに触れるテストは、テスト用 Repository 実装またはテンポラリ
  ディレクトリを使い、開発者の実環境を変更してはならない (MUST NOT)。
- テストターゲットは、最初のロジック層コードを追加する変更と同じ変更内で作成する (MUST)。

**根拠**: テスト全面必須は個人開発の速度を殺し、テスト皆無は監視ロジックの静かな破損を招く。
境界をロジック層に置くことで、費用対効果の高い部分だけを守る。

### III. ネイティブファースト / 依存最小

Apple 標準フレームワーク (SwiftUI, Foundation, Observation, OSLog 等) を第一選択とする (MUST)。

- 外部 SPM パッケージの追加は、標準フレームワークで実現できないか著しく非効率であることを
  `plan.md` に記録した場合にのみ許可される (MUST)。
- 追加する依存は、ライセンス、メンテナンス状況、置き換え時の影響範囲を併記する (MUST)。
- 「便利だから」という理由だけの依存追加は禁止する (MUST NOT)。

**根拠**: 依存が少ないほど macOS の新 SDK への追随が速く、ビルドの再現性が保たれる。

### IV. 安全なエージェント実行と秘密情報の保護

本アプリは外部プロセスと資格情報を扱うため、以下を無条件に守る。

- App Sandbox は有効に保つ (MUST)。entitlement の追加は必要最小限とし、追加理由を
  `plan.md` に記録する (MUST)。
- エージェントプロセスの起動・停止は、常にユーザーの明示的操作を起点とする (MUST)。
  ユーザーの同意なくバックグラウンドで任意コマンドを実行してはならない (MUST NOT)。
- 実行したコマンド、引数、開始・終了時刻、終了コードを監査可能な形で記録する (MUST)。
- API キー・トークン等の資格情報は Keychain に保存する (MUST)。`UserDefaults`、平文ファイル、
  ソースコードへの格納は禁止 (MUST NOT)。
- ログ出力および画面表示では秘密情報をマスクする (MUST)。エージェント出力をそのまま
  ログへ転記する場合も、既知の秘密パターンのマスキングを通す。

**根拠**: 任意プロセスを起動できるツールは、そのまま攻撃対象になりうる。監査可能性と
最小権限が、ユーザーが安心して常用できる前提条件である。

### V. 仕様駆動開発 (Spec Kit)

一定規模以上の変更は Spec Kit のサイクルを通す (MUST)。

- 新機能、ユーザーに見える挙動の変更、データモデルまたは Repository プロトコルの変更は、
  `speckit-specify` → `speckit-plan` → `speckit-tasks` → `speckit-implement` を経由する (MUST)。
- バグ修正、文言修正、リファクタリング、依存を伴わない小改修は直接実装してよい (MAY)。
- 実装が仕様から逸脱した場合は、コードではなく `spec.md` / `plan.md` を先に更新して
  整合させる (MUST)。逸脱を未記録のまま残してはならない (MUST NOT)。

**根拠**: 本プロジェクトはエージェント支援開発を前提とする。仕様が実装から乖離した瞬間、
エージェントへの入力が壊れ、生産性の前提そのものが失われる。

## 追加制約 (プラットフォームと技術スタック)

- 対象プラットフォームは macOS のみ。iOS / iPadOS 対応は本憲法の対象外であり、
  導入する場合は憲法改正を要する。
- UI は SwiftUI で構築する。AppKit の利用は SwiftUI で実現できない機能に限り、
  `NSViewRepresentable` 等で局所化する (MUST)。
- 現行のビルド設定 (`SDKROOT = macosx`、`MACOSX_DEPLOYMENT_TARGET = 26.5`、Swift 5.0 言語モード)
  を基準とする。これらの変更は理由を記録した上で行う (MUST)。
- 並行処理は Swift Concurrency (`async`/`await`, `Task`, actor) を用いる。UI 更新は
  メインアクター上で行う (MUST)。生の `DispatchQueue` の新規使用は避ける (SHOULD NOT)。
- ログ出力は `OSLog` を用い、`print` によるデバッグ出力をコミットに残さない (MUST NOT)。

## 開発ワークフローと品質ゲート

- マージ前に `xcodebuild -project AgentPluser.xcodeproj -scheme AgentPluser -configuration Debug build`
  が成功しなければならない (MUST)。
- テストターゲット存在後は、マージ前に
  `xcodebuild -project AgentPluser.xcodeproj -scheme AgentPluser -destination 'platform=macOS' test`
  が成功しなければならない (MUST)。
- 新規警告を増やしてはならない (MUST NOT)。既存警告の解消は歓迎する。
- `.claude/skills/` と `.agents/skills/` は Spec Kit が同期する複製である。手作業で編集せず、
  Spec Kit ツール経由で更新する (MUST)。
- 変更が原則 I〜V のいずれかに違反する場合、実装前に本憲法の改正提案を行う (MUST)。
  「今回だけの例外」を暗黙に積み上げてはならない (MUST NOT)。

## Governance

本憲法は、本リポジトリにおける他のあらゆる慣行に優先する。CLAUDE.md やスキル定義が
本憲法と矛盾する場合、本憲法が優先し、矛盾側を修正する。

**改正手続き**: 改正は `.specify/memory/constitution.md` の変更として提案し、変更理由、
影響を受ける既存コード、移行方針を記載する。改正が承認された時点で `Last Amended` を更新する。

**バージョニング方針**: セマンティックバージョニングに従う。

- MAJOR: 原則の削除、または後方非互換な再定義。
- MINOR: 原則・セクションの追加、または指針の実質的な拡張。
- PATCH: 文言修正、明確化、意味を変えない調整。

**遵守確認**: すべての変更レビューは、原則 I〜V への適合を確認する。`speckit-plan` および
`speckit-analyze` は本憲法を憲法チェックの入力として参照する。複雑さを持ち込む設計判断は、
より単純な代替案を退けた理由を `plan.md` に記録しなければならない。

**Version**: 1.0.0 | **Ratified**: 2026-08-14 | **Last Amended**: 2026-08-14
