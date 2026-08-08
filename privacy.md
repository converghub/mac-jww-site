---
layout: default
title: Privacy Policy
permalink: /privacy/
---

# Privacy Policy — JWW Viewer for Mac
最終更新: 2026-08-09

## データ収集
- アプリは個人情報・解析データ・クラッシュレポートを自動送信しません。
- クラッシュ診断は端末内の `Application Support/MacJWW/CrashReports` に保存される場合があります。サポート窓口へ送るかどうかはユーザーが都度選択します。
- Pro 購入状況は StoreKit 2 のローカルレシートでのみ確認し、外部サーバーへ送信しません。
- Beta参加フォームは現在公開していません。将来公開する場合、送信された連絡先・環境・利用目的・希望機能だけを beta 連絡と製品改善の優先順位付けに使い、図面ファイルは収集しません。

## ストレージとアクセス権
- アプリはユーザーが明示的に選択した図面ファイルまたはdirectoryだけを読み書きします。
- App Sandboxの`User Selected File Read/Write`を使用します。app container内の設定・診断・Undo dataと、ユーザーが選択したfile/directoryおよびその明示的な保存先を境界とし、それ以外の任意fileを走査しません。
- 電気CAE projectは元図面に隣接するversioned `*.cadsidecar.json`へ保存します。Undo復旧snapshotは端末内のApplication Supportへ保存します。いずれも自動アップロードしません。semantic dataはJWW本体へ埋め込まれず、sidecarを失うと電気的な接続・盤・シーケンス情報をflat図形から完全復元できません。
- 図面を開いた場合、ファイル名・レイヤ名・図面内文字の一部・警告数などの検索用メタデータを macOS のローカル Spotlight インデックスへ登録する場合があります。この情報は端末内検索のために使われ、アプリから外部サーバーへ送信されません。

## ネットワーク通信
- 起動時や通常操作で外部サーバーへ自動接続しません。
- App Store 由来の In-App Purchase 通信のみ、Apple のサーバーと行われます。
- AI アシスト機能を利用する場合に限り、ユーザーが選択した範囲（メタデータ／概要／全文）を外部 API へ送信します。
  - 送信範囲は毎回ユーザーが選択できます。
  - 送信先はアプリ設定で指定されたエンドポイントです。
  - ローカル AI / private endpoint を使う場合も、送信前確認と scope 選択を省略しません。
- DWG cloud 変換を利用する場合、選択したDWGのファイル名と内容を、設定済みproviderへ明示同意後に送信します。
- AI / Codex / DWG provider は、認証アカウントにリクエストを紐付け、入力内容や利用記録を各providerの規約に従って保持または二次利用する場合があります。本アプリはproviderがリアルタイム処理後にデータを破棄するとは保証しません。送信前にproviderの規約を確認してください。
- Proの`Codex CADチャット`を利用する場合、別途起動したloopbackの`codex app-server`へ、ユーザーの**指示文と `metadata`**だけを送信します。`metadata`の内容と上限は選択modeごとに固定します。
  - 「送信前の確認」をリクエストごとに表示し、キャンセル時や未同意時は送信・描画しません。
  - 汎用作図modeのmetadataは図形件数、範囲、単位、active layer、document/revision identityです。
  - 電気CAEmodeのmetadataはproject ID/revision/digest/state、library ID/version、設計profile、object counts、最大64件ずつのsheet/device/net summaryと省略件数です。profileには電圧等の設計入力、device/net summaryには参照符号・種類・端子/接点数・potential等が含まれます。
  - 図面ファイル本体、図面内文字本文、ファイルパス、API key、backend/automation tokenはmodel contextへ送信しません。電気CAEの初期contextとbounded queryではdescription、attributes、approval/waiver本文、catalog/symbolのsource path/payloadも送りません。queryは明示object typeのtyped detailをrevision-boundで返し、1 request累積8 calls / 128 objects / 256 KiBを超えると変更前に中止します。
  - この除外はアプリが自動付加するcontextに対するものです。指示文は入力どおり送られるため、ユーザーが指示へfile path、個人情報、顧客情報、secretを書いた場合、その文字列は送信されます。
  - loopback 接続でも payload はアプリ外の Codex プロセスへ渡り、Codex CLI の認証・provider 設定に従って、指示文、metadata、同一会話の過去 context が OpenAI または設定済み model provider へ送信されます。fully offline とは表現しません。
  - MacJWWはmode別threadで、汎用作図には`cad_apply_primitives`だけ、電気CAEには2つのbounded read toolとpreview-only `electrical_submit_plan`だけを公開します。read-only/network-disabledの専用turnと既定tool無効化を要求しますが、外部app-serverのhost readを完全隔離する保証ではありません。未知notificationやmode外activityを検出した場合は変更前に中止します。
  - 任意のapp-server capability tokenはWebSocket peer authenticationにだけ使用し、prompt、endpoint、logへ含めません。OpenAI API keyやCodex login credentialをMacJWWへ入力する機能ではありません。
  - 電気CAEのtool応答はpreviewに留まり、明示承認までprojectを変更しません。削除・定格・安全関連回路等には追加確認が必要で、unwaived DRC errorが残るpreviewは反映できません。反映後は1回のUndoで取り消せます。

## サードパーティサービス
- Analytics / Crashlytics / 広告 SDK は利用していません。
- Rust ライブラリや SwiftUI などオープンソースコンポーネントは、端末外へデータを送信しません。
- 任意のAI / Codex / DWG cloud機能で外部providerへ送るデータは、App Store privacy label上、`Other User Content`、`User ID`、`Product Interaction`をApp Functionality目的・ユーザーにリンク・追跡なしとして保守的に申告します。

## 保管期間
- ユーザー設定（レイヤ外観、テーマ、最近使ったファイルなど）は端末内 `UserDefaults` に暗号化されず保存され、アプリ削除時に消去されます。
- 外部providerへ明示送信したデータの保管期間は各providerの規約に従い、本アプリから削除時期を保証または制御できません。

## お問い合わせ
一般的なプライバシーの質問は、機密情報を含めず [GitHub Issues](https://github.com/converghub/mac-jww-site/issues) へ投稿してください。Issue は公開されるため、氏名、メールアドレス、図面、顧客情報、ログ、購入情報、API key を記載・添付しないでください。本アプリ独自のアカウントやサーバー保存データはありません。公開窓口では扱えない個別情報が必要な手続きは、安全な非公開窓口が案内されるまで送信しないでください。

---

The application does not automatically upload personal data or analytics during normal local use. AI requests are only sent when the user explicitly chooses a scope. Codex CAD Chat sends the instruction as entered plus bounded, mode-specific metadata after per-request confirmation; excluded file data, paths, and secrets are not appended automatically, but anything typed into the instruction is transmitted. DWG cloud conversion sends the selected filename and file content after explicit consent. A configured provider may link requests to its account and retain or reuse data under its own terms; MacJWW does not guarantee transient provider processing. The App Store privacy answers therefore conservatively disclose Other User Content, User ID, and Product Interaction for App Functionality, linked to the user, and not used for tracking. Electrical changes remain a preview until explicit approval. Crash diagnostics may be stored locally, but they are never uploaded automatically. For general English privacy questions, open a public [GitHub Issue](https://github.com/converghub/mac-jww-site/issues) without personal or confidential information; do not attach drawings, logs, receipts, or crash reports.
