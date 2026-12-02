---
layout: default
title: Privacy Policy
permalink: /privacy/
---

# Privacy Policy — Sashigane
最終更新: 2026-11-16（AI・クラウド DWG・MCP を含まない初回の版に合わせた公開前草案）

## データ収集
- アプリは個人情報・解析データ・クラッシュレポートを自動送信しません。
- クラッシュ診断は端末内の `Application Support/MacJWW/CrashReports` に保存される場合があります。サポート窓口へ送るかどうかはユーザーが都度選択します。
- Pro の購入状況は StoreKit 2 で確認します。商品情報と購入状況の確認のため、起動時を含めて Apple の App Store と通信します。購入の情報を開発者のサーバーへ送信することはありません。
- Beta参加フォームは現在公開していません。将来公開する場合、送信された連絡先・環境・利用目的・希望機能だけを beta 連絡と製品改善の優先順位付けに使い、図面ファイルは収集しません。

## ストレージとアクセス権
- アプリはユーザーが明示的に選択した図面ファイルまたはdirectoryだけを読み書きします。
- App Sandboxの`User Selected File Read/Write`を使用します。app container内の設定・診断・Undo dataと、ユーザーが選択したfile/directoryおよびその明示的な保存先を境界とし、それ以外の任意fileを走査しません。
- 電気CAE projectは元図面にrelated itemとして隣接するversioned `*.macjwwcad`へ保存します。Undo復旧snapshotと明示回復時のsidecar quarantineは端末内のApplication Supportへ保存します。いずれも自動アップロードしません。semantic dataはJWW本体へ埋め込まれず、sidecarを失うと電気的な接続・盤・シーケンス情報をflat図形から完全復元できません。
- Spotlightへの図面登録は初期設定でOFFです。設定から基本登録を選ぶと、形式と図形種別ごとの要素数をランダム鍵から作る識別子と共にCore Spotlightへ渡します。ファイル名、図面文字、レイヤ/グループ名、警告本文、外部画像名は基本登録に含めません。
- 詳細登録は図面ごとに登録内容を表示し、その図面への明示同意後だけ有効になります。未同意の別図面は基本項目に留めます。詳細登録にはファイル名、図面文字の一部、レイヤ/グループ名、警告本文、外部画像名が含まれ得ます。旧版で登録した情報と現行登録は設定から削除を依頼できます。OSの検索結果への反映時刻・保存期間・同期挙動はアプリから保証できません。
- 登録の寿命: 図面を開くたびに登録を更新し、各登録には30日の有効期限を付けます。閉じた図面の登録は期限まで残り、設定の削除操作でまとめて消せます。開いている図面の移動をアプリが追従した場合は旧位置の登録と詳細登録への同意を取り消し、新位置を現在の設定で登録し直します。アプリが起動していない間の削除・移動は検知できず、期限切れか削除操作で消えます。
- この版には Handoff（別のMacで作業を続ける機能）と、iCloud による設定・キー割り当ての同期は含まれていません。設定はこのMacの中だけに保存されます。
- 最近使った項目への追加は個別にOFFにできます。OFFは今後の追加を止めます。既存のmacOS履歴、アプリ内履歴やアクセス権を自動では削除しません。OS連携停止はSpotlight新規登録と最近使った項目への新規追加をまとめて停止します。

## ネットワーク通信
- 起動時や通常操作で、開発者や第三者のサーバーへ自動接続しません。
- Apple の App Store とは、Pro の商品情報と購入状況の確認のため、起動時を含めて StoreKit 2 で通信します。購入状況の確認に通信を使うため、完全なオフライン動作は保証しません。
- この版には、AI アシスト、Codex CAD チャット、DWG のクラウド変換、AI クライアント（MCP）による図面の読み取りと提案は含まれていません。図面の内容やファイルを外部のサービスや AI へ送る機能はありません。
- 「ローカル制御」をオンにした場合（初期設定はオフ）、トークンを持つ同じMacのプログラムは、現在の図面のファイル名、現在のレイヤ名と選択中の図形の番号、レイアウト・印刷プリセット・シートセットの名前、最近使った図面の場所と存在の有無（「最近使った項目に追加」がオフのときは返しません）、操作ログを読み取り、図面を開く・閉じる・コマンドを実行するなどの操作ができます。アプリはこれらを開発者や第三者へ送りません。
- AppleScriptでは、他のアプリやスクリプトが、現在の図面のファイル名などの状態を読み取り、スクリプトが指定した図面を開く・閉じる、全体表示、グリッドの切り替えができます。アプリの設定にオン・オフはなく、送り元のアプリごとにmacOSが「オートメーション」の許可を求めます。

## サードパーティサービス
- Analytics / Crashlytics / 広告 SDK は利用していません。
- Rust ライブラリや SwiftUI などオープンソースコンポーネントは、端末外へデータを送信しません。
- App Store のプライバシー申告は「データの収集なし」です。開発者や第三者がアプリからデータを受け取る経路はありません。
- App Store Connectへ入力する申告とapp bundleの`PrivacyInfo.xcprivacy`は、同じ内容（収集するデータの種類なし・追跡なし）を維持します。

## 保管期間
- ユーザー設定（レイヤ外観、テーマ、最近使ったファイルなど）は端末内 `UserDefaults` に暗号化されず保存されます。アプリを削除しても、macOSは次のものを自動では削除しません。
  - アプリとQuick Look拡張のコンテナ（`~/Library/Containers/` の中。設定、診断、Undoの復旧、保存の途中記録を含みます）。
  - キーチェーンの項目: ローカル制御のトークン、保存の安全確認に使う鍵、図面ごとの保存の世代の記録（項目名に図面の場所から作ったハッシュが入り、図面の数だけ増えます）。
  - Spotlightに登録した項目（有効期限の30日まで）。アプリを削除する前に、設定から登録を削除できます。
  - 復旧候補・保存の途中記録・安全確認用の鍵を削除すると、未保存編集の救出や以前の保存結果の確認ができなくなる場合があります。削除の前に原本・補助ファイル・必要な復旧候補を保管し、保存結果を確認してください。復旧や保存の途中なら削除を止め、サポートへご相談ください。
- DXFの外部参照プレビューで選んだDXFへの読み取り許可は、元図面の版と参照枠を識別するハッシュとともに、このMacに保存されます。同じ枠のプレビューを開き直すときに、許可とファイルの内容を確認して再表示します。設定の「外部ファイルの権限をすべて解除」で保存した許可を削除できます。
- 設定の書き出しは、初期設定では外観・キーボードショートカット・保存設定だけを、利用者が選んだ場所のJSONファイルへ保存します。ローカル制御の設定と、DWG変換に使う実行ファイルのパスは、「このMac用のバックアップ」を選んだ場合だけ含めます。トークンはどちらにも含めません。設定ファイルの読み込みでは変更点を確認画面に表示し、接続・自動化の項目は利用者が選んだ場合だけ反映します。

## お問い合わせ
プライバシーに関するお問い合わせは [kominka.tech@gmail.com](mailto:kominka.tech@gmail.com) で受け付けます。最初は添付なしの文章でお問い合わせください。一般的な質問は、機密情報を含めず [GitHub Issues](https://github.com/converghub/mac-jww-site/issues) へ投稿してください。Issue は公開されるため、氏名、メールアドレス、図面、顧客情報、ログ、購入情報、API key を記載・添付しないでください。本アプリ独自のアカウントやサーバー保存データはありません。公開窓口では扱えない個別情報が必要な手続きは、安全な非公開窓口が案内されるまで送信しないでください。

---

The application does not automatically upload personal data or analytics during normal local use. It checks Pro product information and purchase status with Apple's App Store through StoreKit 2, including at launch, and sends no purchase information to the developer. This version does not include AI assist, Codex CAD Chat, cloud DWG conversion, drawing access for AI clients (MCP), Handoff, or iCloud sync of settings; it has no feature that sends drawing content or files to an outside service or AI. The App Store privacy answer is therefore "Data Not Collected", and the bundled PrivacyInfo.xcprivacy declares no collected data types and no tracking. When local control is turned on (off by default), a program on the same Mac that holds the token can read the current drawing's file name, the current layer name and selected shape numbers, layout, plot-preset and sheet-set names, the locations of recent drawings and whether they exist (not returned while adding to recent items is off) and the operation log, and can open and close drawings and run commands; the app does not send this to the developer or third parties. Through AppleScript, which has no switch in the app and for which macOS asks for Automation permission per sending app, other apps and scripts can read status such as the current drawing's file name, open and close drawings they name, fit the view and toggle the grid. Crash diagnostics may be stored locally. They are not uploaded automatically. To share diagnostics with support, the user explicitly chooses a scope and reviews the contents before sending. Settings stay unencrypted in the app's container on this Mac. Deleting the app does not remove the app's and the Quick Look extension's containers (settings, diagnostics, undo recovery and in-progress save records), the keychain items (the local-control token, the save-safety key, and per-drawing save records whose names contain a hash of the drawing's location and grow with the number of drawings), or Spotlight entries until they expire after 30 days; you can remove the Spotlight entries from Settings before deleting the app. Preserve original drawings, sidecars and recovery candidates before removing local data or keys. Removing recovery records or keys can prevent recovering unsaved work. An exported settings file contains only appearance, shortcut, and save preferences by default; automation and converter-executable settings are included only when the user chooses a backup for this Mac, and tokens are never included. Importing a settings file shows the changes first and applies connection or automation settings only when the user selects them. For privacy questions, email [kominka.tech@gmail.com](mailto:kominka.tech@gmail.com) without attachments. For general English privacy questions, you can also open a public [GitHub Issue](https://github.com/converghub/mac-jww-site/issues) without personal or confidential information; do not attach drawings, logs, receipts, or crash reports.
