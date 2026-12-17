# タスク一覧

> 最終更新: 2026-12-17
>
> フェーズ番号は **ID（追加順）** であり、実装の優先順位ではありません。未着手フェーズ（12 以降）の **実装順は [10-roadmap.md](./10-roadmap.md) を正準** とします。

## 目次

- [フェーズ0: プロジェクト基盤](#フェーズ0-プロジェクト基盤)
- [フェーズ1: 画面実装](#フェーズ1-画面実装)
- [フェーズ2: Ollama連携](#フェーズ2-ollama連携)
- [フェーズ3: 会話履歴の永続化](#フェーズ3-会話履歴の永続化)
- [フェーズ4: セキュリティ対策](#フェーズ4-セキュリティ対策)
- [フェーズ5: E2Eテスト](#フェーズ5-e2eテスト)
- [フェーズ6: CI](#フェーズ6-ci)
- [フェーズ7: 既存機能の改善・バグ修正](#フェーズ7-既存機能の改善バグ修正)
- [フェーズ8: 新機能](#フェーズ8-新機能)
- [フェーズ9: ドキュメント整理](#フェーズ9-ドキュメント整理)
- [フェーズ10: CI環境構築・修正](#フェーズ10-ci環境構築修正)
- [フェーズ11: マニュアル・レポート](#フェーズ11-マニュアルレポート)
- [フェーズ12: 音声対話機能](#フェーズ12-音声対話機能)
  - [12-1: 調査・設計](#12-1-調査設計)
  - [12-2: 音声入力（STT: Speech-to-Text）](#12-2-音声入力stt-speech-to-text)
  - [12-3: 音声出力（TTS: Text-to-Speech）](#12-3-音声出力tts-text-to-speech)
  - [12-4: 音声対話UI](#12-4-音声対話ui)
  - [12-5: 統合・最適化](#12-5-統合最適化)
  - [12-6: E2Eテスト](#12-6-e2eテスト)
  - [12-7: ドキュメント](#12-7-ドキュメント)
- [フェーズ13: 画像添付機能（マルチモーダル対応）](#フェーズ13-画像添付機能マルチモーダル対応)
  - [13-1: 調査・設計](#13-1-調査設計)
  - [13-2: 画像アップロード](#13-2-画像アップロード)
  - [13-3: API・バックエンド](#13-3-apiバックエンド)
  - [13-4: チャット表示](#13-4-チャット表示)
  - [13-5: E2Eテスト](#13-5-e2eテスト)
  - [13-6: ドキュメント](#13-6-ドキュメント)
- [フェーズ14: コピー機能の実装・UX改善](#フェーズ14-コピー機能の実装ux改善)
  - [14-1: コピー機能実装](#14-1-コピー機能実装)
  - [14-2: コピーフィードバックUI](#14-2-コピーフィードバックui)
  - [14-3: テスト](#14-3-テスト)
  - [14-4: ドキュメント](#14-4-ドキュメント)
- [フェーズ15: ストリーミング停止ボタン](#フェーズ15-ストリーミング停止ボタン)
  - [15-1: 停止機能実装](#15-1-停止機能実装)
  - [15-2: 停止ボタンUI](#15-2-停止ボタンui)
  - [15-3: テスト](#15-3-テスト)
  - [15-4: 実装中に見つけた問題](#15-4-実装中に見つけた問題)
  - [15-5: ドキュメント](#15-5-ドキュメント)
- [フェーズ16: メッセージ再生成（リトライ）](#フェーズ16-メッセージ再生成リトライ)
  - [16-1: 再生成機能実装](#16-1-再生成機能実装)
  - [16-2: 再生成UI](#16-2-再生成ui)
  - [16-3: E2Eテスト](#16-3-e2eテスト)
  - [16-4: ドキュメント](#16-4-ドキュメント)
- [フェーズ17: システムプロンプト設定](#フェーズ17-システムプロンプト設定)
  - [17-1: 設計・DB](#17-1-設計db)
  - [17-2: API・バックエンド](#17-2-apiバックエンド)
  - [17-3: UI](#17-3-ui)
  - [17-4: E2Eテスト](#17-4-e2eテスト)
  - [17-5: ドキュメント](#17-5-ドキュメント)
- [フェーズ18: 会話検索機能](#フェーズ18-会話検索機能)
  - [18-1: バックエンド](#18-1-バックエンド)
  - [18-2: UI](#18-2-ui)
  - [18-3: E2Eテスト](#18-3-e2eテスト)
  - [18-4: ドキュメント](#18-4-ドキュメント)
- [フェーズ19: 個別メッセージのMarkdownエクスポート](#フェーズ19-個別メッセージのmarkdownエクスポート)
  - [19-1: 個別メッセージコピー](#19-1-個別メッセージコピー)
  - [19-2: 個別メッセージダウンロード](#19-2-個別メッセージダウンロード)
  - [19-3: 会話全体エクスポート（任意）](#19-3-会話全体エクスポート任意)
  - [19-4: E2Eテスト](#19-4-e2eテスト)
  - [19-5: ドキュメント](#19-5-ドキュメント)
- [フェーズ20: シンタックスハイライト・図表レンダリング](#フェーズ20-シンタックスハイライト図表レンダリング)
  - [20-1: シンタックスハイライト](#20-1-シンタックスハイライト)
  - [20-2: Mermaid図表レンダリング](#20-2-mermaid図表レンダリング)
  - [20-3: PlantUML図表レンダリング](#20-3-plantuml図表レンダリング)
  - [20-4: 図表の共通UI](#20-4-図表の共通ui)
  - [20-5: E2Eテスト](#20-5-e2eテスト)
  - [20-6: ドキュメント](#20-6-ドキュメント)
- [フェーズ21: エージェント機能（ツール呼び出し）](#フェーズ21-エージェント機能ツール呼び出し)
  - [21-1: Phase A — ツール呼び出し基盤](#21-1-phase-a--ツール呼び出し基盤)
    - [21-1-1: 型定義・ツールレジストリ](#21-1-1-型定義ツールレジストリ)
    - [21-1-2: 基本ツール実装](#21-1-2-基本ツール実装)
    - [21-1-3: Ollama 連携拡張](#21-1-3-ollama-連携拡張)
    - [21-1-4: エージェントループ実装](#21-1-4-エージェントループ実装)
    - [21-1-5: API 変更](#21-1-5-api-変更)
    - [21-1-6: DB スキーマ変更](#21-1-6-db-スキーマ変更)
    - [21-1-7: フロントエンド基盤](#21-1-7-フロントエンド基盤)
    - [21-1-8: 設定 UI](#21-1-8-設定-ui)
    - [21-1-9: E2E テスト（Phase A）](#21-1-9-e2e-テストphase-a)
  - [21-2: Phase B — 調査系ツール追加](#21-2-phase-b--調査系ツール追加)
    - [21-2-1: Web 検索ツール](#21-2-1-web-検索ツール)
    - [21-2-2: URL 取得ツール](#21-2-2-url-取得ツール)
    - [21-2-3: フロントエンド拡張](#21-2-3-フロントエンド拡張)
    - [21-2-4: E2E テスト（Phase B）](#21-2-4-e2e-テストphase-b)
  - [21-3: Phase C — 自律エージェント化](#21-3-phase-c--自律エージェント化)
    - [21-3-1: システムプロンプト設計](#21-3-1-システムプロンプト設計)
    - [21-3-2: 思考過程の可視化](#21-3-2-思考過程の可視化)
    - [21-3-3: エージェントループの強化](#21-3-3-エージェントループの強化)
    - [21-3-4: E2E テスト（Phase C）](#21-3-4-e2e-テストphase-c)
  - [21-4: ドキュメント](#21-4-ドキュメント)
- [フェーズ22: 開発ルールの拡充（`.claude/rules/`）](#フェーズ22-開発ルールの拡充clauderules)
- [フェーズ23: コードと `.claude/rules/` の乖離解消](#フェーズ23-コードと-clauderules-の乖離解消)
- [フェーズ24: CI 発火条件の最適化](#フェーズ24-ci-発火条件の最適化)
- [フェーズ25: Prettier 整形と品質チェックの CI 機械強制](#フェーズ25-prettier-整形と品質チェックの-ci-機械強制)
- [フェーズ26: リポジトリ全体レビュー指摘の修正・CI 衛生](#フェーズ26-リポジトリ全体レビュー指摘の修正ci-衛生)
  - [26-1: P1 — データ消失・リソース枯渇・操作不能](#26-1-p1--データ消失リソース枯渇操作不能)
  - [26-2: P2 — API 契約・永続化の不整合](#26-2-p2--api-契約永続化の不整合)
  - [26-3: CI 衛生](#26-3-ci-衛生)
- [フェーズ27: ローカル開発環境の負荷軽減・モデル更新](#フェーズ27-ローカル開発環境の負荷軽減モデル更新)
- [フェーズ28: Web 検索の復旧](#フェーズ28-web-検索の復旧)
- [フェーズ29: 現在の日時をモデルに知らせる](#フェーズ29-現在の日時をモデルに知らせる)

## フェーズ0: プロジェクト基盤

- [x] Next.jsプロジェクト初期セットアップ（pnpm, TypeScript, TailwindCSS）
- [x] ESLint + Prettier設定
- [x] Playwright導入・設定
- [x] 環境変数設定（.env.local）
- [x] ディレクトリ構成の作成
- [x] Docker Compose設定（PostgreSQL）
- [x] Prisma導入・スキーマ定義・初回マイグレーション

## フェーズ1: 画面実装

- [x] ルートレイアウト（layout.tsx）作成
- [x] Sidebarコンポーネント実装
- [x] Headerコンポーネント実装
- [x] ChatWindowコンポーネント実装
- [x] ChatBarコンポーネント実装
- [x] Footerコンポーネント実装
- [x] Nordic Frostテーマ（TailwindCSS設定）適用
- [x] レスポンシブデザイン対応

## フェーズ2: Ollama連携

- [x] Ollamaクライアント実装（lib/ollama.ts）
- [x] Route Handler実装（POST /api/chat）
- [x] ストリーミングレスポンス実装
- [x] フロントエンドのストリーミング表示実装
- [x] エラーハンドリング（接続失敗、タイムアウト等）

## フェーズ3: 会話履歴の永続化

- [x] Prismaクライアント実装（lib/prisma.ts）
- [x] 会話CRUD API実装（/api/conversations）
- [x] メッセージCRUD API実装（/api/conversations/[id]/messages）
- [x] サイドバーに会話一覧を表示
- [x] 会話の選択・切り替え機能
- [x] 新規会話の作成機能
- [x] 会話の削除機能
- [x] チャット送信時のDB保存連携

## フェーズ4: セキュリティ対策

- [x] CSPヘッダー設定（next.config.ts）
- [x] 入力バリデーション実装（フロントエンド: 空入力・10,000文字制限）
- [x] 入力バリデーション実装（API: 空入力・10,000文字制限・型チェック・UUIDフォーマット）
- [x] エラーハンドリング統一（API共通のエラーレスポンス形式）
- [x] 環境変数の.gitignore確認

## フェーズ5: E2Eテスト

※ 全テストファイルに正常系・準正常系・異常系の3分類を必ず含めること

- [x] playwright.config.ts作成（Chromium、失敗時スクリーンショット+トレース、リトライ1回）
- [x] テストデータ管理の共通ヘルパー作成（セットアップ/クリーンアップ）
- [x] チャット機能テスト（chat.spec.ts: 正常系/準正常系/異常系 — 送信、Enter/Shift+Enter、自動スクロール、空入力拒否、文字数制限）
- [x] ストリーミング表示テスト（chat-streaming.spec.ts: 正常系/準正常系/異常系 — リアルタイム表示、応答内容検証、短い応答、接続切断）
- [x] サイドバー操作テスト（sidebar.spec.ts: 正常系/準正常系/異常系 — 会話一覧、選択、0件状態、存在しないID）
- [x] 会話管理テスト（conversation.spec.ts: 正常系/準正常系/異常系 — 作成、切替、削除、永続化、長文保存、削除済みアクセス）
- [x] セキュリティテスト（security.spec.ts: 正常系/準正常系/異常系 — 通常テキスト、HTMLエスケープ、XSS、SQLi、文字数超過）
- [x] レスポンシブテスト（responsive.spec.ts: 正常系/準正常系/異常系 — デスクトップ/モバイル、リサイズ追従、極小ビューポート）
- [x] スクリーンショットテスト（初期表示、チャット中、サイドバー展開、エラー表示、モバイル）

### ユニットテスト（Vitest）導入

- [x] Vitest 導入・`vitest.config.ts` 作成（`tests/unit/**` 対象・`@/*` エイリアス解決・node 環境）
- [x] `pnpm test:unit` / `test:unit:watch` スクリプト追加
- [x] validation.test.ts（isValidUUID・入力上限定数: 正常系/準正常系/異常系）
- [x] calculate.test.ts（式評価パーサー: 優先順位/括弧/単項マイナス/ゼロ除算/不正式 等）
- [x] agent-prompts.test.ts（getPresetById・プリセット不変条件）
- [x] CI に独立ジョブ `unit-test`（`.github/workflows/unit-test.yml`）を追加
- [x] 方針ドキュメント更新（`.claude/rules/testing.md`・`docs/06`・`CLAUDE.md`・`README`）

### インテグレーションテスト（Vitest + Testcontainers）導入

- [x] `@testcontainers/postgresql` 導入・`vitest.integration.config.ts`（globalSetup で使い捨てPostgreSQL起動→`migrate deploy`、setup-env で接続URL注入）
- [x] `pnpm test:integration` スクリプト追加
- [x] conversations.test.ts（作成/一覧: 3分類）
- [x] conversation-delete.test.ts（削除・cascade・UUID400・存在しないID500）
- [x] messages.test.ts（保存/取得・metadata・updatedAt・400/404）
- [x] route handler をブラウザ抜きで直接叩く方式（NextRequest 構築）・実DBで検証
- [x] CI に独立ジョブ `integration-test`（`.github/workflows/integration-test.yml`。Docker のみ・Ollama不要）を追加
- [x] 方針ドキュメント更新（3層構成へ改定）
- [x] IT 補強＋エラー契約の移譲: `/api/chat`・`/api/models` を Ollama fetch スタブで検証（`helpers/ollama-stub.ts`）。Ollamaダウン→502・空/超過/不正JSON→400 を IT 化（E2E の障害注入から移譲）。層分担（契約=IT / UI描画=E2E）を testing.md・docs/06 に明文化

## フェーズ6: CI

- [x] GitHub Actionsワークフロー作成（push/PR to main）
- [x] CI環境でのDocker Compose + Ollama + Playwright実行
- [x] テスト結果・スクリーンショット・トレースをArtifactにアップロード

## フェーズ7: 既存機能の改善・バグ修正

- [x] IME入力対応（日本語入力中のEnterで送信されない改善 — compositionstart/end対応）
- [x] New Conversationボタンの動作改善（クリック時のUX見直し）
- [x] モデル選択機能の実装（Ollamaの利用可能モデル一覧取得 → Header上で選択可能に）

## フェーズ8: 新機能

- [x] 設定画面の実装（設定ボタンにonClick追加、設定モーダル/ページ作成）
- [x] マークダウン表示対応（AIレスポンスのコードブロック・リスト等を整形表示）
- [x] 会話タイトル自動生成（最初のメッセージ内容からLLMでタイトル生成）
- [x] テーマ切替（Nordic Frost以外のテーマ対応、設定画面から切替）

## フェーズ9: ドキュメント整理

- [x] docs/01-requirements.md 更新（追加機能の要件反映）
- [x] docs/02-architecture.md 更新（新コンポーネント・API・テーマシステム・ディレクトリ構成反映）
- [x] docs/03-api-design.md 更新（GET /api/models、POST generate-title、modelパラメータ追加）
- [x] docs/05-security.md 更新（react-markdownのXSSセキュリティ記述追加）
- [x] docs/06-testing.md 更新（新機能のテストシナリオ・ファイル構成追加）
- [x] CLAUDE.md 更新（テーマシステム・新コンポーネント・依存パッケージ反映）
- [x] README.md 作成（プロジェクト概要・セットアップ手順・機能一覧）

## フェーズ10: CI環境構築・修正

- [x] GitHub Actionsワークフロー作成（`.github/workflows/e2e-test.yml`）
- [x] CI環境でのディスク容量確保（不要SDK削除）
- [x] CIモデル選定（`qwen3-coder:latest` → `qwen3:0.6b` → `qwen2.5:0.5b`）
- [x] Prismaクライアント生成ステップ追加
- [x] E2EテストのCI対応修正（ウェルカムテキスト、Clipboard API、strict mode、タイムアウト等 計18件）
- [x] ストリーミング完了テストのCIスキップ設定（CPU onlyでは完了しない）
- [x] Shift+EnterテストのCI安定化（明示的キーボード操作）
- [x] CI E2Eテスト全通過確認

## フェーズ11: マニュアル・レポート

- [x] macOS向けセットアップガイド作成（`manuals/setup-guide-macos.md`）
- [x] CI E2Eテストバグレポート作成（`docs/08-ci-e2e-bug-report.md`）
- [x] 全ドキュメント最終更新（CI・マニュアル・バグレポート反映）

## フェーズ12: 音声対話機能

テキストチャットに加え、ローカルLLMとの音声対話を実現する。
マイクで話しかけ → STTでテキスト化 → LLM応答 → TTSで音声再生 の一連フローを構築する。

### 12-1: 調査・設計

- [ ] 音声対話の技術選定（STT: Whisper等、TTS: Web Speech API / Piper等）
- [ ] 音声対話のアーキテクチャ設計（`docs/12-voice-dialogue.md` 作成）
- [ ] 音声対話のデータフロー設計（録音 → STT → LLM → TTS → 再生）

### 12-2: 音声入力（STT: Speech-to-Text）

- [ ] ブラウザでの音声録音機能実装（MediaRecorder API）
- [ ] 音声データのフォーマット・エンコーディング処理
- [ ] STT用 Route Handler 実装（POST /api/speech-to-text）
- [ ] STTモデル連携実装（Whisper等のローカルSTTエンジン）
- [ ] 録音 → テキスト変換の一連フロー結合

### 12-3: 音声出力（TTS: Text-to-Speech）

- [ ] TTS エンジン選定・導入（ローカルTTS or Web Speech API）
- [ ] TTS用 Route Handler 実装（POST /api/text-to-speech）
- [ ] ブラウザでの音声再生機能実装（Audio API）
- [ ] テキスト → 音声変換・再生の一連フロー結合

### 12-4: 音声対話UI

- [ ] マイクボタンコンポーネント実装（ChatBarに追加）
- [ ] 録音中インジケーター（波形アニメーション等）
- [ ] AI応答の音声再生コントロール（再生/停止ボタン）
- [ ] 音声対話設定の追加（設定モーダルに音声ON/OFF・言語選択等）

### 12-5: 統合・最適化

- [ ] 既存チャットフローとの統合（音声入力 → テキスト表示 → LLM → 音声出力）
- [ ] ストリーミング応答との連携（テキスト蓄積後にTTS変換）
- [ ] エラーハンドリング（マイク権限拒否、STT/TTS失敗、デバイス未検出等）
- [ ] レスポンシブデザイン対応（モバイルでの音声操作）

### 12-6: E2Eテスト

- [ ] 音声対話E2Eテスト作成（voice-dialogue.spec.ts: 正常系/準正常系/異常系）
- [ ] マイクUI操作テスト（ボタン表示、録音状態切替、権限拒否時の表示）
- [ ] 音声再生テスト（再生/停止コントロール、エラー表示）

### 12-7: ドキュメント

- [ ] `docs/12-voice-dialogue.md` 作成（音声対話設計書）
- [ ] 既存ドキュメント更新（requirements, architecture, API設計, CLAUDE.md等）

## フェーズ13: 画像添付機能（マルチモーダル対応）

チャットに画像を添付し、画像に対応したモデル（既定の `qwen3.8:27b` 等）に画像を渡して応答を得る。設計は [13-image-attachment.md](./13-image-attachment.md)。 — #6（2026-10-26 完了。サブ issue: 13-A 保存と API #180・13-B 画面 #181）

### 13-1: 調査・設計

- [x] マルチモーダル対応の技術調査（Ollama images API、対応モデル一覧。`/api/show` の `capabilities`・形式・解像度とトークン数・非対応モデルの 400）
- [x] 画像添付のアーキテクチャ設計（データフロー・保存方式の決定。`docs/13-image-attachment.md`）

### 13-2: 画像アップロード

- [x] 画像選択UI実装（ChatBarにファイル添付ボタン追加。`AttachButton`。#181）
- [x] ドラッグ＆ドロップによる画像添付対応（入力欄の上で受け、ドラッグ中は枠の色を変える。#181）
- [x] クリップボードからの画像貼り付け対応（Ctrl+V / Cmd+V。文字の貼り付けはそのまま。#181）
- [x] 画像プレビュー表示（送信前の確認・削除。`AttachmentPreview`。#181）
- [x] 画像バリデーション（PNG・JPEG・WebP・GIF、元のファイル 20MB・1 メッセージ 4 枚。ブラウザで長辺 1,280px に縮小・再エンコード。#181）

### 13-3: API・バックエンド

- [x] 画像のBase64エンコーディング処理（保存 API で復号し、`/api/chat` で DB から読んで Base64 にする。#180）
- [x] POST /api/chat の拡張（`imageIds`。送信する質問と履歴の添付を ID で受け、新しい順に 8 枚まで渡す。#180）
- [x] Ollama API連携の拡張（images フィールド送信・`/api/show` の `capabilities` で vision を判定。`/api/models` の `visionModels`。#180）
- [x] マルチモーダル非対応モデル使用時のエラーハンドリング（送信する質問に画像があれば 400、履歴だけなら画像を外して注記。#180）

### 13-4: チャット表示

- [x] チャット履歴内の画像表示コンポーネント実装（`MessageImages`。#181）
- [x] 画像のサムネイル表示・クリックで拡大表示（`ImageZoomDialog`。#181）
- [x] 画像付きメッセージのDB保存方式実装（`Attachment` テーブル・`bytea`・`GET /api/attachments/[id]`。#180）
- [x] 画像付きメッセージの復元表示（会話切替・リロード時。`GET /api/attachments/[id]` で表示。#181）

### 13-5: E2Eテスト

- [x] 画像添付E2Eテスト作成（image-attachment.spec.ts: 正常系/準正常系/異常系。送信して応答を得るテストは画像に対応したモデルのときだけ。#181）
- [x] 画像アップロードUIテスト（添付・プレビュー・削除・バリデーション。D&D・貼り付け・縮小を含む。#181）

### 13-6: ドキュメント

- [x] `docs/13-image-attachment.md` 作成（画像添付設計書）
- [x] 既存ドキュメント更新（API設計、architecture、CLAUDE.md等。13-A で API・DB、13-B で要件・画面・テスト・README）

## フェーズ14: コピー機能の実装・UX改善

AI応答のコピーボタンは `navigator.clipboard.writeText` を呼ぶだけで、成否の表示が無く、失敗（非 secure context で `navigator.clipboard` が無い場合など）も黙って捨てていた（起票時の「onClick ハンドラなし」はその後に解消済み）。
コピー機能の補強と、コピー結果のビジュアルフィードバックを追加する。 — #7

### 14-1: コピー機能実装

- [x] AI応答全体のコピー機能実装（Markdown の原文をコピー。`CopyButton` に置き換え、`aria-label="コピー"` は維持）
- [x] コードブロック個別のコピーボタン追加（MarkdownContent.tsx。構文木から中身を取り出し、末尾の改行を落とす。ホバーの無いスマホでも押せるよう常に表示）
- [x] Clipboard API 非対応環境へのフォールバック（`lib/clipboard.ts`。Clipboard API が無い・拒否された場合は `execCommand('copy')`）

### 14-2: コピーフィードバックUI

- [x] コピー完了時のアイコン変化（Copy → Check アイコンに一時切替）
- [x] コピー完了の表示（「コピーしました」。トーストの仕組みは持たず、ボタン横に `role="status"` で表示）
- [x] フィードバックの自動リセット（`useCopyFeedback`。2 秒後に元のアイコンに戻す。表示中の再コピーで延長）
- [x] コピー失敗時のエラー表示（TriangleAlert ＋「コピーに失敗しました」）

### 14-3: テスト

- [x] UT（`clipboard.test.ts`: コピー手段の選択と失敗の判定。正常系/準正常系/異常系）
- [x] コピー機能E2Eテスト作成（`copy.spec.ts`: 正常系/準正常系/異常系。会話は API で投入しモデルに依存しない）
- [x] コピーボタン操作テスト（クリック、クリップボードの中身、フィードバック表示、リセット確認、代わりのコピー、失敗表示）
- [x] 代わりのコピーを壊すと準正常系の E2E が落ちることを確認（テストが代わりの経路を通っていることの裏付け）

### 14-4: ドキュメント

- [x] 既存ドキュメント更新（`CLAUDE.md`・`docs/01`・`docs/02`・`docs/04`・`docs/06`）
- [x] E2E の障害注入の例外を、通信の境界（`page.route`）からブラウザ API の境界（`page.addInitScript`）まで広げる（`testing.md`・`docs/06`）

## フェーズ15: ストリーミング停止ボタン

AI応答のストリーミング生成中に「Stop」ボタンで中断できるようにする。
ローカルLLMは応答が遅い場合があり、不要な長文生成を途中で止めたい需要がある。 — #8

着手時点の問題: `useChat` の `AbortController` を abort する手段が無く、中断時は途中の本文を表示したまま保存しなかった（再読み込みで消える）。サーバーは通常モードで `request.signal` も `cancel()` も扱わず、ブラウザが切れても Ollama への接続を切らなかった。エージェントでは閉じたストリームへの書き込み例外が JSON 解析の `catch` に握りつぶされ、接続が切れてもループ（Ollama への問い合わせ・ツール実行）が最後まで回り続けていた。

### 15-1: 停止機能実装

- [x] AbortController によるfetchリクエストの中断機能実装（`useChat` の `stopGeneration`）
- [x] ストリーミング中断時のOllama側リソース解放（`streamChat` に `signal`。通常モードは `request.signal` とストリームの `cancel()`、エージェントは両者を `AbortSignal.any` でまとめ、`fetch`・ツールに伝えて次のラウンドへ進まない）
- [x] 中断時の部分応答のDB保存（方針: 途中までの本文を `metadata.interrupted` 付きで保存。本文が空なら応答を残さない）
- [x] ストリーミング状態管理の拡張（`aborting` は作らない。abort はその場で読み取りを止め、待ちの状態が生じないため）
- [x] Ollama の応答前に停止された場合は 499 を返し、接続エラーとして記録しない

### 15-2: 停止ボタンUI

- [x] ストリーミング中のStopボタン表示（送信ボタンと切替。`aria-label="生成を停止"`、送信ボタンの `type="submit"` は維持）
- [x] 停止のフィードバック表示（停止した応答の下に「生成を中断しました」）
- [x] キーボードショートカット対応（入力欄での Escape。IME の変換中は除く。ドロワー・モーダルの Escape と衝突させないため入力欄に限る）

### 15-3: テスト

- [x] UT（`message-metadata.test.ts`: `interrupted` の組み立て・検証）
- [x] IT（`chat-stop.test.ts`: 通常モードの cancel・`request.signal`・499、エージェントのツール中断と次ラウンドの停止）。修正前のコードで 7 件中 6 件が落ちることを確認（残る 1 件は停止以外の失敗を従来どおりエラーにする退行確認）
- [x] ストリーミング停止E2Eテスト作成（`streaming-stop.spec.ts`: 正常系/準正常系/異常系）。4 周連続（20 件）で安定することを確認

### 15-4: 実装中に見つけた問題

- [x] タイトル生成に生成トークン数の上限（`num_predict: 64`）を付ける。`qwen2.5:0.5b` は約 10% の割合でタイトルの指示を外れて本文の依頼に答え続け、数分間 Ollama を占有してチャットを待たせていた（停止した応答でもタイトルを生成するようにしたことで E2E に表れた）
- [x] E2E: `page.route` で遅らせたリクエストを `continue` すると、ページが中断した後でもサーバーへ転送され、受け手のいない生成が Ollama を占有する。転送せず `fulfill` で返す

### 15-5: ドキュメント

- [x] 既存ドキュメント更新（`docs/01`・`docs/02`・`docs/03`・`docs/04`・`docs/06`・`docs/09`・`docs/models/qwen2.5-0.5b.md`・`.claude/rules/api.md`）

## フェーズ16: メッセージ再生成（リトライ）

AIの応答が不満なとき、同じ質問で応答を再生成する機能。 — #9

着手時点の問題: `useChat` は表示用のメッセージ ID をクライアントで採番し、DB には別の ID で保存していた（`POST` の戻り値を捨てていた）ため、送信直後の応答を DB 上で特定できなかった。また issue の「旧応答を先に削除してから再送」の順では、生成の失敗・本文前の停止で旧応答も新応答も残らない。

### 16-1: 再生成機能実装

- [x] 最後のAI応答を同じメッセージで再送信するロジック（`lib/regenerate.ts` の `findRegenerateTarget` で対象と送り直す質問・履歴を求め、`useChat` の `regenerate` が旧応答と同じ ID・位置で生成する）
- [x] 再生成時のDB更新（方針: 先に削除せず、生成し終えてから `PUT /api/conversations/[id]/messages/[messageId]` で置き換える。失敗・本文前の停止では旧応答に戻し DB は書き換えない）
- [x] 画面と DB の ID を揃える（`POST` でクライアント採番の `id` を受け付ける。重複は 409 とし、保存の再試行で 409 なら前回の保存が届いていたものとして成功扱い）
- [x] ストリーミング中は再生成ボタンを無効化

### 16-2: 再生成UI

- [x] AI応答メッセージ下部に再生成ボタン（`RefreshCw`）配置。最後の保存済みの応答にだけ出す
- [x] 再生成中のローディング表示（旧応答を空の応答に差し替え、既存の最初のチャンク待ちのアニメーションと停止ボタンを使う）
- [x] 再生成完了時のフィードバック（新しい応答への置き換えで示す。トーストは出さない。置き換えの保存に失敗した場合は既存の保存失敗表示と再試行）

### 16-3: テスト

- [x] UT（`regenerate.test.ts`: 対象の判定・送り直す履歴の範囲、`request-body.test.ts`: `id`・置き換えボディの検証）
- [x] IT（`message-replace.test.ts`: 置き換え・対象の制限・metadata の消去・ロールバック、`messages.test.ts`: クライアント採番の `id`・重複 409）
- [x] メッセージ再生成E2Eテスト作成（`regenerate.spec.ts`: 正常系/準正常系/異常系）。4 周連続（20 件）で安定することを確認
- [x] 長い応答を生成中にするヘルパーを `streaming-stop.spec.ts` から `helpers/long-answer.ts` へ移す（参照が 2 箇所目になったため）

### 16-4: ドキュメント

- [x] 既存ドキュメント更新（`CLAUDE.md`・`docs/01`・`docs/02`・`docs/03`・`docs/04`・`docs/06`・`.claude/rules/api.md`）

## フェーズ17: システムプロンプト設定

AIの人格・役割をカスタマイズするシステムプロンプト機能。
会話ごとに「翻訳者」「コードレビュアー」「日本語教師」等の役割を設定できる。 — #10

着手時点の問題: `/api/chat` は `systemPrompt` を受け付けていたが、使うのはエージェントモードだけで、通常チャットでは無視していた。エージェントのプリセット（リサーチャー等）は localStorage にアプリ全体で 1 つ持つだけで、会話ごとの役割は無かった。

### 17-1: 設計・DB

- [x] システムプロンプトの保存方式決定（会話単位。DB の会話に本文だけを保存し、プリセットの ID は持たない。表示名は本文から逆引き）
- [x] DBスキーマ拡張（`Conversation.systemPrompt String?`。null は役割なし）
- [x] マイグレーション作成・実行（`20261022133223_add_conversation_system_prompt`）

### 17-2: API・バックエンド

- [x] POST /api/chat の拡張（system ロールメッセージの先頭挿入。通常モードでも付けるようにし、エージェントと同じ `lib/ollama.ts` の `withSystemPrompt` を使う）
- [x] 会話作成/更新APIでシステムプロンプトを保存（`POST /api/conversations` の `systemPrompt`、新設の `PATCH /api/conversations/[id]`。一覧も `systemPrompt` を返す）
- [x] プリセットテンプレートの管理（`lib/system-prompt.ts` の `ROLE_PRESETS`: 翻訳者・コードレビュアー・日本語教師）
- [x] エージェントモードとの組み合わせ（会話の役割を先に、エージェントのプリセットを後に連結して送る `buildSystemPrompt`）。役割の上限は連結後も `/api/chat` の上限に収まる 5,000 文字（`MAX_CONVERSATION_SYSTEM_PROMPT_LENGTH`）

### 17-3: UI

- [x] ~~設定モーダルにシステムプロンプト入力欄追加~~ → 会話ごとに持つため、設定モーダルではなくヘッダーの役割ボタンから開く `RoleDialog` で編集する
- [x] プリセット選択（ドロップダウンではなくボタン。選ぶと本文が入り、書き換え可能。「役割なし」で外す）
- [x] 会話ごとのシステムプロンプト表示・編集（会話を作る前に選んだ役割は下書きに持ち、最初の送信で会話と同時に保存。新規会話は役割なしで始まる）
- [x] 現在のシステムプロンプトのインジケーター表示（ヘッダーに表示名。モバイル幅はアイコンのみ）
- [x] 320px 幅でヘッダーがはみ出さない（役割ボタンの追加で幅が足りなくなり、モデル選択が右端を越え「Node: Local」が役割ボタンに重なったため、縮むのはモデル選択だけにして名前を省略表示する。`mobile-navigation.spec.ts` の異常系で検出）

### 17-4: テスト

- [x] UT（`system-prompt.test.ts`: 連結・表示名・上限の不変条件・system メッセージの付与、`request-body.test.ts`: 作成・変更のボディ検証）
- [x] IT（`conversation-update.test.ts`: PATCH の保存・外す・400/404/500、`conversations.test.ts`: 作成時の役割・一覧の項目、`chat.test.ts`: 通常モードでの system メッセージ）
- [x] システムプロンプトE2Eテスト作成（system-prompt.spec.ts: 正常系/準正常系/異常系）

### 17-5: ドキュメント

- [x] 既存ドキュメント更新（`CLAUDE.md`・`docs/01`・`docs/02`・`docs/03`・`docs/04`・`docs/06`・`docs/09`・`.claude/rules/api.md`・`database.md`・`error-handling.md`）

## フェーズ18: 会話検索機能

サイドバーに検索バーを追加し、過去の会話・メッセージをキーワードで全文検索する。 — #11（2026-10-24 着手）

### 18-1: バックエンド

- [x] 検索用API実装（`GET /api/conversations/search?q=キーワード&offset=0`。空白で区切った語の AND・5 語・100 文字まで）
- [x] PostgreSQL検索実装（会話タイトル + メッセージ本文の ILIKE。`metadata` は対象外。Prisma の `contains` が `%`・`_` をエスケープしないため、`escapeLikePattern` でエスケープ）
- [x] 検索結果のページネーション（20 件ずつ・`hasMore`。同じ更新日時でも順序が揺れないよう id でも並べる）

### 18-2: UI

- [x] サイドバーに検索バー追加（虫眼鏡アイコン + 入力欄。モバイルのドロワーにも出る）
- [x] 検索結果一覧の表示（マッチした会話 + 最初に一致したメッセージの前後 40 文字のスニペット）
- [x] 検索結果から会話への遷移
- [x] 検索キーワードのハイライト表示（文字列を分割して `<mark>` で囲む。HTML は組み立てない）
- [x] デバウンス処理（入力が 300ms 止まってから検索。新しい検索で前の要求を中断）
- [x] × ボタン・Escape で検索をやめて履歴一覧に戻る（ドロワーでは Escape で閉じずに検索だけをやめる）

### 18-3: テスト

- [x] UT（`search.test.ts`）・IT（`conversations-search.test.ts`。エスケープを外すと `%`・`_` の検証が落ちることを確認）
- [x] 会話検索E2Eテスト作成（`search.spec.ts`: 正常系/準正常系/異常系）。3 周連続（18 件）で安定することを確認
- [x] `conversation-switch.spec.ts` の後片付けの停止を、生成中のときだけにする（続きを確かめた直後に生成が終わると、停止ボタンが消えて 180 秒待っていた）

### 18-4: ドキュメント

- [x] 既存ドキュメント更新（`docs/01`・`docs/02`・`docs/03`・`docs/04`・`docs/06`・`.claude/rules/api.md`・`CLAUDE.md`）

## フェーズ19: 個別メッセージのMarkdownエクスポート

AI応答の個別メッセージをMarkdown形式でコピー・ダウンロードする機能。
全会話ではなく、特定の1応答だけを取り出したい需要に対応する。 — #12（2026-10-24 着手）

### 19-1: 個別メッセージコピー

- [x] AI応答メッセージの生Markdown（レンダリング前のテキスト）をコピーする機能（フェーズ14 のコピーボタンが `msg.content`（原文）をコピーするため、実装済み）
- [x] コピーボタンのUI配置（フェーズ14 の「コピー」ボタンを使う。Markdown 用のボタンは別に足さない）
- [x] コピー完了のフィードバック表示（フェーズ14 と共通）

### 19-2: 個別メッセージダウンロード

- [x] AI応答1件を .md ファイルとしてダウンロードする機能（中身は原文。`lib/chat/export.ts` の `buildMessageExport`・`lib/shared/download.ts`）
- [x] ダウンロードボタンのUI配置（Download アイコン。「コピー」の隣の「Markdown で保存」）
- [x] ファイル名の自動生成（`<会話のタイトル>_<YYYY-MM-DD_HHmm>.md`。使えない文字・制御文字は `_`、タイトルは 50 文字まで）

### 19-3: 会話全体エクスポート（任意）

- [x] 会話全体をMarkdown形式でエクスポート（見出し・書き出した日時・会話の役割。質問と応答を見出しと `---` で区切って交互に記載。思考過程・ツールの結果は入れない）
- [x] 会話全体をJSON形式でエクスポート（バックアップ用途。`version: 1`、metadata を含めて省かない。読み込みは作らない。#6 で添付画像の `images` を足して `version: 2`）
- [x] エクスポートボタンの追加（サイドバーには会話のメニューが無いため、ヘッダーの「会話を書き出す」にした。表示中の会話を API を叩き直さずに書き出せ、モバイルでもすぐ押せる。形式は共通の `Modal` の `ExportDialog` で選ぶ。新しい会話・生成中は押せない）

### 19-4: E2Eテスト

- [x] エクスポートE2Eテスト作成（export.spec.ts: 正常系/準正常系/異常系。7 件）と UT（export.test.ts。24 件）
- [x] ヘッダーにボタンが増えたため、スクリーンショットの基準画像を撮り直した

### 19-5: ドキュメント

- [x] 既存ドキュメント更新（`docs/01`・`docs/02`・`docs/04`・`docs/06`・`docs/12`・`CLAUDE.md`）

## フェーズ20: シンタックスハイライト・図表レンダリング

コードブロックに言語別のシンタックスハイライトを適用し、
Mermaid / PlantUML のコードブロックを図表としてレンダリングする。 — 親 #13（サブ issue: 20-1 は #144、20-2 は #169（2026-10-25 完了）、20-3 は #171（2026-10-25 完了）、20-4 は #176（2026-10-25 完了））

現状: `react-markdown` でコードブロックは表示されるが全言語同一色（`text-nord-6`）。図表レンダリングは未対応。

着手時点の問題（20-1）: 言語を指定しないコードブロックは `code` に className が付かず、インラインコードの見た目（枠・frost 色）で `pre` の中に描画されていた。

### 20-1: シンタックスハイライト — #144

- [x] ハイライトライブラリの選定・導入（`rehype-highlight` を採用。同期処理でストリーミング中の再描画に追従でき、構文木のまま描画するため生 HTML を埋め込まない。選定理由は `docs/11`）
- [x] Nordテーマ対応のカラースキーム設定（`globals.css` の `.hljs-*` をテーマ変数で色付けし 3 テーマに追従。オレンジ・紫の変数を全テーマに追加）
- [x] MarkdownContent.tsx のコードブロックコンポーネント拡張（ブロック判定を className の有無に変更。言語未指定のブロックはインラインの見た目を打ち消す）
- [x] 言語名の表示（コードブロック上端の見出し行の右側に、コピーボタンと並べて表示。言語未指定なら出さない）
- [x] 対応言語: bash, javascript, typescript, java, go, python, rust, SQL, JSON, YAML, HTML, CSS 等（lowlight の `common` 37 言語。別名 `ts`・`py`・`yml`・`html` 等も解決）
- [x] 言語未指定のブロックは自動判定しない（短いコードの誤判定・ストリーミング中の判定コストを避ける）

### 20-2: Mermaid図表レンダリング — #169

- [x] mermaid ライブラリの導入（npm パッケージ。`^12.1.0`。Mermaid のブロックが現れたときだけ `import('mermaid')` で読み込む）
- [x] `language-mermaid` コードブロックの検出・図表レンダリング（`components.pre` で分岐。SVG を data: URI の `<img>` で表示し、DOM に入れない。生成中はソースのまま、生成が終わってから描く）
- [x] Mermaid図表のNordテーマスタイリング（`theme: 'base'` に CSS 変数の値を渡す。`data-theme` の変化で描き直し、3 テーマに追従）
- [x] レンダリングエラー時のフォールバック表示（ソースコードをそのまま表示し、「図を描けませんでした」と mermaid のメッセージを添える）
- [x] UT（`diagram.test.ts`。17 件）

### 20-3: PlantUML図表レンダリング — #171

- [x] PlantUML レンダリング方式の選定（ローカルサーバー / WASM / Docker）→ Docker の公式 PlantUML サーバー（`jetty-v1.2026.8`）。理由は `docs/11`
- [x] PlantUMLサーバーの導入（`docker-compose.yml` の `plantuml`・CI の E2E の `services:`。`PLANTUML_SECURITY_PROFILE=SANDBOX`・`127.0.0.1:8889`。`PLANTUML_URL`）
- [x] `language-plantuml` コードブロックの検出・図表レンダリング（`plantuml`・`puml`。`POST /api/diagrams/plantuml` 経由で SVG を受け取り、data: URI の `<img>` で表示。生成中はソースのまま）
- [x] レンダリングエラー時のフォールバック表示（ソース + PlantUML の理由と行番号。サーバーに繋がらないときは起動の案内）
- [x] Mermaid の部品の階層の是正（フックを呼ぶ `MermaidDiagram`（molecules）を、表示だけの `DiagramView` と organisms のフック呼び出しに分けた）
- [x] UT（`diagram.test.ts`・`plantuml.test.ts`・`request-body.test.ts`）・IT（`plantuml.test.ts`。13 件）

### 20-4: 図表の共通UI — #176

- [x] 設計（`docs/11` の「図の共通の操作（20-4）」）のレビュー
- [x] 図表のズーム・拡大表示機能（見出し行の「図を拡大」でダイアログを開く。「全体」と 25%〜400% の 8 段階。今の倍率は「全体」でも表示の大きさを測って出す。共通の `Modal` に `size: 'wide'` を追加）
- [x] 図表のPNG/SVGエクスポートボタン（ダイアログの中。Mermaid は画面と同じ地の色を付ける。PNG は元の 2 倍・長辺 8,192px まで。PNG にできないときは理由を出す）
- [x] ソースコード表示と図表表示の切替トグル（見出し行の「ソースを表示」。`aria-pressed`。ブロックごとの状態で保存しない）
- [x] コードブロックの枠と見出し行を `CodeBlockFrame`（共通 molecules）に切り出す。`IconButton` に押せないときの見た目を追加
- [x] UT（`diagram.test.ts`。`stepZoom`・`withBackground`・`getPngSize`）・E2E（`diagram.spec.ts`。8 件）。サーバーを変えないため IT は追加しない

### 20-5: E2Eテスト

- [x] シンタックスハイライトE2Eテスト作成（syntax-highlight.spec.ts: 正常系/準正常系/異常系）。UT は `code-block.test.ts`（言語名の取り出し・本文の連結）
- [x] 図表レンダリングE2Eテスト作成（diagram.spec.ts: 正常系/準正常系/異常系）。Mermaid 9 件（#169）・PlantUML 6 件（#171）・拡大・保存・切り替え 8 件（#176）。E2E の開始前に PlantUML サーバーへの接続を確かめる

### 20-6: ドキュメント

- [x] `docs/11-syntax-highlight-diagrams.md` 作成（シンタックスハイライト・図表レンダリング設計書）。20-1 の分を記載し、図表は未着手として節だけ置く
- [x] 既存ドキュメント更新（20-1 の分: `CLAUDE.md`・`README.md`・`README.en.md`・`docs/01`・`docs/02`・`docs/04`・`docs/05`・`docs/06`・`docs/README.md`・`.claude/rules/frontend.md`・`security.md`・`documentation.md`）
- [x] 既存ドキュメント更新（20-2 の分: `docs/11` の Mermaid の節・`CLAUDE.md`・`README.md`・`README.en.md`・`docs/01`・`docs/02`・`docs/04`・`docs/05`・`docs/06`・`docs/12`・`.claude/rules/security.md`）
- [x] 既存ドキュメント更新（20-3 の分: `docs/11` の PlantUML の節・`CLAUDE.md`・`README.md`・`README.en.md`・`docs/01`・`docs/02`・`docs/03`・`docs/04`・`docs/05`・`docs/06`・`docs/08`・`docs/12`・`manuals/setup-guide-macos.md`・`.claude/rules/`（`api.md`・`security.md`・`documentation.md`・`github-actions.md`）・`Makefile`）
- [x] 既存ドキュメント更新（20-4 の分: `docs/11` の「図の共通の操作」の節・`CLAUDE.md`・`docs/01`・`docs/02`・`docs/04`・`docs/06`・`docs/12`）

## フェーズ21: エージェント機能（ツール呼び出し）

LLM がツールを呼び出して外部情報を取得・処理できるエージェント機能。
段階的に構築: Phase A（基盤）→ Phase B（調査系ツール）→ Phase C（自律エージェント）。
設計書: `docs/09-agent-architecture.md`、GitHub issue: #16

### 21-1: Phase A — ツール呼び出し基盤

#### 21-1-1: 型定義・ツールレジストリ

- [x] ツール関連の型定義作成（`lib/tools/types.ts` — OllamaToolDefinition, OllamaToolCall, ToolCallRecord, AgentStreamEvent）
- [x] ツールレジストリ実装（`lib/tools/index.ts` — registerTool, getTool, getAllToolDefinitions, executeTool）
- [x] フロントエンド型拡張（`types/index.ts` — Message に metadata フィールド追加、ToolCallInfo 型追加）

#### 21-1-2: 基本ツール実装

- [x] get_current_datetime ツール実装（`lib/tools/get-current-datetime.ts`）
- [x] calculate ツール実装（`lib/tools/calculate.ts` — 安全な数式パーサー、許可文字の正規表現制限）

#### 21-1-3: Ollama 連携拡張

- [x] `lib/ollama.ts` 拡張 — OllamaChatMessage に tool_calls, role: 'tool' / 'system' 対応追加
- [x] `lib/ollama.ts` 拡張 — streamChat に tools パラメータ追加
- [x] OllamaStreamChunk 型拡張 — tool_calls フィールド追加

#### 21-1-4: エージェントループ実装

- [x] `lib/agent.ts` 作成 — ツール呼び出しループ（最大ラウンド制限付き）
- [x] Ollama レスポンス解析 — テキスト応答 / tool_calls の判定分岐
- [x] ツール実行 → tool ロールでの結果返送 → Ollama 再呼び出しの一連フロー
- [x] 複数ツール同時呼び出し対応（tool_calls 配列の並列実行）

#### 21-1-5: API 変更

- [x] POST /api/chat 拡張 — enableTools / systemPrompt パラメータ追加、NDJSON イベントストリーム対応
- [x] エラーハンドリング — ツール実行失敗、タイムアウト、最大ラウンド超過
- ※ GET /api/tools は実装済（利用可能ツール一覧を返す）。ツール個別選択 UI は設けず、設定 UI で直接プリセット選択方式を採用

#### 21-1-6: DB スキーマ変更

- [x] Message モデルに metadata (Json?) フィールド追加
- [x] Prisma マイグレーション作成・実行
- [x] メッセージ保存 API — metadata フィールド対応

#### 21-1-7: フロントエンド基盤

- [x] useChat フック拡張 — NDJSON パーサー追加、プレーンテキストとの後方互換
- [x] useChat フック拡張 — ツール状態管理（activeToolCall）、メタデータ蓄積
- [x] ToolCallIndicator コンポーネント実装（ツール実行中のスピナー表示）
- [x] ToolCallResult コンポーネント実装（実行結果の折りたたみ表示）
- [x] ChatWindow 変更 — ツール呼び出し情報の表示統合

#### 21-1-8: 設定 UI

- [x] 設定モーダルにエージェント ON/OFF トグル追加
- [x] エージェント設定の状態管理（localStorage 永続化）
- [x] 環境変数追加（AGENT_MAX_TOOL_ROUNDS, AGENT_TOOL_TIMEOUT_MS）

#### 21-1-9: E2E テスト（Phase A）

- [x] エージェント基盤 E2E テスト作成（agent-phase-a.spec.ts: 正常系/準正常系/異常系）
- [x] ツール呼び出し表示テスト（インジケーター表示、結果表示）
- [x] エージェント ON/OFF 切替テスト
- [x] エラーハンドリングテスト（ツール実行失敗、タイムアウト）

### 21-2: Phase B — 調査系ツール追加

#### 21-2-1: Web 検索ツール

- [x] web_search ツール実装（`lib/tools/web-search.ts` — DuckDuckGo HTML API）
- [x] 検索結果のパース・整形（タイトル、URL、スニペット）
- [x] レスポンスサイズ制限（上位5件、3,000文字以内）
- [x] リトライ実装（ネットワーク/5xx: 最大2回1秒、429: Exponential Backoff 2s→4s）

#### 21-2-2: URL 取得ツール

- [x] url_fetch ツール実装（`lib/tools/url-fetch.ts`）
- [x] HTML タグ除去・テキスト抽出処理
- [x] SSRF 防止（DNS解決後 IPv4/IPv6 ブロックリスト、IPv4-mapped IPv6 正規化、redirect: 'error'）
- [x] レスポンスサイズ制限（2MB入力、5,000文字出力）

#### 21-2-3: フロントエンド拡張

- [x] Web 検索結果のリッチ表示（リンク付き検索結果一覧、ToolCallResult に WebSearchResult サブコンポーネント追加）
- [x] URL 取得結果の表示改善

#### 21-2-4: E2E テスト（Phase B）

- [x] Web 検索ツール E2E テスト作成（agent-phase-b.spec.ts: 正常系/準正常系/異常系）
- [x] URL 取得ツール E2E テスト作成（正常系/準正常系/異常系）

### 21-3: Phase C — 自律エージェント化

#### 21-3-1: システムプロンプト設計

- [x] 自律思考を促すシステムプロンプト作成（調査→判断→再調査→まとめ）
- [x] システムプロンプトの設定 UI（設定モーダルでプリセット選択、Tools ON 時のみ表示）
- [x] プリセットプロンプト作成（リサーチャー、分析者、比較レビュアー、なし の4種）— `lib/agent-prompts.ts`

#### 21-3-2: 思考過程の可視化

- [x] AgentThinking コンポーネント実装（`features/chat/components/AgentThinking.tsx`）
- [x] thinking イベントのストリーミング対応（NDJSON に thinking type 追加）
- [x] 思考過程の折りたたみ UI（デフォルト展開、aria-expanded 対応）
- [x] `<think>` タグのストリーム跨ぎ検出（状態マシン `contentBuffer` + `inThinkBlock` 方式）

#### 21-3-3: エージェントループの強化

- [x] LLM の思考テキスト抽出（`<think>` タグ内容を thinking イベントとして送信）
- [x] 実行統計の表示（ラウンド数・所要時間 — done イベントの agentRounds/agentDurationMs）
- [x] systemPrompt をシステムメッセージとして先頭挿入
- [x] useChat の thinkingText 蓄積・done 時の metadata 最終確定（FIFO pendingToolArgs Map）

#### 21-3-4: E2E テスト（Phase C）

- [x] 自律エージェント E2E テスト作成（agent-phase-c.spec.ts: 正常系/準正常系/異常系）
- [x] 思考過程表示テスト（AgentThinking の表示・折りたたみ）
- [x] プリセット localStorage 永続化テスト

### 21-4: ドキュメント

- [x] `docs/09-agent-architecture.md` 最終更新（実装結果の反映）
- [x] 既存ドキュメント更新（requirements, architecture, API設計, testing, CLAUDE.md）

## フェーズ22: 開発ルールの拡充（`.claude/rules/`）

### 22-1: TypeScript 固有規約の明文化

- [x] `.claude/rules/typescript.md` 追加（type/interface の使い分け・型/定数の配置・any 禁止・enum 回避・`import type`・as/! 抑制）
- [x] CLAUDE.md ルールテーブルへ `typescript.md` 行を追加

### 22-2: GitHub issue 運用ルールの明文化

- [x] `.claude/rules/github-issue.md` 追加（ブランチと対で起票・`Closes #N` 自動クローズ・サブ issue・`docs/07-tasks.md` との関係）
- [x] CLAUDE.md ルールテーブルへ `github-issue.md` 行を追加

### 22-3: ドキュメント同期

- [x] `docs/04-development-rules.md` に新規ルールへの参照を追記

## フェーズ23: コードと `.claude/rules/` の乖離解消

親 issue: #70（`.claude/rules/` 11 ルールに対する照合で検出した乖離 15 件）

### 23-1: 挙動の不整合（バグ相当）

- [x] `MAX_MESSAGE_LENGTH` の 3 重定義を単一化し、メッセージ保存 API の長さ検証漏れを修正 — #71
  - [x] `MAX_TITLE_LENGTH` の未使用も解消（generate-title の切り詰め・会話作成時の検証に適用）
- [x] `/api/conversations/[id]/messages` に UUID 検証を追加し 400 契約を統一 — #72

### 23-2: 規約への追従（機械強制の追加を含む）

- [x] 型のみの import を `import type` に統一し ESLint で機械強制 — #73
  - [x] `verbatimModuleSyntax: true` を有効化（新規型エラーなしを確認）
- [x] `any` キャストを `Prisma.InputJsonObject` の型ガードで解消し、残るキャストに根拠コメントを付与 — #74
  - [x] `src/` から `any` と `eslint-disable no-explicit-any` が 0 件になったことを確認
- [x] `ThemeId` / `THEMES` を `types/theme.ts` へ昇格し `as const` + 型導出に揃える — #75
  - [x] `as ThemeId` アサーションを型ガード `isThemeId` で解消
  - [x] テーマ切替の E2E（`theme.spec.ts`）を新規追加（従来カバレッジ 0 件）

### 23-3: テスト

- [x] 3分類必須の欠落を解消（conversations IT の異常系・debug spec の扱い） — #76
  - [x] デバッグ用スクラッチ 2 件（`debug-console` / `debug-input`）を削除 → `tsc` エラーが 0 件になった
  - [x] `theme.spec.ts` の lint エラー（#85 で見落とし）を修正

### 23-4: ルール記述の修正

- [x] 実装と食い違っているルール記述を修正（error-handling / frontend / typescript / CLAUDE.md） — #77
  - [x] C-1: `error-handling.md` の統一エラーレスポンス節を実態（`{ error: string }` を各 route で直接組む）に修正
  - [x] C-2/C-3: `frontend.md` のサーバー/クライアント分離・ロジック分離を実態に修正
  - [x] C-4: `typescript.md` の `src/constants/` を前向き指針として明示
  - [x] C-5: `CLAUDE.md` の features 構成に constants/・types/ を反映
  - [x] A-7: `typescript.md` の漸進適用条項の対象を既存 `interface` 全体に拡大

### 23-5: 追加検出分
- [x] `generate-title` の独自デフォルトモデルを解消し、Ollama 接続を `lib/ollama.ts` に集約 — #80
  - [x] `chatOnce()`（非ストリーミング）を `ollama.ts` に追加し route の直接 fetch を廃止
  - [x] `features/*/types/` の `.gitkeep` のみの空ディレクトリを削除

## フェーズ24: CI 発火条件の最適化

- [x] `paths-ignore` を 3 ワークフローに追加し、ドキュメントのみの変更で CI を発火させないようにした
- [x] `.claude/rules/testing.md` に「CI の発火条件」節を追加（branch protection との相互作用の注意も記載）
- [x] `CLAUDE.md`・`docs/04`・`docs/06` に発火除外を明記

## フェーズ25: Prettier 整形と品質チェックの CI 機械強制

- [x] `pnpm format` の対象を `front/` 配下全体に拡大し、`.prettierignore` で除外を管理
- [x] 未整形 41 ファイルを `prettier --write .` で一括整形（整形のみの独立コミット）
- [x] `format:check` / `typecheck` スクリプトを追加
- [x] `quality` ワークフローを新設し `lint` / `format:check` / `typecheck` を CI で機械強制
  - CI に lint が無く、規約違反・型エラーを含む変更がマージされ得た状態を解消
- [x] `.git-blame-ignore-revs` に整形コミットを登録し、README に設定手順を記載
- [x] `CLAUDE.md` / `README.md` / `README.en.md` / `docs/04` / `docs/06` / `coding-standards.md` を同期

## フェーズ26: リポジトリ全体レビュー指摘の修正・CI 衛生

2026-07-31 のリポジトリ全体 Codex レビュー（#91〜#97）と CI 点検（#98〜#101）で検出した指摘。新機能（フェーズ12〜20）より先に消化する（順序は [10-roadmap.md](./10-roadmap.md) の Tier 0）。

### 26-1: P1 — データ消失・リソース枯渇・操作不能

- [x] メッセージ保存失敗を検知し、画面表示だけ残るサイレントデータ消失を防ぐ — #91
  - [x] `saveMessage()` で `response.ok` を検証し、失敗したメッセージに失敗表示と再試行ボタンを出す
  - [x] user メッセージの保存を待ってから LLM を呼ぶ（失敗時は呼ばず、再送で保存後に生成）
  - [x] タイトル生成を assistant 応答の保存成功後に限定
  - [x] 保存上限を role 別に分離（user 10,000 / assistant 100,000 文字。`MAX_ASSISTANT_MESSAGE_LENGTH`）
  - [x] メッセージ作成と会話 `updatedAt` 更新をトランザクション化（DB トリガーで障害注入する IT で検証）
- [x] `url_fetch` / `web_search` のレスポンス本文をストリーム制限し、無制限バッファと実行リークを防ぐ — #92
  - [x] `lib/tools/read-body.ts`（`readBodyWithLimit`）で本文をストリーム読み取りし、受信バイト数の上限超過・signal 中断で reader を cancel
  - [x] タイムアウトをヘッダー受信から本文の読了まで有効化（`AbortSignal.any` で期限とエージェントの中断を合流）
  - [x] `runTool()` から `Tool.execute(args, signal)` へ `AbortSignal` を伝播し、タイムアウト時に fetch・本文読み取り・リトライ待機を中断
  - [x] 上限をバイト単位で定義（`url_fetch` 2 MiB / `web_search` 1 MiB）。`Content-Length` は早期拒否の補助、早期 return 時は本文を cancel
  - [x] UT `read-body.test.ts`・IT `chat-agent.test.ts`（サイズ超過・偽装 Content-Length・タイムアウト中断・SSRF・中断後のリトライ停止の tool result）を追加
  - [x] `agent-phase-b.spec.ts` の SSRF / URL 異常系で NDJSON の tool result 内容を検証（LLM が対象 URL を取得した場合のみ）
- [x] モバイル表示でも会話履歴・新規会話・設定へアクセスできる導線を追加する — #93
  - [x] ヘッダーにモバイル用メニューボタン（`aria-expanded` / `aria-controls` / `aria-haspopup`）を追加
  - [x] サイドバーの中身を `SidebarContent` に切り出し、デスクトップの `Sidebar` とモバイルの `SidebarDrawer` で共有
  - [x] `useDrawerDialog` でフォーカス移動・フォーカストラップ・Escape・閉じた後のフォーカス復帰・背景スクロール固定・デスクトップ幅での自動クローズを実装
  - [x] 削除ボタンをドロワーでは常時表示し、デスクトップではキーボードフォーカス時にも表示（`aria-label` 付与）
  - [x] E2E `mobile-navigation.spec.ts` を追加し、`responsive.spec.ts` でメニューボタンの到達性を検証
  - [x] `screenshot.spec.ts` の `mobile-view` ベースラインを更新（メニューボタン追加後のヘッダー。旧画像は許容差 5% で通っていたが、文言・ヘッダーとも古かった）

### 26-2: P2 — API 契約・永続化の不整合

- [x] Route Handler の JSON ボディを実行時検証し、不正な型を 400 で拒否する — #95
  - [x] `lib/request-body.ts` に `readJsonBody` と route ごとの検証関数（`parseChatBody` 等）を追加し、4 つの POST route でボディを `unknown` で受けて検証する
  - [x] 会話履歴の role を `user` / `assistant` に限り、`role` と `content` だけに詰め直して Ollama へ渡す
  - [x] 上限 `MAX_HISTORY_MESSAGES`（1,000 件）・`MAX_SYSTEM_PROMPT_LENGTH`（10,000 文字）を追加。履歴の各 content は保存上限と同じ
  - [x] `POST /api/conversations` は空のボディだけを省略とみなし、構文が不正な JSON・非オブジェクトは 400 にする（従来は構文エラーを握りつぶしていた）
  - [x] クライアントの履歴組み立てを `lib/conversation-history.ts` に切り出し、件数（新しい方から 1,000 件）と role 別の本文長をサーバーの上限内に収める（保存上限を超えて保存に失敗した assistant 応答が画面に残っても、次の送信が 400 にならない）
  - [x] UT `request-body.test.ts`・`conversation-history.test.ts`、IT（4 route の `null`／配列／型不正で 400、DB・Ollama に届かないこと）を追加
- [x] 存在しない会話の DELETE を 500 ではなく 404 で返す — #97
  - [x] `delete` を `deleteMany` に変え、削除件数 0 なら 404（DELETE 1 文の結果で判定し、存在確認と削除の間の競合に強くする）。DB 障害は 500 のまま
  - [x] `useConversations` は削除 API の 404 を削除済みとして扱い、一覧から外す（別タブ等で先に消えた会話が消せない項目として残らない）
  - [x] IT（404・二重削除・トリガーで障害を入れた 500）・E2E（`conversation.spec.ts` の期待値を 404 に、`sidebar.spec.ts` に 404／500 時の一覧の扱い）を更新
- [x] `thinkingText` とエージェント実行統計を `Message.metadata` に永続化する — #94
  - [x] `lib/message-metadata.ts` に metadata の組み立て（`buildMessageMetadata`）と取得時の実行時検証（`parseMessageMetadata`）を追加
  - [x] `useChat` の表示と保存で同じ組み立て関数を使い、`thinkingText`・`agentRounds`・`agentDurationMs` も保存する
  - [x] UT・IT・E2E（`agent-metadata.spec.ts`）を追加
- [x] エージェント最大ラウンド到達時に途中結果を捨てず最終回答へフォールバックする — #96
  - [x] 上限到達後、ツールを渡さない問い合わせで取得済みのツール結果から最終回答を生成する（上限到達の注記を本文の先頭に流す）
  - [x] 最終回答の生成が失敗・空でも `error` にせず、失敗を本文で伝えて `done` で閉じる（クライアントがツール結果ごとメッセージを破棄しないため）
  - [x] `AGENT_MAX_TOOL_ROUNDS`（1〜50）・`AGENT_TOOL_TIMEOUT_MS`（1〜300000）を `lib/agent-config.ts` で検証し、不正・範囲外は既定値へ戻す
  - [x] UT `agent-config.test.ts`・IT `chat-agent-max-rounds.test.ts` を追加。E2E はクライアントの変更が無く、実 LLM で上限到達を決定的に起こせないため追加しない

### 26-3: CI 衛生

- [x] 4 ワークフローの `pnpm install` に `--frozen-lockfile` を付け、lockfile のずれを CI で検出する — #98
  - [x] 現行 lockfile が `package.json` と整合していることを確認（frozen install が成功）
  - [x] `package.json` だけを変更した状態で `ERR_PNPM_OUTDATED_LOCKFILE` により失敗することを確認
- [x] 4 ワークフローの衛生（permissions / concurrency / paths-ignore 重複）を是正し、actionlint を導入する — #99
  - [x] 4 本に `permissions: contents: read` と `concurrency`（PR のときだけ古い実行をキャンセル。main は毎回最後まで実行）を追加
  - [x] `workflow-lint.yml` を新設（常時実行）。actionlint（公式 Docker イメージ 1.7.12・shellcheck 込み）と、4 本の `on:` の一致検査（`yq`）を実行
  - [x] `paths-ignore` の重複は許容（案 A）し、一致を機械検査で担保。required status check を入れる場合は変更判定ジョブ + `if:`（案 C）へ移す方針を明記
  - [x] `.claude/rules/github-actions.md` を追加し、`CLAUDE.md`・`docs/02`・`docs/04`・`docs/06`・`testing.md`・`documentation.md` を同期
- [x] 鍵・`.env` の Git 混入を検出する Secret scan ジョブを追加する — #100
  - [x] `secret-scan.yml` を新設（常時実行）。`git ls-files` から鍵・`.env` 系を検出し、テンプレート（`.example` 等）と `env.d.ts` は除外
  - [x] issue 案の不具合を修正: grep の該当なし（終了コード 1）で `bash -e` が正常時もジョブを落とす点を `|| true` で吸収、非 ASCII パスが引用符付きで出力され素通りする点を `core.quotePath=false` で解消
  - [x] Ubuntu コンテナで代表 18 パス（検出 10・素通り 8）と現リポジトリを検証、actionlint 指摘なし
  - [x] `docs/05`・`security.md` に `.gitignore` の限界とローテーションの方針を追記し、`CLAUDE.md`・`docs/02`・`docs/04`・`docs/06`・`testing.md`・`github-actions.md` を同期
- [x] Dependabot（github-actions）を導入し、Node 20 向けアクションを更新する — #101
  - [x] `.github/dependabot.yml` を追加（github-actions・週次・`cooldown` 7 日・コミット接頭辞 `ci`・マイナー/パッチはグループ化、メジャーは個別 PR）
  - [x] 各アクションのメジャー版（checkout v7・setup-node v7・upload-artifact v7・pnpm/action-setup v6）のリリースノートを確認し、現行の `with:` に影響する破壊的変更が無いことを確認
  - [x] `github-actions.md` に Dependabot 運用（手で一括置換しない・`run:` 内の Docker イメージは対象外）を追記し、`CLAUDE.md`・`docs/02`・`docs/04`・`documentation.md` を同期
  - [x] Dependabot が作る更新 PR（メジャー 4 本: #134 checkout v7・#135 setup-node v7・#136 pnpm/action-setup v6・#137 upload-artifact v7）をレビュー・マージする。差分は `uses:` の版のみで、E2E を含む全チェックの通過と v7 での `playwright-report` のアップロードを確認
  - [x] CI の注記に Node 20 非推奨のメッセージが出ないことを確認（更新前の main `9e6ec6c` では出ていた注記が、更新後の `810ac79` の 6 ワークフローでは出ない）

### 26-4: 依存パッケージの脆弱性解消

- [x] Dependabot セキュリティアラート（npm）を一括解消する — #107
  - [x] `next` / `eslint-config-next` を 16.1.4 → 16.4.2 に更新（critical の RCE 2 件を含む）
  - [x] `vitest` を 4.1.12 に更新（`@vitest/mocker` のパストラバーサル）
  - [x] 現行メジャー内で全依存を更新し、推移依存（hono / undici / postcss / sharp / js-yaml 等）を解消
  - [x] `pnpm audit` の残り 1 件（`braces`：修正版未提供・`eslint-config-next` 経由の lint 時専用）は解消不能として記録
- [x] vite の脆弱性アラート（Dependabot #194〜#196、`launch-editor` 由来）を lockfile の更新で解消する — #139
  - [x] Dependabot の自動修正が失敗する原因を特定: 要求版（8.3.4）と pnpm が推移依存として解決した版（8.3.5）が食い違い、Dependabot が更新を破棄する（`dependency_file_not_resolvable`）
  - [x] `vitest` 経由の推移依存 `vite` を 8.1.4 → 8.3.4 に更新（`package.json` は変更なし。lockfile にある範囲内の版を pnpm が据え置くため、一時的に直接依存として追加・削除して解決し直す）。公開直後の 8.3.5（当日公開）は Dependabot の `cooldown` と同じ方針で採用しない
  - [x] `pnpm audit` の vite の指摘が消え、残りが既知の `braces` 1 件のみであることを確認

## フェーズ27: ローカル開発環境の負荷軽減・モデル更新

ローカル E2E で既定の大モデル（`qwen3-coder-next`、読み込み時約 58GB）が読み込まれ、64GB の Mac でメモリが逼迫した（2026-10-17）。

- [x] ローカル E2E の既定モデルを `qwen2.5:0.5b` にし、大モデルの意図しない読み込みを防ぐ — #110
  - [x] `tests/e2e/helpers/model.ts` に E2E のモデル解決を集約し、`playwright.config.ts` の `webServer.env` で dev サーバーの `OLLAMA_MODEL` に渡す（`E2E_OLLAMA_MODEL` で上書き可）
  - [x] `globalSetup` で、再利用した dev サーバーのモデル不一致・モデル未取得を検出して開始前に止める
  - [x] ツール呼び出し依存の E2E 5 件のスキップ条件を `process.env.CI` から `IS_LIGHT_MODEL` に変更
  - [x] `chat-loading.spec.ts` を、軽量モデルの速い応答でもローディング表示を取りこぼさないよう MutationObserver による監視に変更（10 回連続・リトライなしで全件成功）
  - [x] CI（`E2E_OLLAMA_MODEL`）・`Makefile`・`CLAUDE.md`・`README.md`・`README.en.md`・`docs/02`・`docs/04`・`docs/06`・`.claude/rules/testing.md`・`manuals/setup-guide-macos.md` を同期
- [x] 既存の E2E の不具合を直し、ツール呼び出し系のテストで新しいモデルを判定できるようにする — #115（#111 の前提）
  - [x] 応答の完了待ちを、入力欄が空だと有効にならない送信ボタン待ちから `waitForResponseComplete`（1 文字入力してから有効化を待つ）に変更（8 件）
  - [x] 保存失敗の表示が消えたかの判定を `role="status"` に絞り、dev オーバーレイの同じ文言に一致しないようにする（`conversation.spec.ts` 2 箇所）
  - [x] スクリーンショットの基準画像を 3 件追加し、送信時刻をマスクする。初回コミットのまま古くなっていた `initial-empty` を更新
  - [x] エージェント系 E2E が直接書いていた未取得モデル `qwen3-coder:latest` を `E2E_OLLAMA_MODEL` に置き換える
- [x] Ollama の `message.thinking` を思考過程として表示し、通常チャットの思考の扱いを決める — #116（#111 の前提）
  - [x] `lib/ollama.ts` の `streamChat()` / `chatOnce()` に `think` オプションを追加
  - [x] エージェントで `message.thinking` を 1 回の応答ごとにまとめて `thinking` イベントにする（`<think>` タグの解析は残す）
  - [x] 通常チャットとタイトル生成は `think: false`（`qwen3.8:27b` で最初の文字まで約 5.7 秒 → 約 0.4 秒）
  - [x] ラウンドごとの思考過程を空行で区切って表示する
- [x] Ollama を 0.32 系へ更新し、既定モデルを Qwen3.8-27B へ移行できるか検証する — #111
  - [x] Ollama を 0.40.5 に更新し、`qwen3.8:27b` で通常チャット・エージェント（ツール呼び出し）が動くことを確認（読み込み時 約 17GB。旧既定は約 58GB）
  - [x] 既定モデルを `qwen3.8:27b` に切り替え、転記箇所（`CLAUDE.md`・`README.md`・`README.en.md`・`docs/01`〜`03`・`docs/06`・`docs/09`・`front/.env.example`・`manuals/setup-guide-macos.md`）を同期
  - [x] CI への影響なし（E2E は `E2E_OLLAMA_MODEL=qwen2.5:0.5b` で Ollama 0.30.7 固定のまま。アプリ既定は使わない）
- [x] 使用モデル 3 つの特徴を評価レポート（`docs/models/`）にまとめる — #120
- [x] ESLint の除外にテスト成果物（`playwright-report` 等）を追加し、`.prettierignore` と範囲を揃える — #113
  - [x] `front/eslint.config.mjs` の `globalIgnores` に `playwright-report/**`・`test-results/**`・`blob-report/**`・`src/generated/**` を追加
  - [x] レポート配下の JS が lint 対象外になることを確認（`pnpm lint` はソース由来の指摘のみ）
- [x] `.gitignore` 済みなのに追跡されている `front/test-results/.last-run.json` を追跡から外す — #126
  - [x] `git rm --cached` で追跡のみ解除（ローカルのファイルは残す）。`git ls-files --ignored --cached --exclude-standard` が空になることを確認
- [x] ブランチ命名規約を運用の実態（`<種別>/<名前>`）に合わせる — #128
  - [x] 種別（`feature` / `fix` / `chore` / `docs` / `test`）の使い分けを `docs/04-development-rules.md` に定義し、`CLAUDE.md`・`.claude/rules/github-issue.md` は同ファイルを参照する形に揃える

## フェーズ28: Web 検索の復旧

DuckDuckGo がすべての検索にボット判定の確認ページ（HTTP 202）を返し、`web_search` が検索結果を返せなくなった（2026-10-23）。ツールは確認ページを「0 件」と誤認し、モデルは言い換えた検索を 1 回の応答で最大 17 回繰り返していた。 — #151

- [x] 確認ページを 0 件ではなく拒否のエラーとして返し、リトライしない（`isBotChallenge`。HTTP 202・確認ページの目印で判定。エラー文で言い換えた再検索を止める）
  - [x] UT `web-search.test.ts`（確認ページ・検索結果・0 件の区別）・IT `chat-agent.test.ts`（202 の確認ページで拒否のエラー・1 回で諦める）
- [x] 検索の手段を SearXNG（ローカルの Docker）に切り替え、DuckDuckGo への直接の問い合わせを削除する
  - [x] `docker-compose.yml` に `searxng` サービスを追加（タグ固定・`127.0.0.1:8888` のみ公開・秘密鍵は起動ごとに生成）、`searxng/settings.yml` で JSON API を有効化
  - [x] `web-search.ts` を SearXNG の JSON API に切り替え（`SEARXNG_URL`）。0 件と失敗（応答しない検索エンジン）を区別し、未起動・403 はリトライせず直し方を返す
  - [x] UT `web-search.test.ts`（整形・0 件と失敗の区別・不正な形）・IT `chat-agent.test.ts`（JSON API の呼び出し・未起動・403・応答しない検索エンジン）
  - [x] 実際の SearXNG でエージェントの検索から回答まで動くこと、SearXNG の停止時に起動の手順が返ることを確認
  - [x] `CLAUDE.md`・`README.md`・`README.en.md`・`front/.env.example`・`Makefile`・`docs/02`・`docs/05`・`docs/06`・`docs/09`・`.claude/rules/security.md`・`.claude/rules/testing.md`・`manuals/setup-guide-macos.md` を同期

## フェーズ29: 現在の日時をモデルに知らせる

モデルは学習した時点を「今」と思い込み、「最新」を聞かれると最初の検索で古い年（「PHP latest stable version 2025」等）を使っていた。`get_current_datetime` は最初の検索の後に呼ばれ、プリセットなしでは古い記事を根拠に古い版を最新と答えた。通常モードは学習時点の版を断定していた（2026-10-24 に qwen3.8:27b で再現）。 — #154

- [x] `/api/chat` が毎回、システムプロンプトの後ろに「現在の日時」の節を足す（`lib/current-date.ts` の `withCurrentDate`。サーバーのタイムゾーン。役割が無くても日時だけの system メッセージを付ける）
  - [x] エージェントモード: 検索語の年はこの日時の年を使う・知識と検索結果が食い違えば新しい検索結果を優先する
  - [x] 通常モード: 検索できないため、この日時の時点の情報として断定せず、学習時点の知識だと前置きする
- [x] UT `current-date.test.ts`（書式・タイムゾーン・モードごとの指示・不正なタイムゾーン・空の役割）・IT `chat.test.ts` / `chat-agent.test.ts`（両モードで先頭の system に日時が入る）
- [x] 実モデルで再現をやり直し、最初の検索から今年の年を使い、日時のツールを呼ばずに最新の版を答えることを確認
- [x] `CLAUDE.md`・`docs/02`・`docs/03`・`docs/06`・`docs/09`・`docs/models/qwen3.8-27b.md` を同期

## フェーズ30: ツールの結果の要約と失敗の表示

ツールの結果パネルの見出しには成否・ラベル・所要時間しか出ず、Web 検索が何件返したかは開かないとわからなかった。さらに `web_search`・`url_fetch`・`calculate` は失敗を例外ではなく `"エラー: ..."` の文字列で返すため、`runTool` は失敗も `isError: false` として送り、検索の失敗・0 件でも ✅ が出ていた。 — #150

- [x] ツールの戻り値を構造化する（`ToolOutput`: モデルへ返す文章・`isError`・要約・空の結果）。モデルへ返す文章は変えない
- [x] 各ツールが要約を返す（Web 検索: 件数・0 件、URL 取得: 文字数・省略、計算: 結果、日時: 取得した日時、失敗: 理由）
- [x] `tool_call_result` イベント・`done` の `toolCalls`・保存する metadata に要約・空の結果を載せる（`ToolCallRecord` は `ToolCallInfo` に一本化）
- [x] `ToolCallResult` の見出しに要約を出し、0 件は ✅ と区別、失敗は ❌ と理由を出す
- [x] UT（`web-search.test.ts`・`calculate.test.ts`・`message-metadata.test.ts`・URL 取得の要約）・IT（`chat-agent.test.ts`）・E2E（`tool-result-summary.spec.ts`）
- [x] 保存済みの metadata から、見出しの 5 種（件数・0 件・失敗の理由・省略した文字数・計算結果）を実際の画面で確認
- [x] `CLAUDE.md`・`docs/02`・`docs/04`・`docs/06`・`docs/09` を同期

## フェーズ31: 生成中の会話の切り替え

応答の生成中に別の会話へ切り替えると、元の会話の応答の表示が止まった。`useChat` はメッセージ一覧・生成中の状態・停止用の `AbortController` を画面に 1 組だけ持ち、切り替えで一覧を差し替えるため、生成中の応答の更新が行き場を失っていた。元の会話に戻っても DB の内容しか読まないため途中の応答は出ず、生成中の状態も別の会話の入力・停止ボタンに引きずられた。 — #147

- [x] 再現手順を E2E で確定する（修正前に 6 件中 5 件が落ちることを確認。新規会話の最初の送信のケースは修正前も通るが、状態の引き継ぎを守るために残す）
- [x] メッセージ一覧・生成中の状態・停止・実行中のツール・エラーを会話ごとに持つ（`useChat`。更新は `lib/chat-state.ts` の純関数）
- [x] 生成中・未保存のメッセージがある会話は、開き直しても DB から読み直さず手元の一覧を出す
- [x] 停止ボタンは表示中の会話の生成だけを止める。会話の削除でその会話の生成を止め、保存しない（削除に成功してから止める）
- [x] サイドバーに生成中の印を出す
- [x] UT（`chat-state.test.ts`）・E2E（`conversation-switch.spec.ts`）。E2E は 4 周連続（24 件）で安定することを確認。サーバー側は変えないため IT は追加しない
- [x] `docs/01`・`docs/02`・`docs/04`・`docs/06`・`CLAUDE.md` を同期

## フェーズ32: Web 検索の失敗の繰り返し

エージェントモードで「java の最新バージョンを教えて」と聞くと、`web_search` が 1 回の応答の中で 7 回以上続けて失敗した。SearXNG が既定で使う Web 検索エンジン（Brave・DuckDuckGo の html 版・Google CSE）がすべて止められていたうえ、失敗の文章が「しばらく時間をおいてから検索し直してください」だったため、モデルが待たずに言い換えて検索し続け、止められる時間を延ばしていた。 — #157

- [x] `searxng/settings.yml` で、日本語・英語のクエリで結果を返す Yahoo・`duckduckgo web`・Bing を有効にし、毎回 CAPTCHA の `duckduckgo`（html 版）を無効にする。止められたエンジンが残っていても、3 種のクエリで 11〜22 件が返ることを確認
- [x] すべての検索エンジンが応答しないときは、この応答の中で検索し直さず、検索できなかったことを伝えたうえで回答するようモデルに伝える
- [x] 接続先ごと使えない失敗（`ToolExecution.unavailable`・`toolUnavailable`）を返したツールは、同じ応答の中では再び実行しない（`agent.ts`）。印は画面・DB へ送らない
- [x] UT（`web-search.test.ts`）・IT（`chat-agent.test.ts`。修正前の `agent.ts` で呼び直しの 3 件が落ちることを確認）。画面は変えないため E2E は追加しない
- [x] `docs/02`・`docs/06`・`docs/09`・`manuals/setup-guide-macos.md`・`CLAUDE.md` を同期

## フェーズ33: front/src の機能ごとの整理

`front/src/` 直下の `components/`・`hooks/`・`lib/`・`types/` に機能ごとのディレクトリを切って配置し直す。`lib/` に関心の違うファイルが平らに並び、`types/index.ts` に全ドメインの型が集まっているため。移動だけの変更にする。 — #160（2026-10-24 着手）

- [x] 配置の設計とレビュー（`lib/` は `agent/`・`llm/`・`chat/`・`conversation/`・`server/`（サーバー専用）・`shared/`（両方で使う）。`types/index.ts` は `types/agent/tool-call.ts`・`types/chat/message.ts`・`types/conversation/conversation.ts` に分ける。ファイル名は変えない。`tests/unit/` は平らなまま）
- [x] ファイルの移動と import の書き換え（`git mv`。動作は変えない。`@/types` の import は型ごとに実ファイルへ分けた）
- [x] lint / typecheck / build / UT（305 件）/ IT（178 件）/ E2E 全件（146 件通過・5 件は軽量モデルでスキップ）。件数は移動前と同じ
- [x] `CLAUDE.md`・`docs/02`・`docs/03`・`docs/06`・`docs/09`・`docs/11`・`docs/models/README.md`・`.claude/rules/`（`frontend.md`・`typescript.md`・`documentation.md`・`api.md`・`error-handling.md`・`testing.md`・`database.md`）を同期。配置の規則（`src/<層>/<機能>/`）を `frontend.md`・`typescript.md` に書いた。`docs/07`・`docs/08` の過去の記述は履歴なので書き換えない

## フェーズ34: Atomic Design の導入

UI コンポーネントに Atomic Design（atoms / molecules / organisms / templates / pages）を導入する。素の `<button>` などに同じクラスが繰り返され、モーダルの作りが 3 通りあるため。見た目・挙動を変えない整理を基本とし、段階ごとに PR を分ける。 — #163（2026-10-24 着手）

- [x] 1. 設計・規則（`docs/12-ui-components.md` を新設。`frontend.md`・`typescript.md`・`docs/02`・`CLAUDE.md`・`docs/README.md`）のレビュー。共通の部品は `components/common/{atoms,molecules,templates}/`、機能の部品は `components/features/<機能>/{atoms,molecules,organisms}/`。依存の向きは lint で強制、モーダルはネイティブの `<dialog>` に揃える
- [x] 2. 共通の atoms（`components/common/atoms/` の 10 個）の追加と、素の `<button>`・入力欄・小さな丸・強調の置き換え。クラス名の連結（`lib/shared/class-names.ts`）と UT。依存の向きの ESLint（`atomicDesignRules`。違反の import を検出できることを確認）。共通の部品の置き場所を `components/common/` に変更
- [x] 3. 共通の molecules（`components/common/molecules/` の `Modal`・`SearchBox`・`CopyButton`）の追加と、設定モーダル・役割ダイアログ・会話検索の置き換え。`useCopyFeedback` を `hooks/clipboard/`、`clipboard.ts` を `lib/shared/` へ移動。モーダルの開閉の E2E（`settings-modal.spec.ts`、役割ダイアログの背景のクリック）。段階 2 の `Switch` のつまみのはみ出しを修正
- [x] 4. `src/features/` をなくした（部品は `components/features/<機能>/<階層>/`、フックは `hooks/<機能>/`、定数は `constants/<機能>/`。`SettingsModal` は `components/features/settings/organisms/`）。機能専用の molecules（`ToolCallIndicator`・`WebSearchResult`・`ConversationListItem`・`SearchResultItem`）の切り出し。`ChatLayout`（`components/common/templates/`）の作成。`page.tsx` のモデル一覧の取得を `hooks/chat/useModels.ts`、エージェントの設定の保存を `hooks/settings/useAgentSettings.ts` へ移し、組み立てだけにした。移行中の ESLint の設定を外した
- [x] 各段階で、スクリーンショットの E2E と既存の E2E が通ること（段階 4: E2E 154 件通過・5 件は軽量モデルでスキップ、UT 310 件）

## フェーズ35: ロードマップの優先順位の見直し

Tier 0〜3（2026-04-04 の計画）がほぼ完了し、ロードマップに載っていない issue（#148・#149・#23・#24・#26〜#36）が増えたため、残りの実装順を決め直す。 — #174（2026-10-25 着手）

- [x] 残りの優先順位を決める（Step 1: #173 → 20-4 → #23 → #24、Step 2: #6 → #148 → #149、Step 3: #31 → #28 → #30 → #29 → #33、後回し: #5・#17・#26・#32・#34・#35・#36）。画像添付（#6）は既定モデルが vision に対応したため Tier 4 から前に出した
- [x] `docs/10-roadmap.md` を新しい順番に書き直す（完了した Tier 0〜3 は「完了した計画」にまとめた）
- [x] RAG の重複（#17・#27）を #17 にまとめる（#27 の本文を #17 のコメントに転記し、#27 をクローズ）

## フェーズ36: ローディング表示の改善の確認

#23（2026-04-02 起票）の要件を、着手時に現在の実装と突き合わせた。4 つとも既に満たされていたため、コードは変えずにクローズする。 — #23（2026-10-26 完了）

- [x] 応答待ち中に Bot アイコンの横で 3 点のアニメーション（`ChatWindow` の `LoadingDots`。`aria-label="応答を生成中"`）
- [x] Bot アイコンのパルス（待つ間の `animate-pulse`）
- [x] ストリーミング開始後はアニメーションを消す（最初のチャンクで待つ状態が外れる）
- [x] 入力欄の待機中の表示（生成中は送信ボタンが「生成を停止」に替わる。Phase 15。issue の例のスピナーではなく、止める操作もできる停止ボタンで満たす）
- [x] 参考の `feature/loading-animation` ブランチが main に取り込み済みであることを確認（main に無いコミットは 0 件）。E2E は `chat-loading.spec.ts`

## フェーズ37: チャットのみモード（サイドバーの非表示）

デスクトップ幅でサイドバーを隠し、チャットを横幅いっぱいに使えるようにする。設計は #24 のコメント。 — #24（2026-10-26 着手）

- [x] 設計（#24 のコメント）のレビュー
- [x] ヘッダーの切り替えボタン（`aria-expanded`）と、非表示の間の「新しい会話」「設定を開く」
- [x] サイドバーを幅 0・`inert` にして本文を広げる（幅のアニメーション。`prefers-reduced-motion` では付けない）
- [x] 状態を localStorage に保存する（`useSidebarVisibility`。不正な値・例外では表示）。モバイルは今のまま
- [x] UT（`sidebar-visibility.test.ts`。10 件）・E2E（`sidebar.spec.ts` に 6 件）・スクリーンショットの基準画像の撮り直し（デスクトップ 4 枚と、#176 の `IconButton` の押せないときの見た目で変わったモバイル 1 枚）
- [x] `docs/01`・`docs/02`・`docs/04`・`docs/06`・`docs/12`・`CLAUDE.md`・`.claude/rules/frontend.md` を同期（`docs/06` の `diagram.test.ts` の説明に、#176 で書き漏らした分も足した）

## フェーズ38: ローカルファイルの検索・読み取りツール（#148 Phase A）

エージェントに、許可したフォルダの中のファイルを一覧・検索・読み取りするツールを足す。設計は [14-local-file-tools.md](./14-local-file-tools.md)。 — #148・サブ issue #184（2026-10-26 着手）

- [x] 前提の調査（コンテキストの長さ・入力を読む速さ・履歴への残り方）と設計（`docs/14-local-file-tools.md`）
- [x] 設計のレビュー（推奨どおり: 既定は使わない・3 つのツール・持ち出しの抑止・サブ issue は Phase A だけ）
- [x] `LOCAL_FILE_ROOTS` の解釈とパスの判定（実体のパスでの包含・秘匿ファイル・たどらないフォルダ）
- [x] `list_directory`・`search_files`・`read_file`（上限・バイナリの判定・行の範囲）
- [x] ローカルのファイルを読んだ応答の中では `web_search`・`url_fetch` を止める（ツールの `access` の印と `shouldBlockTool`）
- [x] UT（`local-files.test.ts`。31 件）・IT（`local-files.test.ts`・`chat-agent-local-files.test.ts`・`tools.test.ts`。22 件）・E2E（`local-files.spec.ts`。5 件。実際に読ませる 1 件は大モデルのみ）
- [x] ドキュメント（`docs/02`・`docs/03`・`docs/04`・`docs/05`・`docs/06`・`docs/09`・環境変数の一覧（`CLAUDE.md`・README・`.env.example`・マニュアル）・`.claude/rules/{security,testing,documentation}.md`）

## フェーズ39: エージェントの応答を時系列で並べる

ツールを何度も呼んだ応答で、回答がツールの結果の一覧より上に出て画面の外へ押し出される問題を直す。本文とツールの結果をラウンドの順に並べ、回答を一番下に出す。設計は #186 のコメント。 — #186（2026-10-26 着手）

- [x] 設計（#186 のコメント。`contentOffset` はサーバーが付ける・ラウンドの区切りの空行・古いデータは今の表示）
- [x] 設計のレビュー
- [x] `agent.ts`: 送った本文の文字数を数え、`tool_call_start`・`ToolCallInfo` に `contentOffset` を付ける。ラウンドの区切りに空行を送る
- [x] `useChat`・`message-metadata.ts`: `contentOffset` を受け取り・保存・検証する
- [x] `buildAgentTimeline`（`lib/chat/agent-timeline.ts`）と `ChatWindow` の時系列の表示（`AgentSteps`。説明は `MarkdownContent` の `size="compact"` で小さく薄く）
- [x] UT（`agent-timeline.test.ts` 10 件・`message-metadata.test.ts` に 2 件）・IT（`chat-agent.test.ts` に 2 件）・E2E（`agent-timeline.spec.ts` 3 件。`agent.spec.ts` の「結果」のラベルの探し方を完全一致に直した。思考過程の本文の「結果」に当たっていたため）
- [x] ドキュメント（`docs/09`・`docs/02`・`docs/04`・`docs/06`・`docs/12`・`CLAUDE.md`）

## フェーズ40: ツールの承認とファイルの書き込み（#148 Phase A2）

エージェントがファイルを作成・編集する前に、差分を見せて利用者の承認を挟む。承認の仕組みはコマンドの実行（Phase B）・ブラウザの操作（#149）でも使い回す。設計は [15-tool-approval.md](./15-tool-approval.md)。 — #148・サブ issue #188（2026-10-26 着手）

- [x] 設計（`docs/15-tool-approval.md`。ストリームを開いたまま承認を待つ・書き込みの場所は別の環境変数・差分は jsdiff）
- [x] 設計のレビュー（推奨どおり: 書き込みは別の環境変数・jsdiff・毎回の承認・ストリームを開いたまま待つ）
- [x] 承認待ち（`lib/agent/approvals.ts`）と承認の API（`POST /api/agent/approvals/[id]`）
- [x] エージェントループの prepare → 承認 → run・`tool_approval_request` のイベント
- [x] `write_file`・`edit_file`（書き込み先の判定・差分・上限・CRLF・承認の間の変更の検出）
- [x] 承認カード（`ApprovalCard`）と `useChat`・会話ごとの承認待ち
- [x] UT（`tool-approval.test.ts` 18 件）・IT（`local-file-write.test.ts` 12 件・`chat-agent-approval.test.ts` 7 件・`tools.test.ts`）・E2E（`file-write-approval.spec.ts` 4 件。承認カードの操作の 2 件は大モデルのみ）
- [x] ドキュメント（`docs/01`・`02`・`03`・`04`・`05`・`06`・`09`・`12`・`15`、`CLAUDE.md`、README（日本語・英語）、`.env.example`、マニュアル、`.claude/rules/{api,security,testing}.md`）

## フェーズ41: コマンドの実行（#148 Phase B）

エージェントが、許可したコマンド（テストを回す・`git status` を見る等）を実行する。実行の前に、Phase A2 の承認の仕組みで利用者の許可を挟む。設計は [16-command-execution.md](./16-command-execution.md)。 — #148・サブ issue #190（2026-10-27 着手）

- [x] 設計（`docs/16-command-execution.md`。1 つの文字列を引数の配列に分ける・`LOCAL_COMMANDS` の許可リスト・作業フォルダは書き込みのフォルダの中・毎回の承認・プロセスグループごと止める）
- [x] 設計のレビュー（推奨どおり: 1 つの文字列・`LOCAL_COMMANDS`・作業フォルダは書き込みのフォルダの中・毎回の承認・読んだ後も止めない・`LOCAL_COMMAND_TIMEOUT_MS`）
- [x] コマンドの解釈・許可リスト・実行ファイルと作業フォルダの判定
- [x] プロセスの実行（環境変数の絞り込み・タイムアウト・停止・出力の先頭と末尾）
- [x] `run_command`（prepare → 承認 → run）と、ツールごとの実行時間の上限（`runTimeoutMs`）
- [x] 承認の見せる内容の union 化（`ApprovalPreview`）と承認カードの出し分け
- [x] UT（`local-commands.test.ts` 37 件）・IT（`local-command.test.ts` 19 件・`chat-agent-command.test.ts` 5 件・`tools.test.ts`・`chat-agent-approval.test.ts`）・E2E（`command-approval.spec.ts` 4 件。承認カードの操作の 3 件は大モデルのみ）
- [x] ドキュメント（`docs/01`・`02`・`03`・`04`・`05`・`06`・`09`・`10`・`12`・`15`・`16`、`CLAUDE.md`、README（日本語・英語）、`.env.example`、マニュアル、`.claude/rules/{security,testing}.md`）

## フェーズ42: 結果が届く前のツールの表示

ツールの結果が届く前（実行中・承認待ち）の記録に ✅ が出ていたのを直す。承認が要るツールでは、承認カードを出している間も ✅ に見えていた。 — #192（2026-10-28 着手）

- [x] 設計とレビュー（推奨どおり: 画面だけの `status`・一番下の「実行中...」の表示は残す）
- [x] 結果が届く前の記録の状態（実行中・承認待ち）と表示（`lib/chat/tool-call-progress.ts`・`ToolCallResult`）
- [x] UT（`tool-call-progress.test.ts` 12 件）・E2E（`command-approval.spec.ts`・`file-write-approval.spec.ts` に承認待ちの確認を追加。大モデルのみ）
- [x] ドキュメント（`docs/02`・`06`・`09`・`15`、`CLAUDE.md`）

## フェーズ43: GitHub のツール（#148 Phase C）

エージェントが、許可したリポジトリの PR・issue を読み、コメントと PR の作成をする。`run_command` に `gh` を許可する使い方を試し、読むだけでも毎回の承認が要ること・`gh api` 等まで通ることから、専用のツールにした。設計は [17-github-tools.md](./17-github-tools.md)。 — #148・サブ issue #194（2026-10-30 着手）

- [x] `run_command` + `gh` での試用（PR の一覧・要約・CI・コメントの 4 件）
- [x] 設計（`docs/17-github-tools.md`。`GITHUB_REPOS` の許可リスト・読む 3 つは承認なし・書く 2 つは毎回の承認・`gh` の引数はアプリが組み立てる）
- [x] 設計のレビュー（推奨どおり: 5 つのツール・`GITHUB_REPOS` 1 つ・読むときは承認なし・読んだ後は Web のツールを止める・本文はそのままの文字で見せる・マージは作らない）
- [x] `GITHUB_REPOS` の解釈・引数の検証・`gh` の実行（`runProcess` に標準出力を別に受ける `stdout` を足す）
- [x] 読むツール（`github_list`・`github_view`・`github_pr_diff`）
- [x] 書くツール（`github_comment`・`github_create_pr`）と承認カードの出し分け
- [x] UT（`github-tools.test.ts` 57 件）・IT（`chat-agent-github.test.ts` 14 件。偽の `gh`・`tools.test.ts`）・E2E（`github-tools.spec.ts` 4 件。モデルにツールを呼ばせる 3 件は大モデルのみ）
- [x] ドキュメント（`docs/01`・`02`・`03`・`04`・`05`・`06`・`09`・`10`・`12`・`14`・`15`・`16`・`17`、`CLAUDE.md`、README（日本語・英語）、`.env.example`、マニュアル、`.claude/rules/{security,testing}.md`）

## フェーズ44: ブラウザでページを開いて読むツール（#149 Phase A・B）

エージェントが、ブラウザでページを開き、アクセシビリティツリーとスクリーンショットで読む。JavaScript で描くページ・手元の開発サーバーの画面を読めるようにする。クリック・入力などの操作（#149 Phase C）は含めない。設計は [18-browser-tools.md](./18-browser-tools.md)。 — #149・サブ issue #196（2026-10-30 着手）

- [x] 前提の調査（スナップショットの大きさ・ツールの結果の画像をモデルが読めるか・リダイレクトの先の判定のしかた）
- [x] 設計（`docs/18-browser-tools.md`。`BROWSER_ENABLED`・`BROWSER_LOCAL_ORIGINS`・アプリの中のプロキシで接続ごとに判定・応答ごとのセッション・3 つのツール・画像を読めないモデルにはスクリーンショットを渡さない）
- [x] 設計のレビュー（推奨どおり: 読み取りだけ・`BROWSER_ENABLED` と `BROWSER_LOCAL_ORIGINS`・応答ごとのセッション・3 つのツール・手元の開発サーバーのページは `local`・スクリーンショットはモデルに渡すだけ）
- [x] 宛先の判定（`url-fetch.ts` からプライベートのアドレスの判定を `network-guard.ts` に切り出す）とプロキシ（http・CONNECT。判定したアドレスへ接続。手元を読んだ後は公開の Web へ接続しない）
- [x] ブラウザとセッション（起動・使い回し・同時の上限・応答ごとのプロキシとコンテキスト・後始末）とツールへ渡す応答ごとの文脈（`ToolContext`）
- [x] `browser_navigate`・`browser_snapshot`・`browser_screenshot`（呼び出しごとの `access` と実行の後の `readLocal`・ツールの結果の画像・画像を読めないモデルからの除外）
- [x] UT（`browser-tools.test.ts` 50 件）・IT（`chat-agent-browser.test.ts` 16 件。実際の Chromium と手元の HTTP サーバー・`tools.test.ts`。CI の IT に Chromium を入れる）・E2E（`browser-tools.spec.ts` 4 件。モデルにツールを呼ばせる 3 件は大モデルのみ。`file:` はモデルが呼ぶのを断るため IT に任せた）
- [x] 自動のセキュリティレビューの指摘: アドレスの判定が `[::ffff:7f00:1]`（URL が書き換える IPv4-mapped の形）・`::` ですり抜け、`url_fetch` もループバックに届いた。`network-guard.ts` を `net.BlockList` にし、NAT64・IPv4-compatible の埋め込みも判定する（UT `network-guard.test.ts` 31 件）
- [x] PR #197 の自動のセキュリティレビューの指摘: 公開のページの中のスクリプトが、許可した手元の開発サーバーを `fetch` で読めた（手元を読んだ印が付かず、外へ送れた）。最上位のページが手元のときだけ手元への接続を通す（`gateByTopPage`。UT 4 件）。続く指摘で、公開のページから手元へ移るときに古いページのスクリプトが残る隙も、先に `about:blank` へ移ってから切り替えて塞いだ
- [x] ドキュメント（`docs/01`・`02`・`03`・`04`・`05`・`06`・`09`・`18`・`models/qwen3.8-27b.md`、`CLAUDE.md`、README（日本語・英語）、`.env.example`、マニュアル、`.claude/rules/{security,testing}.md`）

## フェーズ45: ブラウザでクリック・入力するツール（#149 Phase C）

エージェントが、開いたページの要素をクリックする・文字を入れる・選択欄で選ぶ。操作の前には毎回、利用者の承認を挟む。設計は [18-browser-tools.md](./18-browser-tools.md)「Phase C: 操作のツール」。 — #149・サブ issue #198（2026-10-30 着手）

- [x] 前提の調査（要素の参照 `mode: 'ai'` は要素に結び付き、DOM が変わってもずれない。消えた要素の参照は待ち時間の上限で失敗する。`qwen3.8:27b` は参照を正しく選び、1 回の応答で複数の操作を並べて呼ぶ）
- [x] 設計（`docs/18-browser-tools.md`。3 つのツール・参照で指定・スナップショットを参照付きに・毎回の承認・実際の要素をカードに出す・実行の直前の照合・ブラウザのツールを順に実行・パスワード欄は断る）
- [x] 設計のレビュー（推奨どおり）
- [x] 順に実行する組（`exclusive`。`createInOrderQueue`）と `prepare` への文脈の受け渡し（ループ）
- [x] 参照で要素を探す・照合する（`element.ts`）と操作の共通の準備と実行（`action.ts`）。実装の IT で、要素だけのスナップショットを取ると Playwright の参照の表が置き換わり、承認の後に参照が引けなくなると分かった。ページ全体のスナップショットを取り直して参照の行を探す形にした
- [x] `browser_click`・`browser_type`・`browser_select` と承認カード（`browser-action`）。新しいウィンドウは `popup` のイベントが遅いため最初の読み込みのリクエストで記録し、操作の後は `networkidle` ではなくリクエストを数えて落ち着くのを待つ（`waitForQuiet`）
- [x] UT（`browser-actions.test.ts` 22 件）・IT（`chat-agent-browser-actions.test.ts` 16 件。実際の Chromium と承認の API）・E2E（`browser-tools.spec.ts` に 2 件。承認カードの許可と拒否は大モデルのみ。確認用のページに「数える」ボタンを足した）
- [x] ドキュメント（`docs/01`・`02`・`03`・`04`・`05`・`06`・`09`・`10`・`12`・`15`・`18`・`models/qwen3.8-27b.md`、`CLAUDE.md`、README（日本語・英語）、`.claude/rules/security.md`）

## フェーズ46: ブラウザの操作の画面をチャットに出す（#149）

ブラウザのツールが開いた・操作した画面のスクリーンショットを、承認カードとツールの結果に出し、会話に保存する。設計は [18-browser-tools.md](./18-browser-tools.md)「画面をチャットに出す」。 — #149・サブ issue #200（2026-10-30 着手）

- [x] 前提の調査（JPEG は PNG の 6 割程度。要素の位置は見えている範囲の px で、画面の外の要素はスクロールの後に範囲に入る）
- [x] 設計（`docs/18-browser-tools.md`。操作の前・後と開いた後を撮る・枠は位置を別に持って画面で描く・モデルへは渡さない・JPEG・今の添付画像に assistant の画像として保存・1 回の応答で 20 枚まで）
- [x] 設計のレビュー（推奨どおり）
- [x] 撮る（`capture.ts`）・操作・開く・スクリーンショットのツールの結果と承認カードに入れる・ループがイベントへ載せ、記録からは中身を外す
- [x] 保存（メッセージの保存・置き換えの API で assistant の画像。置き換えでは旧応答の画像を消す）・`metadata` の検証・画面で持って保存する（`done` の記録に中身を戻す）
- [x] 表示（`ToolScreenshots`・`ElementBoxOverlay`・承認カード・ツールの結果・拡大）。枠は SVG を画像と同じ収め方で重ね、位置を割合に直さずに済ませた
- [x] UT（`browser-screenshots.test.ts` 16 件・`request-body.test.ts` に 3 件）・IT（`chat-agent-browser-screenshots.test.ts` 7 件・`attachments.test.ts`・`message-replace.test.ts` に 4 件）・E2E（`browser-tools.spec.ts` に 3 件。API で保存した会話を開く形で CI でも動く。大モデルの承認のテストに承認カードと結果の画面を足した）
- [x] ドキュメント（`docs/01`・`02`・`03`・`05`・`06`・`09`・`10`・`12`・`13`・`18`、`CLAUDE.md`、README（日本語・英語）、`.claude/rules/{api,database,security}.md`）
- [x] 動作確認の指摘で直した: 画面が小さく読めない（高さ 120px のサムネイル → 欄の幅いっぱいに縦に並べる）。新しいウィンドウを開かずに閉じるのは分かりにくい（開いたまま操作の対象に切り替え、元のページは閉じる。`session.ts` の `watchPage`）

## フェーズ47: 承認カードに承認の待ち時間の残りを出す

承認の待ち時間（5 分）の残りを承認カードに出し、時間切れが近いことに気づけるようにする。設計は [15-tool-approval.md](./15-tool-approval.md)「承認の待ち時間の表示」。 — #202（2026-10-31 着手）

- [x] 設計（`tool_approval_request` に待ち時間の上限を載せ、画面は受け取った時刻から数える・残り 1 分で警告・時間切れでボタンを押せなくする・決着はサーバーのまま・すべての承認カード）
- [x] 設計のレビュー（推奨どおり）
- [x] サーバー（待ち時間の上限を `constants/agent/approval.ts` へ移し、イベントに載せる）
- [x] 画面（`approval-countdown.ts`・`useApprovalCountdown`・`ApprovalCard` の残り時間と時間切れ）
- [x] UT（`approval-countdown.test.ts` 13 件）・IT（`chat-agent-approval.test.ts` に待ち時間の上限）・E2E（`command-approval.spec.ts` に 1 件と、許可のテストに残り時間。大モデルのみ）
- [x] ドキュメント（`docs/02`・`03`・`06`・`09`・`12`・`15`、`CLAUDE.md`）

## フェーズ48: 応答のトークン数・生成速度の表示（#31 Phase A・B）

Ollama の応答の終わりのチャンクのメトリクスを集め、応答ごとにトークン数・生成速度を表示する。設計は [19-token-metrics.md](./19-token-metrics.md)。 — #31・サブ issue #204（2026-10-31 着手）

- [x] 前提の調査（終わりのチャンクの値・キャッシュの分は `prompt_eval_cached_count`・思考は `eval_count` に入る・停止した応答には値が無い）
- [x] 設計（`docs/19-token-metrics.md`。通常のチャットも NDJSON に・`metadata.metrics` に保存・エージェントはラウンドの合計と最大の文脈・停止した応答には出さない・要約を押すと内訳）
- [x] 設計のレビュー（推奨どおり）
- [x] 収集（`lib/llm/metrics.ts`）・通常のチャットの NDJSON・エージェントの `done`（ラウンドの合計）
- [x] 保存・読み込みの検証（`metadata.metrics`。`parseMessageMetadata`）
- [x] 表示（`ResponseMetrics`。エージェントのラウンド数の行に並べる）
- [x] UT（`token-metrics.test.ts` 23 件）・IT（`chat.test.ts` に 2 件・`chat-agent.test.ts` に 3 件・`messages.test.ts` に 1 件。通常チャットの NDJSON に合わせて `chat.test.ts`・`chat-stop.test.ts` を直した）・E2E（`token-metrics.spec.ts` 6 件。実際の生成の 1 件は CI でスキップ）
- [x] ドキュメント（`docs/01`・`02`・`03`・`04`・`06`・`07`・`09`・`10`・`12`・`19`、`CLAUDE.md`、README（日本語・英語）、`.claude/rules/{api,documentation}.md`）

## フェーズ49: プロンプトテンプレート（#28 Phase A・B）

よく使うプロンプトをテンプレートとして保存し、入力欄の先頭で `/` を打つと候補を出して、選んだテンプレートの本文を入力欄に入れる。設計は [20-prompt-templates.md](./20-prompt-templates.md)。 — #28・サブ issue #206（2026-10-31 着手）

- [x] 設計（`docs/20-prompt-templates.md`。DB の `PromptTemplate`・既定のテンプレートは持たず「例を追加」・カテゴリは持たない・入力欄の先頭の `/` だけ・ショートカットの前方一致と名前の部分一致・重複は 409・削除は行の中で 2 段階・100 件まで）
- [x] 設計のレビュー（推奨どおり）
- [x] DB（`PromptTemplate`）・マイグレーション（`20261031005024_add_prompt_template`）
- [x] CRUD の API（`/api/prompt-templates`・`[id]`・`examples`。一意制約の違反の判定は `lib/server/prisma-error.ts` にまとめ、メッセージの保存の 409 でも使う）
- [x] 入力欄の `/` の候補（`PromptTemplateSuggestions`・`ChatBar` のキー操作）
- [x] 管理画面（`PromptTemplateDialog`。設定モーダルと候補から開く）
- [x] UT（`prompt-template.test.ts` 29 件）・IT（`prompt-templates.test.ts` 22 件。`helpers/db.ts` の `resetDb` でテンプレートも消す）・E2E（`prompt-templates.spec.ts` 12 件。開始時のテンプレートを控えて最後に作り直す）
- [x] ドキュメント（`docs/01`・`02`・`03`・`04`・`06`・`07`・`10`・`12`・`20`、`CLAUDE.md`、README（日本語・英語）、`.claude/rules/{api,database,error-handling,documentation}.md`）

## フェーズ50: ロードマップへの Step 4 の追加

後回しの欄（大型・調査が必要なもの）から優先度の高い 3 件を上げ、Step 3 の後の Step 4 として並べる。 — #209（2026-10-31 着手）

- [x] 順番を決める（Step 3 の残り #30 → #29 → #33 の後に、Step 4: #36 → #17 → #26）
- [x] `docs/10-roadmap.md` に Step 4 を足し、後回しの表から 3 件を外す
- [x] 新しく起票した #208（MCP サーバーへの接続）を後回しの表に載せる（順番は未定。#34 との関係は #208 の設計で決める）

## フェーズ51: 応答のブックマーク（#30 Phase A・B）

役に立った応答にブックマークを付け、会話をまたいだ一覧から探して、元の会話のその応答へ戻れるようにする。設計は [21-bookmarks.md](./21-bookmarks.md)。 — #30・サブ issue #211（2026-10-31 着手）

- [x] 設計（`docs/21-bookmarks.md`。DB の `Bookmark`（`messageId` を一意・カスケード削除）・保存済みの応答だけ・押すだけで付く・一覧はダイアログ（メモ・応答の本文・会話のタイトルのキーワード検索、新しい順に 20 件ずつ）・再生成の置き換えで外す・タグは入れない）
- [x] 設計のレビュー（推奨どおり）
- [x] DB（`Bookmark`）・マイグレーション（`20261031044103_add_bookmark`）
- [x] API（`/api/bookmarks`・`[id]`）・メッセージ一覧の `bookmark`・再生成の置き換えでの削除（外部キーの違反の判定を `lib/server/prisma-error.ts` に足し、一覧のクエリは `parseSearchQuery` の `allowEmpty` で会話の検索と共有）
- [x] 応答の下のブックマークのボタン（`useMessageBookmark`・`useChat` の `setMessageBookmark`）
- [x] 一覧のダイアログ（`BookmarkDialog`・`BookmarkListItem`・`useBookmarks`。検索・さらに表示・メモ・2 段階の外す）と、元の応答へ移る（`ChatWindow` の `focusMessageId`）。キーワードの強調は共通の `HighlightedText` に切り出した
- [x] UT（`bookmark.test.ts` 33 件）・IT（`bookmarks.test.ts` 38 件）・E2E（`bookmarks.spec.ts` 9 件。保存に失敗した応答の 1 件は CI でスキップ）
- [x] ドキュメント（`docs/01`・`02`・`03`・`04`・`06`・`07`・`10`・`12`・`21`、`CLAUDE.md`、README（日本語・英語）、`.claude/rules/{api,database,error-handling,documentation}.md`）

## フェーズ52: 構成図（draw.io）の追加

全体アーキテクチャと、Ollama とアプリの責務の分担を draw.io の図にする。置き場所は [diagrams/](./diagrams/README.md)。 — #213（2026-10-31 着手）

- [x] 全体アーキテクチャ（ブラウザ・Next.js サーバー・ホストのプロセス・Docker Compose・インターネット。承認が要るツールは橙）
- [x] Ollama とアプリの責務のパターン表（10 パターン。承認・その後の応答への制約・対応するシーケンス）
- [x] シーケンス A（基本の往復）・B（ツールの往復）・C（承認を挟む往復）。ブラウザとサーバーは色を分ける
- [x] ページごとの PNG と更新の手順（`docs/diagrams/README.md`）
- [x] ドキュメント（`docs/02`・`07`・`09`・`README.md`、`CLAUDE.md`）

## フェーズ53: 会話の分岐（#29）

会話の途中の応答から、そこまでのやり取りを新しい会話にコピーし、別の方向で続けられるようにする（会話の中のツリーにはしない）。設計は [22-conversation-fork.md](./22-conversation-fork.md)。 — #29・サブ issue #215（2026-10-31 着手）

- [x] 設計（`docs/22-conversation-fork.md`。新しい会話にコピー・保存済みの応答から分岐・`Conversation.forkedFromMessageId`（消えたら `null`）・添付画像は中身ごとコピーしてツールの画面の ID を書き換える・ブックマークはコピーしない・タイトルは `（分岐）` を足す・ヘッダーの分岐元のリンクで元の応答へ移る）
- [x] 設計のレビュー（推奨どおり）
- [x] DB（`Conversation.forkedFromMessageId`）・マイグレーション（`20261031124104_add_conversation_fork`）
- [x] API（`POST /api/conversations/[id]/fork`）・会話一覧 / 作成 / 役割の変更の `forkedFrom`（会話を返す route の形を `lib/server/conversation.ts` にそろえた。タイトル未指定のときの会話タイトルは `constants/conversation/title.ts` へ昇格）
- [x] 応答の下の分岐のボタン（`ChatWindow`）・ヘッダーの分岐元のリンク（`Header`）・サイドバーの印（`ConversationListItem`）・`useConversationFork`
- [x] UT（`conversation-fork.test.ts` 18 件）・IT（`conversation-fork.test.ts` 12 件。思考過程・トークン数を含む metadata のコピーも確かめる。一覧・役割の変更のキーの確認に `forkedFrom` を足した）・E2E（`conversation-fork.spec.ts` 6 件。続けて質問する 1 件は CI でスキップ）。書き出し（JSON）は分岐元を含めないため、`export.test.ts` の期待値を会話の 5 項目にした
- [x] ドキュメント（`docs/01`・`02`・`03`・`04`・`06`・`07`・`10`・`12`・`22`、`CLAUDE.md`、README（日本語・英語）、`.claude/rules/{api,database,documentation}.md`）

## フェーズ54: ショートカットキー（#33 Phase A〜C）

マウスを使わずに主な操作をできるようにし、ショートカットの一覧をヘルプで見られるようにする。設計は [23-keyboard-shortcuts.md](./23-keyboard-shortcuts.md)。 — #33・サブ issue #217（2026-10-31 着手）

- [x] 設計（`docs/23-keyboard-shortcuts.md`。新しい会話は ⌘⇧O（⌘N はブラウザが止めさせない）・検索 ⌘K・サイドバー ⌘B・入力欄 Shift+Esc・前後の会話 Ctrl+Shift+↑↓（端で止まる）・ヘルプ ⌘/ と入力欄の外の `?`・修飾キー付きは入力欄の中でも効く・IME とモーダルの間は効かない・サイドバーの一覧の ↑↓・Home・End・カスタマイズはしない）
- [x] 設計のレビュー（推奨どおり）
- [x] キーの判定（`lib/shortcut/match.ts`）・定義（`constants/shortcut/shortcuts.ts`）・ページ全体のショートカット（`useKeyboardShortcuts`。関数の入れ替えは `useLayoutEffect`）。入力欄・検索欄の Escape は Shift+Escape で動かさない
- [x] サイドバーの会話一覧・検索の結果の ↑↓・Home・End での移動（`useListNavigation`・`lib/sidebar/list-navigation.ts`）。デスクトップの幅のメディアクエリを `constants/sidebar/layout.ts` へ昇格
- [x] ショートカットの一覧のヘルプ（`ShortcutHelpDialog`。設定モーダルの「一覧」からも開く）
- [x] UT（`keyboard-shortcuts.test.ts` 23 件）・E2E（`keyboard-shortcuts.spec.ts` 10 件。⌘ と Ctrl はアプリの判定から選ぶ）。IT は API・DB を変えないため対象なし
- [x] ドキュメント（`docs/01`・`02`・`04`・`06`・`07`・`10`・`12`・`23`、`CLAUDE.md`、README（日本語・英語）、`.claude/rules/{testing,documentation}.md`）

## フェーズ55: HTML レポートと PDF の書き出し（#36 Phase A・E）

応答・会話をスタイル付きの 1 ファイルの HTML で保存し、同じ HTML をブラウザの印刷で PDF にする。設計は [24-html-report-export.md](./24-html-report-export.md)。 — #36・サブ issue #219（2026-10-31 着手）

- [x] 設計（`docs/24-html-report-export.md`。ブラウザの中で作る・unified（remark → rehype）で変換・生の HTML と危ない URL と外部の画像を入れない・図は書き出すときに描いて data: URI の img・添付画像を埋め込む・中身は Markdown の書き出しと同じ・明るい印刷向けのテンプレート 1 つ・PDF は iframe で印刷・入口は応答の「保存」と会話の書き出しのダイアログ）
- [x] 設計のレビュー（推奨どおり）
- [x] Markdown → HTML の変換・レポートのテンプレート（`lib/chat/report-html.ts`・`report-style.ts`。`unified`・`remark-parse`・`remark-rehype`・`hast-util-to-html`（9.0.5。最新の 9.0.6 は公開から 2 日のため避けた）を直接の依存に足した）
- [x] 図・添付画像の埋め込み（`useReportExport`。Mermaid は明るいテーマで描く。図のフォントと PlantUML の API のパスを `constants/chat/diagram.ts` へ昇格）
- [x] 書き出しのダイアログ（応答 1 件・会話）に HTML・PDF（`ExportDialog` の `target`。応答の「Markdown で保存」を「保存」に替えた）・PDF の印刷（`lib/shared/print.ts`。`srcdoc` の iframe が CSP で止められないことを E2E で確かめた）
- [x] UT（`report-html.test.ts` 17 件）・E2E（`report-export.spec.ts` 8 件。`export.spec.ts` の応答の保存を新しいダイアログに合わせた）。IT は API・DB を変えないため対象なし
- [x] ドキュメント（`docs/01`・`02`・`04`・`05`・`06`・`07`・`10`・`12`・`24`、`CLAUDE.md`、README（日本語・英語）、`.claude/rules/{security,documentation}.md`）

## フェーズ56: DOCX の書き出し（#36 Phase C）

応答・会話を Word で開ける DOCX で保存する。設計は [25-docx-export.md](./25-docx-export.md)。 — #36・サブ issue #221（2026-10-31 着手）

- [x] 設計（`docs/25-docx-export.md`。ブラウザの中で作る・npm の docx を DOCX を選んだときだけ読み込む・Markdown → 文書の中間の形 → DOCX の 2 段・HTML レポートと同じ解釈と安全策・コードは色付けしない・図は PNG にして埋め込む・画像は本文の幅に収める・メッセージの見出しは見出し 1、本文の見出しは 2〜4）
- [x] 設計のレビュー（推奨どおり）
- [x] 文書の中間の形（`lib/chat/document-model.ts`。`@types/mdast` を dev に足した）
- [x] 中間の形 → DOCX（`lib/chat/report-docx.ts`。`docx` 9.12.0 を足し、`@types/node` の版の違いで型が衝突しないことを確かめた）・図の PNG・添付画像（`lib/chat/report-assets.ts` に HTML と共通の処理を切り出した）
- [x] 書き出しのダイアログに DOCX（DOCX を選んだときだけ `import('docx')`）
- [x] UT（`document-model.test.ts` 14 件・`report-docx.test.ts` 6 件）・E2E（`report-export.spec.ts` に DOCX の 3 件。`jszip` 3.10.1 を dev に足して中身を読む。zip のフォルダの項目を画像と数えないよう、画像のファイルだけを数える）
- [x] ドキュメント（`docs/01`・`02`・`04`・`05`・`06`・`07`・`10`・`12`・`25`、`CLAUDE.md`、README（日本語・英語）、`.claude/rules/{security,documentation}.md`）

## フェーズ57: HTML スライドの書き出し（#36 Phase B）

応答を、ブラウザで開いてそのまま発表できる 1 ファイルの HTML スライドで保存する。設計は [26-html-slides-export.md](./26-html-slides-export.md)。 — #36・サブ issue #223（2026-11-01 着手）

- [x] 設計（`docs/26-html-slides-export.md`。ブラウザの中で作る・HTML レポートの `renderMarkdown` の要素の並びを分ける（Marp は使わない）・応答 1 件だけ・`---` があればそこで、無ければ `max(最も浅い見出し, 2)` 段までの見出しで分ける・表紙は足さない・スクリプトを入れず scroll-snap でページ送り・収まらないスライドは伸ばす・コメントと front matter を出さない・例のテンプレートに `/slides`）
- [x] 設計のレビュー（推奨どおり）
- [x] スライドの分け方（`lib/chat/slides.ts`。PPTX と共有する総称の純関数）・front matter の除去
- [x] スライドの HTML の組み立て・CSS（`lib/chat/report-slides.ts`・`slides-style.ts`。`renderMarkdown` にコメントだけの生の HTML を出さない指定（`dropHtmlComments`）を足し、hast の部品 `el`・`text` を公開。本文の CSS を `report-style.ts` の `MARKDOWN_STYLE` に切り出してレポートと共有）
- [x] 応答の「保存」のダイアログにスライド（`useReportExport`・`ExportDialog`。ファイル名は `.slides.html`）
- [x] 例のテンプレートに `/slides`（全体をコードブロックで囲まないよう本文で頼む。例は 4 件）
- [x] UT（`slides.test.ts` 19 件・`report-slides.test.ts` 10 件）・IT（`prompt-templates.test.ts` の例の件数を 4 件に）・E2E（`report-export.spec.ts` に HTML スライドの 6 件。保存したファイルを `page.setContent` で開き、スペース・Page Down で次のスライドの上端に止まることを確かめる。`prompt-templates.spec.ts` の例の件数を 4 件に）
- [x] ドキュメント（`docs/01`・`02`・`03`・`04`・`05`・`06`・`07`・`10`・`12`・`20`・`24`・`25`・`26`・`README`、`CLAUDE.md`、README（日本語・英語）、`.claude/rules/{api,security,documentation}.md`）

## フェーズ58: PPTX の書き出し（#36 Phase D）

応答を、PowerPoint で開いて編集・発表できる PPTX で保存する。設計は [27-pptx-export.md](./27-pptx-export.md)。 — #36・サブ issue #225（2026-11-02 着手）

- [x] 設計（`docs/27-pptx-export.md`。ブラウザの中で作る・`pptxgenjs` 4.0.1 を PPTX を選んだときだけ読み込む・応答 1 件だけ・文書の中間の形 → `splitSlides`（HTML スライドと同じ分け方）→ 割り付け（純関数）→ pptxgenjs・先頭の見出しをスライドのタイトルに・収まらない分は続きのスライドへ（リストは項目、表は行、コードは行で分ける）・高さは文字数から見積もる・フッターはスライドマスター（会話のタイトルと PowerPoint のスライド番号）・図は PNG・添付画像とコードの色付けは入れない）
- [x] 設計のレビュー（推奨どおり）
- [x] pptxgenjs の導入（`pptxgenjs` 4.0.1。`pnpm build` でクライアントのバンドルが通り、`turbopack.resolveAlias` は要らなかった。`@types/node` の版の違いで型が衝突しないことを確かめた）・`markdownToBlocks` のコメントの指定（`dropHtmlComments`。判定は `report-html.ts` の `isCommentOnly` を公開して共有）
- [x] スライドの割り付け（`lib/chat/pptx-layout.ts`。寸法・行の間隔・セルの余白は `constants/chat/pptx.ts`。行の間隔を pt で固定して見積もりと実際を揃え、表は見積もった行の高さを `rowH` に指定。番号付きは 1 つのリストに同じ `startAt`）
- [x] 割り付け → PPTX（`lib/chat/report-pptx.ts`。スライドマスター（本文 / 表紙）にタイトルの位置・会話のタイトル・スライド番号）
- [x] 応答の「保存」のダイアログに PPTX（`useReportExport`・`ExportDialog`。PPTX を選んだときだけ `import('pptxgenjs')`）
- [x] UT（`pptx-layout.test.ts` 22 件・`report-pptx.test.ts` 13 件・`document-model.test.ts` に 2 件）・E2E（`report-export.spec.ts` に PPTX の 5 件）。IT は API・DB を変えないため対象なし。スライドを 1 枚ずつ Quick Look で描いて重なり・はみ出しを確かめた（PowerPoint・Keynote での目視はレビューで）
- [x] ドキュメント（`docs/01`・`02`・`04`・`05`・`06`・`07`・`10`・`12`・`24`・`25`・`26`・`27`・`README`、`CLAUDE.md`、README（日本語・英語）、`.claude/rules/{security,documentation}.md`）

## フェーズ59: RAG — ドキュメントの取り込みと管理（#17 Phase A）

手元のテキストのドキュメント（`.md`・`.txt`）を取り込み、チャンクに分けて Ollama で埋め込みを作り、PostgreSQL（pgvector）に保存する。画面で一覧・削除・作り直しができる。会話での参照と出典は Phase B（後のサブ issue）。設計は [28-rag.md](./28-rag.md)。 — #17・サブ issue #227（2026-11-02 着手）

- [x] 設計（`docs/28-rag.md`。埋め込みのモデルを手元で比べて `embeddinggemma:300m` に（docs の 929 チャンク・質問 20 件で MRR 0.975・取り込み 18 秒・答えの無い質問と類似度で分けられる）・pgvector `0.8.6-pg16`・次元を決めない `vector` の列と索引なし（2 万チャンクで 69 ms）・送るたびにアプリが探して渡す（ツールは後）・会話ごとの切り替え・同じ名前は置き換え・類似度 0.40 以上の上位 5 件）
- [x] 設計のレビュー（推奨どおり）
- [x] pgvector の導入（`pgvector/pgvector:0.8.6-pg16-trixie`。無印のタグ（bookworm）は照合順序の版が合わないため trixie。`docker-compose.yml`・CI の E2E の `services:`・IT の Testcontainers）とマイグレーション（`KnowledgeDocument`・`KnowledgeChunk`・`CREATE EXTENSION vector` を `--create-only` に足した）
- [x] Ollama の埋め込み（`lib/llm/ollama.ts` の `embed`・`getEmbeddingModel`・`EmbeddingModelNotFoundError`。`OLLAMA_EMBED_MODEL`。応答の数・次元を確かめる）
- [x] ファイルの検証・チャンクの分け方・モデルごとの前置き（`lib/knowledge/{file,chunk,embedding-text}.ts`。拡張子は `constants/knowledge/file.ts`）
- [x] ドキュメントの API（一覧・取り込み（multipart・413）・削除・作り直し。DB の処理は `lib/server/knowledge.ts`、失敗の応答は `knowledge-response.ts`。置き換えは ID と日時を保つ・並びは符号の順）
- [x] 管理画面（サイドバーの「ドキュメント」・`KnowledgeDialog`・`KnowledgeDocumentItem`・`useKnowledgeDocuments`。設計のヘッダーからサイドバーのブックマークの隣に替えた）
- [x] UT（`knowledge.test.ts` 30 件）・IT（`knowledge-documents.test.ts` 23 件。実 pgvector・`/api/embed` はスタブ）・E2E（`knowledge.spec.ts` 6 件。実際の `embeddinggemma:300m`。名前が `e2e-knowledge-` のドキュメントだけを作って消す）。`global-setup.ts` で埋め込みのモデルとマイグレーションを確かめる。画面は実際に取り込み・作り直しを操作して確かめた
- [x] ドキュメント（`docs/01`・`02`・`03`・`04`・`05`・`06`・`07`・`10`・`12`・`28`・`README`・`diagrams/`（全体の図）、`CLAUDE.md`、README（日本語・英語）、`manuals/setup-guide-macos.md`、`front/.env.example`、`.claude/rules/{api,database,documentation,error-handling,github-actions,security,testing}.md`）

## フェーズ60: Prisma の CLI が `.env.local` を読まない不具合の修正（#229）

Prisma の CLI（`pnpm prisma migrate dev` 等）が `front/.env` だけを読み、セットアップガイドどおりに `front/.env.local` だけを作った環境ではマイグレーションできなかった。 — #229（2026-11-02 着手）

- [x] `front/prisma.config.ts` で `.env.local` を先に、無い値だけを `.env` から読む（Next.js と同じ優先。すでに環境変数にある値は上書きしない。パスは設定のファイルの隣）
- [x] 確認（`.env.local` だけで開発の DB（5499）に繋がる・別のフォルダから実行しても同じ・環境変数の `DATABASE_URL` が優先される・IT（`prisma migrate deploy`）が通る）。設定のファイルのため UT は対象なし
- [x] ドキュメント（`docs/02`・`07`、`CLAUDE.md`、`manuals/setup-guide-macos.md`）

## フェーズ61: `image-size` の脆弱性の警告の解消（#231）

Dependabot の high の警告 2 件（`image-size` の ICNS・JXL・HEIF の解析の無限ループ。GHSA-w3rx-r6r6-pgpr・GHSA-5p2g-fcmc-qvqq）を解消する。`image-size` 1.2.1 は `pptxgenjs` 4.0.1 の依存としてだけ入り、配布のコードからは読み込まれない。 — #231（2026-11-03 着手）

- [x] `front/package.json` の `pnpm.overrides` で 2.0.3 より古い `image-size` を `^2.0.4` に（`pnpm why image-size` が 2.0.4 だけ。1.x の依存の `queue` も消えた）
- [x] 確認（UT の `report-pptx`・`pptx-layout`・E2E の `report-export.spec.ts`・`pnpm build`）
- [x] ドキュメント（`docs/04`・`07`・`27`、`CLAUDE.md`、`.claude/rules/coding-standards.md`）

## フェーズ62: RAG — 会話でのドキュメントの参照と出典（#17 Phase B）

会話ごとに「ドキュメントを参照」を切り替え、送るたびに今回の質問に近い部分を探してモデルへ渡し、応答に出典を出して保存する。設計は [28-rag.md](./28-rag.md)「会話での参照（Phase B）」。 — #17・サブ issue #233（2026-11-03 着手）

- [x] 設計の細部を今のコードと突き合わせる（28-rag.md「着手時に決め直したこと（Phase B）」）・レビュー（切り替えは入力欄の左・探すのに失敗したらエラーにして止める。どちらも推奨どおり）
- [x] マイグレーション（`Conversation.knowledgeEnabled`）と会話の API（作成・`PATCH` は送った項目だけ変える・分岐で引き継ぐ。一覧・作成・変更・分岐の応答に `knowledgeEnabled`）
- [x] 検索（`lib/server/knowledge.ts` の `searchKnowledge`。今のモデルのチャンクから類似度の高い順に 5 件・0.40 以上。今のモデルのドキュメントが無ければ埋め込みを作らない）
- [x] 抜き出しをシステムプロンプトにする（`lib/knowledge/prompt.ts`。役割の後・現在の日時の前）・`/api/chat` の `knowledgeEnabled`・最初の `knowledge_sources` のイベント・探すのに失敗したら 502 / 500
- [x] エージェントモードで、抜き出しを渡した応答では最初から外部と通信するツールを止める（`runAgentLoop` の `knowledgeSources`。止めた理由の文に「登録したドキュメント」を足した）
- [x] 画面（入力欄の左の `KnowledgeToggle`・ドキュメントが無いと入れられない（`useKnowledgeAvailability`）・会話を作る前の下書き・切り替えの失敗のお知らせ・応答の下の `KnowledgeSources`・メタデータの `knowledgeSources`（空の配列は「見つからなかった」）・管理画面の説明の文）
- [x] UT（`knowledge.test.ts` に prompt の 9 件・`message-metadata.test.ts` に 6 件・`request-body.test.ts` に knowledgeEnabled と会話の変更の項目）・IT（`chat-knowledge.test.ts` 15 件・会話の作成 / 変更 / 分岐の knowledgeEnabled）・E2E（`knowledge-chat.spec.ts` 8 件。実際に探して答えるものは CI でスキップ）。全体の E2E で、入れられない理由を名前に混ぜた切り替えが「サイドバー」のボタンの部分一致に当たると分かり、理由を `title` へ移した
- [x] ドキュメント（`docs/01`・`02`・`03`・`04`・`05`・`06`・`07`・`09`・`10`・`12`・`28`、`CLAUDE.md`、README（日本語・英語）、`.claude/rules/{api,database,security,testing}.md`）

## フェーズ63: RAG — ノートのリポジトリを保管庫として同期する（#17 Phase C）

手元にクローンしたノートのリポジトリ（フォルダ）を RAG の保管庫として取り込み、変わった分だけを反映する。正本はリポジトリ、このアプリの DB は探すための索引（作り直せる派生物）。設計は [28-rag.md](./28-rag.md)「保管庫の同期（Phase C）」。 — #17・サブ issue #235（2026-11-03 着手）

- [x] 設計（`docs/28-rag.md` に Phase C を足す。手元の 3 つ（`my-knowledge-notes`・`my-idea-notes`・`my-lessons-learned`）でファイル・チャンク・同じ名前の重なり・`.venv` の混入を測った）・レビュー（取り込むのは既定のブランチ（main）のコミット済みの中身だけ。ほかは推奨どおり）
- [x] 保管庫の設定（`KNOWLEDGE_VAULTS`・`knowledge-vault-config.ts`）・パスでの見分け（名前を `保管庫の名前/パス`。マイグレーションで `vault`・`sourceHash`）
- [x] 同期（`knowledge-vault.ts`。git は `ls-tree`・`cat-file` で既定のブランチだけ、フォルダはたどる。差分は blob の ID / SHA-256 とモデルで決める）と API（一覧・差分・1 ファイルの同期・設定に無い保管庫の索引の削除）。検索は設定にある保管庫だけ。画面から上げる件数の上限（200）に保管庫のファイルを数えない
- [x] 画面（ドキュメントのダイアログの「保管庫」・`KnowledgeVaultItem`・`useKnowledgeVaults`（1 ファイルずつ・止める・失敗のファイル）・入力欄の切り替えは保管庫のファイルも「ある」に数える）
- [x] UT（`knowledge-vault.test.ts` 52 件）・IT（`knowledge-vaults.test.ts` 26 件。一時フォルダの本物の git のリポジトリ）・E2E（`knowledge-vault.spec.ts` 7 件。OS の一時フォルダの保管庫）。手元の 3 つで差分を確かめ、`my-lessons-learned` を画面から同期して出典に出ることを確かめた
- [x] ドキュメント（`docs/01`・`02`・`03`・`04`・`05`・`06`・`07`・`10`・`12`・`28`、`CLAUDE.md`、README（日本語・英語）、`manuals/setup-guide-macos.md`、`front/.env.example`、`.claude/rules/{api,database,security,testing}.md`）

## フェーズ64: RAG — 会話から覚えさせたことをメモの保管庫に書く（#17 Phase D）

会話で「これ覚えておいて」と頼んだことを、エージェントがメモの保管庫（Phase C の保管庫の 1 つ）に 1 件 1 ファイルで書き（実行前に承認）、main にコミットして索引に入れる。次の会話から「ドキュメントを参照」で引ける。設計は [28-rag.md](./28-rag.md)「会話から覚えさせる（Phase D）」。 — #17・サブ issue #236（2026-11-03 着手）

- [x] 設計（`docs/28-rag.md` に Phase D を足す。手元に書き込み先に向くリポジトリが無いこと・Phase C が main のコミット済みだけを読むためコミットまでが要ることを確かめた）・レビュー（書き込み先は新しい非公開のリポジトリ `my-chat-memory`（手元と GitHub に作成済み）。ほかは推奨どおり）
- [x] メモの形と検証（`lib/knowledge/memory.ts`・`types/knowledge/memory.ts`。名前・種類・長さ・frontmatter（説明は JSON の文字列で引用）・作った日の読み取り・鍵らしい文字列の判定）
- [x] 書き込み・コミット・索引への反映（`lib/server/knowledge-memory.ts`。main 以外なら書かない・承認の間の変更を確かめる・`git add` → `git commit --only`・コミットできなければ索引に入れない）と `save_memory`（承認付き・`runTimeoutMs` 120 秒。`KNOWLEDGE_MEMORY_VAULT` は `knowledge-vault-config.ts` の `getMemoryVault`）
- [x] 承認カード（`MemoryApprovalPreview`。「メモを保存します / 更新します」・置き場所・差分・コミットの 1 行。差分の表示を `DiffPreview` にまとめた）
- [x] 一時フォルダに複製したメモの保管庫で、大きいモデルに自然な言い方で覚えさせて確かめた（ツールの説明で文章の確認をさせない・保存の後に「ドキュメントを参照」を入れられるよう読み直す（`useChat` の `onMemorySaved`）を直した）
- [x] UT（`knowledge-memory.test.ts` 50 件）・IT（`knowledge-memory.test.ts` 16 件。一時フォルダの本物の git のリポジトリ・`/api/chat` の許可と拒否・フックでのコミットの失敗）・E2E（`knowledge-memory.spec.ts` 6 件。ツール呼び出しの 3 件は軽量モデルでスキップし、`qwen3.8:27b` で全件通した）
- [x] ドキュメント（`docs/01`・`02`・`03`・`04`・`05`・`06`・`07`・`09`・`10`・`12`・`15`・`28`、`CLAUDE.md`、README（日本語・英語）、`manuals/setup-guide-macos.md`、`front/.env.example`、`.claude/rules/{api,security,testing}.md`）

## フェーズ65: マルチエージェント — 調べもの・読みものをサブエージェントに任せる（#26 Phase A）

エージェントモードのモデルが、Web の調べもの（`researcher`）・手元の読みもの（`reader`）をサブエージェントに任せ、まとめた結果だけを受け取って答える（委譲のツール `delegate_to_agent`。設定で有効にしたときだけ）。設計は [29-multi-agent.md](./29-multi-agent.md)。 — #26・サブ issue #239（2026-11-03 着手）

- [x] 設計（`docs/29-multi-agent.md`。`qwen3.8:27b` が委譲のツールを使い分け、会話を見ない相手に分かる仕事の文を書けることを確かめた）・レビュー（有効にする方法は設定の切り替え・顔ぶれは Web と手元の読むだけ・進捗は終わってから手順を出す・`search_documents` は手元の読み手だけ。ほかも推奨どおり）
- [x] ループの共通化（`agent.ts` の `executeToolCall`。「モデルへ渡していないツールは実行しない」を足した）とサブエージェントのループ（`sub-agent-loop.ts` の `runSubAgent`。ラウンド 6・150 秒で途中の問い合わせも止めてまとめる・300 秒で止めて記録を返す）・サブエージェントの定義（`sub-agents.ts`）
- [x] 委譲のツール（`delegate_to_agent`。1 つずつ・1 応答 4 回・保険の 330 秒・`Tool.timeoutMs`）と登録したドキュメントを探すツール（`search_documents`。`subAgentOnly`）
- [x] 設定の切り替え（「サブエージェントに任せる」・`enableSubAgents`）と委譲の記録の表示（`SubAgentRunDetails`・見出しの「サブエージェント: Web の調べもの」）。保存した記録を読み直すと `subAgent` が消えていたのを直した（`message-metadata.ts` の `parseSubAgentRun`）
- [x] 大きいモデル・本物の SearXNG で確かめた（委譲は 6 回中 3 回。2 つの委譲が時間切れになり調べた分が失われたため、150 秒で途中の問い合わせも止めてまとめ、300 秒で止めても記録を返すようにし、リサーチャーに読み直さない指示を足した）
- [x] 画面を触って、サブエージェントを使っているかが分からなかったため、入力欄の横に切り替え（`SubAgentToggle`）を出し、委譲の見出し・実行中の表示をサブエージェントのアイコンと色にした（実行中は任せた相手・仕事・経過時間）。下の「実行中」が順番待ちの委譲を出していたのを、まだ結果の届いていない最初の呼び出しにした。見出しをサブエージェントだと分かる仕事の名前（「サブエージェント: Web の調べもの」）にした（役割の名前はプリセットの「リサーチャー」とぶつかった）
- [x] UT（`sub-agent.test.ts` 27 件・`tool-call-progress.test.ts` に `firstPendingToolCall`・`request-body.test.ts` に `enableSubAgents`）・IT（`chat-agent-sub-agent.test.ts` 16 件・`chat-agent-sub-agent-time.test.ts` 3 件）・E2E（`multi-agent.spec.ts` 6 件。実際に任せる 1 件は軽量モデルでスキップし、`qwen3.8:27b` で全件通した）
- [x] ドキュメント（`docs/01`・`02`・`03`・`04`・`05`・`06`・`07`・`09`・`12`・`28`・`29`・`models/qwen3.8-27b.md`、`CLAUDE.md`、README（日本語・英語）、`.claude/rules/{api,security,documentation}.md`）

## フェーズ66: マルチエージェント — 任せている間の中の手順と順番待ちを出す（#26 Phase B）

サブエージェントに任せている間に、中の手順（検索・読んだページ）を逐次出し、同じ応答で順に実行するツールの「順番待ち」を「実行中」と見分けて出す。呼び出しごとの ID で、画面がツールの結果・承認を当てるようにする。設計は [29-multi-agent.md](./29-multi-agent.md)「任せている間の表示（Phase B）」。 — #26・サブ issue #242（2026-11-03 着手）

- [x] 設計（Phase A を使って分かったこと: 中の手順が終わるまで見えない・順番待ちも「実行中」・名前の順で結果を当てている）・レビュー（Phase B を先に入れ #241 は別の PR・下の表示に今の手順を出す。ほかも推奨どおり）
- [x] 呼び出しの ID（`callId`。開始・結果・承認の依頼）と、ID での記録の更新・承認カードの決着（`useChat` の名前ごとの FIFO をやめた）
- [x] 中の手順のイベント（`ToolContext.emit`・`sub_agent_step_*`）と実行中の表示（委譲の行を開くと中の手順が増える・下の表示に今の手順）
- [x] 順番待ち（`createInOrderQueue` の `isBusy`・`queued`・`tool_call_begin`・時計のアイコンの「順番待ち」）
- [x] UT（`tool-call-progress.test.ts` に呼び出しの ID・順番待ち・中の手順、`sub-agent.test.ts` に `isBusy`）・IT（`chat-agent-sub-agent.test.ts` に中の手順の経過・順番待ち・並べて実行するツール、`chat-agent-approval.test.ts` に承認の依頼の ID）・E2E（`multi-agent.spec.ts` に 2 つ任せたときの順番待ちと中の手順。軽量モデルでスキップし、`qwen3.8:27b` で 7 件すべて通した）
- [x] ドキュメント（`docs/02`・`03`・`06`・`07`・`09`・`12`・`29`、`CLAUDE.md`）

## フェーズ67: 応答の途中で指示を割り込ませる（#241）

エージェントモードの生成中に、入力欄から追加の指示を送り、エージェントが次の区切り（次の問い合わせの前）で読んで、作業を捨てずに方針を直して続ける。サブエージェントに任せている間に届いたら、ここまでの情報でまとめさせてメインに戻す。設計は [30-agent-interrupt.md](./30-agent-interrupt.md)。 — #241（2026-11-03 着手）

- [x] 設計（`docs/30-agent-interrupt.md`。承認の待ち合わせ・呼び出しの ID・ラウンドの区切りを使う）・レビュー（本文を書き終えてから答え直す・サブエージェントはそこまででまとめて戻る・履歴では直前の質問に足す。ほかも推奨どおり）
- [x] 受け箱（`lib/agent/instructions.ts`）と指示の API（`POST /api/agent/responses/[id]/instructions`。2,000 文字・1 応答 5 件・終わった応答は 404）
- [x] ループでの反映（区切りで読む・本文を書き終えた後も続ける・サブエージェントのまとめ始め（`instructionSignal`・`limit: 'instruction'`））
- [x] 画面（生成中の「割り込む」・`InstructionNote`・読んだ位置に並べる（`toolCallIndex`）・停止で入力欄に戻す）と保存・履歴（直前の質問に足す）
- [x] 実際のモデル（`qwen3.8:27b`）で、調べものの途中に「日本語の出典だけ・3 行で」と割り込み、次の区切りで読まれて指示どおりに答えることを確かめた
- [x] UT（`agent-interrupt.test.ts` 17 件）・IT（`chat-agent-instruction.test.ts` 7 件。`chat-agent.test.ts` のイベントの並びに `response_started`）・E2E（`agent-interrupt.spec.ts` 6 件。実際に割り込む 2 件は軽量モデルでスキップし、`qwen3.8:27b` で全件通した）
- [x] ドキュメント（`docs/01`・`02`・`03`・`04`・`05`・`06`・`07`・`09`・`10`・`12`・`30`・`README.md`（索引）、`CLAUDE.md`、README（日本語・英語）、`.claude/rules/{api,security,error-handling,documentation}.md`）

## フェーズ68: MCP サーバーへの接続（#208）

エージェントを MCP のクライアントにして、利用者が選んだ MCP サーバーのツールをエージェントのツールとして使えるようにする。まず手元のサーバー（stdio）を入れ、リモートのサーバー（HTTP）と OAuth は後の Phase にする。設計は [31-mcp-client.md](./31-mcp-client.md)。 — #208・サブ issue #245（2026-11-04 着手）

- [x] 調査（SDK の挙動・Next.js の Route Handler からの接続・`qwen3.8:27b` のツールの数ごとの選択）
- [x] 設計（`docs/31-mcp-client.md`）・レビュー（M7 は承認が要るツールを通し、読んだものを承認カードに出す。ほかも推奨どおり）
- [x] 設定の読み込みと検証（`MCP_CONFIG_PATH`）
- [x] 接続の管理とツールの登録（`syncMcpTools()`）
- [x] ツールの実行・承認・読んだ出どころごとの持ち出しの抑止
- [x] 画面（承認カード・ツールの見出し・設定のサーバーの状態）
- [x] UT（`mcp.test.ts`）・IT（`chat-agent-mcp.test.ts` 25 件。本物の stdio のサーバー）・E2E（`mcp.spec.ts` 7 件。ツールを呼ばせる 3 件は軽量モデルでスキップし、`qwen3.8:27b` で全件通した）
- [x] ドキュメント（`docs/01`・`02`・`03`・`04`・`05`・`06`・`07`・`09`・`10`・`12`・`31`・`README.md`（索引）、`CLAUDE.md`、README（日本語・英語）、`front/.env.example`、`manuals/setup-guide-macos.md`、`.claude/rules/{api,security,testing,documentation}.md`）

## フェーズ69: 教訓ログの導入（#247）

誤り・失敗・ハマりから得た教訓を `docs/lessons-learned.md` に蓄積する。運用は `.claude/rules/lessons-learned.md`。 — #247（2026-11-05 着手）

- [x] 教訓の本体（`docs/lessons-learned.md`）と運用ルール（`.claude/rules/lessons-learned.md`）
- [x] ドキュメント（`CLAUDE.md`・`docs/README.md`・`docs/04`・`docs/07`）

## フェーズ70: リモートの MCP サーバーへの接続（#208 Phase C）

リモートの MCP サーバー（Streamable HTTP）につなぎ、OAuth 2.1 で認証するサーバーも使えるようにする。設計は [32-mcp-remote.md](./32-mcp-remote.md)。 — #208・サブ issue #249（2026-11-05 着手。同日に保留。つなぐ相手が決まってから再開する）

- [x] 調査（Atlassian の公式サーバーの公開のメタデータ・MCP の認可の仕様・SDK の OAuth の挙動）
- [ ] 設計（`docs/32-mcp-remote.md`）・レビュー
- [ ] HTTP の接続と固定のヘッダーの認証
- [ ] OAuth（認証の開始・コールバック・トークンの保存・更新・取り消し）
- [ ] リモートのサーバーの承認の扱い
- [ ] UT・IT・E2E
- [ ] ドキュメント

## フェーズ71: 応答が空で終わる不具合の修正（#251）

Ollama がストリームの途中で返すエラーを読まず、応答が空のまま終わっていた。空の応答の再生成は保存が 404 になり、届いた回答が失われた。 — #251（2026-11-05 着手）

- [x] 原因の調査（Ollama との間に記録の中継を挟み、`{"error":"XML syntax error..."}` の行を確かめた）
- [x] `error` の行を読む（エージェント・サブエージェント・通常のチャット）
- [x] 本文が出る前のやり直しと、ツールの結果を残す失敗の伝え方
- [x] 本文の無い応答を画面に残さず、エラーを出す
- [x] 実際のモデル（`qwen3.8:27b`）で 10 回送り、Ollama のエラー 2 回がやり直しで通ることを確かめた
- [x] UT（`ollama-stream-error.test.ts` 4 件）・IT（`chat-agent-stream-error.test.ts` 9 件）
- [x] E2E（`chat-streaming.spec.ts`・`regenerate.spec.ts` に 1 件ずつ足した。2 ファイル 13 件が通過）
- [x] ドキュメント（`docs/03`・`07`・`09`・`docs/models/qwen3.8-27b.md`・`docs/lessons-learned.md`、`CLAUDE.md`、`.claude/rules/api.md`）

## フェーズ72: Dependabot の警告 23 件の解消（#257）

Dependabot の警告 23 件（critical 1・high 4・medium 17・low 1）を 1 本の PR にまとめて解消する。Dependabot の PR（#253〜#256）は lockfile から `overrides` の記録が消えていて CI が落ち、`image-size` も脆弱な版に戻るため使わない。 — #257（2026-12-17 着手）

- [x] `next`・`eslint-config-next` 16.4.5、`mermaid` `^12.4.1`（`katex` が 0.18.10 になる）
- [x] lockfile の中で `vite` 8.3.8・`cross-spawn` 7.1.2・`dompurify` 3.5.1・`typescript-eslint` 8.75.0（公開から 7 日以上の版だけ）
- [x] `pnpm.overrides` に `effect`・`minimatch` を足す（親が修正された版を求めないため）
- [x] 確認（lint・format:check・typecheck・UT・`pnpm build`。IT・E2E は CI）
- [x] ドキュメント（`docs/02`・`04`・`06`・`07`・`11`）

## フェーズ73: Dependabot の警告 3 件（glob・semver）の解消（#259）

#258 のマージ後に出た Dependabot の警告 3 件（medium。glob 1・semver 2）を解消する。Dependabot の自動の更新は 2 件とも失敗した。 — #259（2026-12-17 着手）

- [x] lockfile の中で `semver` 6.3.2・7.8.6（親の求める範囲の中で上がるため `overrides` は使わない）
- [x] `pnpm.overrides` で `glob` を 14 系に上げる（archiver-utils 5.0.2 が `^10.0.0` を求め、10 系に直った版が無いため。使うのは 14 系にもある `glob.sync` だけ）
- [x] `minimatch` の上書きを外す（glob 14 が `^11.0.8` を求め、外す条件を満たしたため）
- [x] 確認（lint・format:check・typecheck・UT・`pnpm build`。IT・E2E は CI）
- [x] ドキュメント（`docs/06`・`07`）
