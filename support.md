---
layout: default
title: Support
permalink: /support/
---

# Support — JWW Viewer for Mac
最終更新: 2026-08-09

## お問い合わせ窓口 / Contact
- 公開サポート: [GitHub Issues](https://github.com/converghub/mac-jww-site/issues)
- 通常は 2 営業日以内の一次返信を目標としますが、SLA ではありません。
- Issue は公開されます。図面、購入レシート、個人情報、顧客名、住所、API key、ログなどの機密情報を投稿・添付しないでください。

## よくある質問 (FAQ)
1. **Q: Jw_cad 公式アプリですか？**
   - A: 本アプリは非公式ビューアであり、Jw_cad 開発元とは提携していません。
2. **Q: Pro 機能のライセンスは Mac 間で共有できますか？**
   - A: 同一 Apple ID でサインインしていれば、`復元` ボタンから購入を再適用できます（Family Sharing 対応予定）。
3. **Q: 図面が開けない／描画が崩れる場合は？**
   - A: まず [GitHub Issues](https://github.com/converghub/mac-jww-site/issues) に、機密情報を除いた再現手順、macOS とアプリのバージョン、期待結果、実際の結果だけを投稿してください。公開 Issue へ図面を添付しないでください。匿名化・最小化したサンプルが必要な場合も、安全な受渡し方法を個別に案内するまでは送信しないでください。
4. **Q: AI アシストは何を送信しますか？**
   - A: ユーザーが選択した範囲（メタデータ／概要／全文）のみ送信します。送信しない運用も可能です。
5. **Q: ローカルAIなら図面は完全に端末内だけですか？**
   - A: アプリは自動送信しませんが、ローカル/private endpoint を指定した場合もアプリ外プロセスへ payload を渡します。送信範囲の確認と明示操作は毎回必要です。詳しくは [Privacy Policy]({{ site.baseurl }}/privacy#ネットワーク通信) を確認してください。
6. **Q: Beta参加フォームでは何を送信しますか？**
   - A: Beta参加は現在募集していません。将来フォームを公開する場合も、参加連絡に必要なメールアドレス、利用環境、用途、希望機能だけを対象とし、図面ファイルはフォームでは収集しません。
7. **Q: Jw_cad移行チュートリアルはありますか？**
   - A: バックアップ、JWW/JWC閲覧、PDF/DXF共有、互換診断、Save As、外部確認の手順を初回リリースのヘルプとして準備中です。Mac版Jw_cadや完全互換を主張しません。
8. **Q: 法人利用や複数台導入はできますか？**
   - A: 公開可能な範囲の予定台数、配布方法、セキュリティ要件を [GitHub Issues](https://github.com/converghub/mac-jww-site/issues) からお問い合わせください。図面ファイルは自動送信されません。現時点では法人向け SLA は未提供で、MDM や Apple Business Manager の対応は個別確認です。社名や契約情報などの非公開情報は Issue に記載しないでください。
9. **Q: Codex CADチャットで図面を描くには？**
   - A: Proを有効にし、別のTerminalで`codex app-server --listen ws://127.0.0.1:4500`を起動してから、CADインスペクタの`Codex CADチャット`を使います。汎用作図と電気CAEは別mode・別threadです。送信前の確認はrequestごとに必要です。送るのは指示文とbounded metadataで、図面file bytes・file path・key/tokenをmodel contextへ自動追加しません。電気CAEのread-only queryは明示object typeのtyped detailだけを1 request累積8 calls / 128 objects / 256 KiBまで返し、description、attributes、approval/source payload等を除外します。ただし指示文は入力どおり送るため、指示に書いた機密情報は送信されます。指示・metadata・同一会話の過去contextはCodex CLI設定に従ってOpenAIまたは設定済みmodel providerへ送られます。任意のcapability tokenでWebSocket peer認証もできますが、現在のWebSocket/dynamic toolはexperimentalであり、App Store配布版での一般提供はsandboxed release acceptance完了後に案内します。
10. **Q: 電気CAEで何ができますか？**
   - A: 現行の実装境界では、`ElectricalProject`を正本としてDevice/Terminal/Net/Wire、Contactとladder Coil、記号・部品、盤配置を管理します。device・terminal追加、複数端子net/wire接続、DRC、採番preview/apply、相互参照、BOM/terminal/wire/cable/PLC I/O帳票、relay scenario評価、panel physical DRCを提供します。semantic viewを明示投影すると、主回路・制御回路に加えenclosure/DIN rail/duct/device footprintを含む盤内配置もCAD/PDF/DXFへ描画し、同一版の重複投影は避け、更新時は1 transactionで置換します。代表案件としてDOL motor starter fixtureを収録しています。これは汎用の電気設計認証や任意案件の自動完成を意味しません。
11. **Q: Codexの電気変更は自動反映されますか？**
   - A: いいえ。`electrical_submit_plan`はpreviewだけを生成し、before/after DRCと変更概要を表示します。明示承認した場合だけsemantic projectをatomic commitし、1回のUndoで全体を戻せます。非公開fieldの消失を防ぐため、Codexのwhole-object upsertは新規IDだけを許可し、既存object編集とprofile変更は現行manual UIへ戻します。削除、定格、導体仕様、安全関連回路等は追加確認が必要で、unwaived DRC errorが残るpreviewは反映できません。
12. **Q: 電気図面はどの形式で保存・共有できますか？**
   - A: semantic projectは元図面に隣接するversioned sidecarへ保存・再読込します。壊れた/別本体用のsidecarは上書きせず、理由を表示し、ユーザー確認でtimestamp付きquarantineへ退避できた場合だけ再作成します。成果物bundleにはproject JSON、DRC、相互参照、BOM/terminal/wire/cable/PLC I/OのJSON/CSVとloss manifestを含められます。PDF/DXFはflat drawingとして出力し、失われるsemantic情報をmanifestへ記録します。現行のnative JWW writerは新規電気図面、text/symbol/polyline、semantic round-tripを保証できないため、JWW出力はtyped blockerとして拒否し、silent lossは行いません。
13. **Q: DRCやシーケンス検証に通れば安全・規格適合ですか？**
   - A: いいえ。local deterministic checkはsoftware上の構造・接続・scenario・盤配置規則を確認する証跡です。professional engineering review、FAT、SAT、現地commissioning、法令・規格適合性評価は別途、資格者や関係者が実施して証跡を残してください。

## Log／診断情報の提供方法
1. メニュー `ヘルプ > 診断ログを表示` を開き、該当する最新ログを Finder で表示します。
2. クラッシュ診断が必要な場合は、端末内 `Application Support/MacJWW/CrashReports` の該当ファイルを確認してください。
3. 公開 Issue には再現手順と機密性のない診断概要だけを記載してください。ログやクラッシュ診断は自動送信されません。
4. ログ、図面、クラッシュ診断に個人情報や社外秘情報が含まれる場合、公開 Issue へは添付しないでください。安全な受渡し方法が個別に提示されるまで送信しないでください。

## Refund & Billing
- Mac App Store の返金は Apple サポート（reportaproblem.apple.com）にて申請してください。
- Pro 機能は買い切り型のアプリ内課金です。別の Mac でも同じ Apple ID で「復元」を実行すると利用を再開できます。

## Accessibility
- VoiceOver: レイヤーマトリクス、計測ツールの主要操作にラベルを設定しています。
- キーボード操作: ショートカット一覧はメニュー `ヘルプ > ショートカット` で確認可能です。

---

For English support, open a public [GitHub Issue](https://github.com/converghub/mac-jww-site/issues) with a non-confidential description of the problem. Do not post drawings, purchase receipts, personal data, client information, API keys, logs, or crash reports. Diagnostics are never uploaded automatically. We aim to send an initial response within two business days (JST), but this is not an SLA.
