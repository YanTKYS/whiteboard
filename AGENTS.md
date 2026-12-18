# AGENTS.md

AI が本リポジトリで作業するときの最低限のルールです。仕様や手順の詳細は [README.md](./README.md)、変更履歴は [CHANGELOG.md](./CHANGELOG.md) を正とし、ここには重複して書きません。

## 前提（維持すること）

- 社内閉域ネットワーク向けの IIS + ASP.NET（.NET Framework 4.7 以上）アプリ。本体は `default.aspx` 1 ファイルで、C#・HTML・CSS・JS を同居させている。ビルド工程はない。
- Windows 認証（AD）と `web.config` の `<deny users="?" />` を維持する。認証・認可を緩めない。
- ファイルは UTF-8 のまま配置する。`web.config` の `<globalization fileEncoding="utf-8" />` を削除・変更しない。`default.aspx` と `web.config` は組で扱う。
- jQuery（`common/jquery-3.6.0.min.js`）は別途配置でリポジトリに含めない。同梱・CDN 化・バージョン変更をしない。
- 管理者判定は AD グループ（`local.config` の `AdminGroup`）。グループ名をコードに書かない。未設定・失敗時は拒否（fail-closed）を保つ。

## 無断で変えないもの

- 投稿データ（`data/` の JSON）の保存形式・ファイル名（`yyyyMMdd_<GUID>.json`）・平文保存と描画時エスケープの方針・7 日の保存期間。変える場合は既存データへの影響を明記する。
- アクセス制御（本人削除・管理者削除）、`X-Requested-With` による CSRF 対策、HTTP キャッシュ無効化、セキュリティヘッダー（CSP など）、`data/` `logs/` の直接アクセス遮断。
- `ValidateRequest="false"` と `requestValidationMode="2.0"` の組み合わせ（`<` を含む投稿のため）。

## 作業ルール

- `data/`・`logs/`・`local.config` の実物や、実運用の投稿・ユーザー名・AD グループ名を、コミット・テスト・PR・Issue に持ち込まない。テストデータは架空の値にする。
- 依頼（Issue）の範囲だけを変更する。要件外の再設計・依存追加・CI や配備構成の追加をしない。
- 利用者・運用・データ形式に影響する変更では、同じ PR で README と CHANGELOG を更新する（CHANGELOG の運用方針に従う）。軽微な修正は不要。
- `AGENTS.md` は開発用であり、IIS への配備対象にしない。
- 実行環境（IIS・AD）がない場合、動作確認はコードと文書の読解にとどまる。確認できなかった事項は PR に明記する。
- PR を作成してもマージはせず、レビューを待つ。
