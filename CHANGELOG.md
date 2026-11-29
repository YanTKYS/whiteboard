# 変更履歴 (CHANGELOG)

伝言板システム (Whiteboard) の主要な変更履歴です。現行の利用・セットアップ手順は [README.md](./README.md) を参照してください。

## この文書の扱い

- このリポジトリにはバージョン番号・タグ・GitHub Releases がありません（2026-11-29 時点で確認）。そのため **バージョンは付けず、PR のマージ時期（月単位）で区切って** 記録しています。新たなバージョン番号は推測で付けません。
- 根拠は、マージ済み PR #1〜#13 と、そのコミットメッセージ・差分です。PR 本文とコミットメッセージ・最終的なコードが食い違う場合は、コミット・コードを優先し、その旨を注記しています。
- 軽微な修正は省略しています。詳細は各 PR を参照してください。
- 日付は GitHub / git に記録されたマージ日です（タイムゾーンにより前後 1 日ずれることがあります）。
- **今後の運用**: 利用者・運用・データ形式に関わる主要な変更を行う PR では、この文書も合わせて更新します。バージョン管理を始める場合は、その時点で見出しを置き換えます。
- 凡例: ⚠ は、既存の配置済み環境・保存済みデータ・運用に影響する変更です。

## 現在の到達点（2026-11 時点）

- 閉域ネットワーク向けの、IIS + ASP.NET（Windows 認証 / AD）で動く付箋型伝言板。1 投稿 1 JSON ファイルで保存し、投稿から 7 日後に自動削除する。
- 管理者による強制削除は AD グループの所属で判定する（`local.config` の `AdminGroup`）。
- 投稿内容は平文で保存し、描画時にエスケープする。CSP などのセキュリティヘッダーを付与している。
- ファイルは UTF-8 のまま配置できる（`web.config` の `fileEncoding`）。
- 自作部分は MIT License。

## 2026-11

- **ライセンスを整備**。自作部分に MIT License を付与し、`LICENSE` を追加。README に適用範囲と、対象外（jQuery、`local.config`、`data/`、`logs/` など）を明記した。コードの動作は変更なし。（[#13](https://github.com/YanTKYS/whiteboard/pull/13)、Issue [#12](https://github.com/YanTKYS/whiteboard/issues/12)）

## 2026-08

- ⚠ **管理者判定を共有パスワードから AD グループ所属に変更**。パスワード入力画面を廃止し、削除のたびに AD へ所属を問い合わせる。グループ名は `local.config` に置き、リポジトリには含めない。未設定・グループ不在・AD 到達不可のときは、誰にも管理者削除を許可しない。（[#10](https://github.com/YanTKYS/whiteboard/pull/10)）
  - 運用への影響: 管理者削除を使うには、AD に管理者グループを作り、`local.config` を作成する必要がある。
  - 経緯: 同じ PR の途中で、いったんソース内の SHA-256 ハッシュ固定を外部設定 `secrets.config`（PBKDF2）に移した後、`secrets.config` を `local.config` に改称して AD 方式へ置き換えた。**PR の本文は途中段階（PBKDF2 方式）の説明のままで、最終的な内容と一致しない。** 現行の仕様は README とコードが正。
- ⚠ **保存時エスケープから描画時エスケープへ変更**。投稿を HTML エンコードせず平文で保存する。あわせて Content-Security-Policy（nonce 方式）、`X-Frame-Options`、`X-Content-Type-Options`、`Referrer-Policy` を追加した。（[#10](https://github.com/YanTKYS/whiteboard/pull/10)）
  - データへの影響: この変更より前に作成された `data/` の JSON は、`&lt;` や `<br>` が文字としてそのまま表示される（コミットメッセージに記載。開発中のデータは削除する前提だった）。
- **公開前のセキュリティ対応**。ソースに埋め込まれていた管理者パスワードのハッシュを除去。`web.config` で Windows 認証と未認証拒否（`deny users="?"`）を有効化。`.gitignore` を追加し、`data/`・`logs/`・`local.config`・jQuery の誤コミットを防止した。（[#10](https://github.com/YanTKYS/whiteboard/pull/10)）
- ⚠ **ASPX を UTF-8 のまま配置できるよう変更**。`web.config` に `<globalization fileEncoding="utf-8" />` を追加し、README の Shift-JIS 変換手順（[#5](https://github.com/YanTKYS/whiteboard/pull/5) で追加）を削除した。（[#11](https://github.com/YanTKYS/whiteboard/pull/11)）
  - 運用への影響: 以前に Shift-JIS へ変換して配置していた環境では、`default.aspx` と `web.config` を必ずセットで差し替える。
- **既存バグの修正**。Ctrl+Enter の二重投稿、Ctrl+Enter がタイトル欄で効かない問題、他ユーザーが先に削除した付箋が画面に残る問題、一覧再読込時の画面のちらつきを修正した。（[#11](https://github.com/YanTKYS/whiteboard/pull/11)）

## 2026-07

- **サーバー・クライアントのリファクタリングとバグ修正**。（[#9](https://github.com/YanTKYS/whiteboard/pull/9)）
  - CSRF 対策として、`action` 付きリクエストに `X-Requested-With` ヘッダーを必須にした。
  - 付箋 ID の厳密な検証、タイトル（50 文字）・本文（400 文字）のサーバー側長さ検証、色のホワイトリスト検証を追加した。
  - エラーを `logs/yyyyMM.log` に記録し、HTTP ステータス付きの JSON エラー応答にした。
  - 「10<20」のように `<` を含む投稿が要求検証エラーになる問題を、`ValidateRequest="false"` と `requestValidationMode="2.0"` で解消した。
  - 投稿者名（AD 表示名）が未エスケープで出力される問題を修正した。
  - 色の定義を一元化し、定数・共通処理を整理した。
- ⚠ **`web.config` の既定値を本番向けに変更**: `debug="false"`、`customErrors mode="RemoteOnly"`（従来は `debug="true"`、`customErrors mode="Off"`）。検証時にエラー詳細を見たい場合は設定を戻す。（[#9](https://github.com/YanTKYS/whiteboard/pull/9)）
  - 注記: PR #9 の本文にある「投稿は保存前に HTML エンコードする」は、2026-08 の変更（上記）で平文保存に置き換わっている。

## 2026-06

- 重複ロジックの除去と一貫性の改善（リファクタリング）。（[#8](https://github.com/YanTKYS/whiteboard/pull/8)）

## 2026-05

- **UI/UX の改善 10 項目**。管理者モードの表示（ヘッダーが赤くなり、バナーを表示）、読み込み中表示、トースト通知、色の凡例、色フィルター、並び順の切り替え、期限が近い付箋の警告表示、文字数カウンター、キーボードショートカット（Esc / Ctrl+Enter）。（[#7](https://github.com/YanTKYS/whiteboard/pull/7)、2026-05-23）
- 「掲載期限」の表示が文字化けする問題を修正した。（[#6](https://github.com/YanTKYS/whiteboard/pull/6)）
- ソースの文字コードを UTF-8 に統一し、コード内コメントを英語化した。初版は Shift-JIS で保存されていたため、文字化けが発生していた。（[#4](https://github.com/YanTKYS/whiteboard/pull/4)）
  - 注記: 直後の [#5](https://github.com/YanTKYS/whiteboard/pull/5) で「配置時に Shift-JIS へ変換する」手順を README に追加したが、2026-08 の [#11](https://github.com/YanTKYS/whiteboard/pull/11) で不要になった（上記）。
- **AD 表示名のキャッシュ（60 分）、`data/`・`logs/` の HTTP 直接アクセス遮断（自動配置の `web.config`）、月次エラーログを追加**。（[#3](https://github.com/YanTKYS/whiteboard/pull/3)）
- パストラバーサル対策、色のホワイトリスト検証、入力検証の強化。（[#2](https://github.com/YanTKYS/whiteboard/pull/2)）
- README を追加（概要とセットアップ手順）。（[#1](https://github.com/YanTKYS/whiteboard/pull/1)）
- **初版**を登録（2026-05-22、`default.aspx` と `web.config`）。付箋の投稿（7 日後に期限切れ）、本人削除、共有パスワードによる管理者削除、AD 表示名の取得を備えていた。保存ファイル名（`yyyyMMdd_<GUID>.json`）は初版から現行まで同じ形式。

## 確認できていない事項

- 実際に運用されている環境の有無・台数・配置時期は、リポジトリからは分からないため記載していません。⚠ の影響は、既存環境がある場合の注意事項です。
- 参考として挙げられていた [lg_toolkit_guide](https://github.com/YanTKYS/lg_toolkit_guide) には、この作業の環境からアクセスできなかったため、その文書の方針は反映していません。
