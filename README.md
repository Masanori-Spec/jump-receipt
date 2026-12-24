# JumpReceipt | PDF内部リンクの名前空間監査

[配布ZIPをダウンロード](./JumpReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 監査前日本語レポート（配布ZIP内: `examples/audit/review.ja.html`） · 固定後レポート（配布ZIP内: `examples/pinned/review.ja.html`） · 元PDF（配布ZIP内: `examples/desk.pdf`） · 固定後PDF（配布ZIP内: `examples/pinned/pinned.pdf`） · 検証記録（配布ZIP内: `docs/VERIFICATION.md`） · [MIT](LICENSE)

業務手順PDFの2つのリンクは同じ `Guide`。PDF Name型 `/Guide` は2ページ目のXYZビュー、文字列型 `(Guide)` は3ページ目のFitビューへの参照。しかし実際のMuPDFリンクAPIは両方3ページ目、PopplerのHTML変換は両方2ページ目として扱いました。文字列型 `(New)` はPopplerでは未解決。同ページでも表示位置・倍率が異なる場合があります。

JumpReceiptは、**PDF Nameオブジェクトとバイト文字列**、旧`/Dests`と`/Names /Dests`名称ツリー、ページとビューの違いを分離する無料ローカル監査ツールです。型別解決と2比較モデルを示し、確認したリンクだけを選択したページ参照＋ビュー引数の直接配列に固定します。原本・名称テーブルは変更しません。

## 使い方

Python 3.10以上、pypdf 6.21.4（公式PyPIから別途導入可）。通信・アカウント不要。展開して合成例のHTMLか、以下を実行。

```
python jumpreceipt.py audit examples/desk.pdf my-audit
python jumpreceipt.py pin examples/desk.pdf examples/reviewed-plan.json my-copy
```

自分のPDFは `my-audit/plan-template.json` を複製し原本SHA-256を保持、確認したリンクを列挙します（以下のハッシュは例示）。

```
{"version":1,"source_sha256":"原本のハッシュを転記","pins":[{"link":"P0001-A0001","namespace":"legacy"},{"link":"P0001-A0002","namespace":"tree"}]}
```

レポートの実際のID、有効な `legacy` / `tree` 候補のみ選択。`P0001-A0001` は1ページ目・注釈1番目（リンク以外も含む）。別側のみの候補でも自動選択しません。欠損/不正の選択不可。pinで原本一致・重複等を検証し、新フォルダに `pinned.pdf`、日英HTML/JSON監査票、receipt.jsonを出力。対象範囲のPDFで空計画は完全バイトコピー。終了0は処理成功（全リンク正常ではない）、2は不正・未対応・出力先既存。

## レポートの読み方

- Typed route：Name型は旧名称辞書、バイト文字列は名称ツリー。対応ASCIIバイト・大小文字を区別。
- Legacy catalog preference：旧カタログ辞書が存在する場合はそこだけ検索、なければツリー。Tree then legacy：キーごとにツリーを優先、欠損時に旧側。明示した比較モデルであり、全Poppler/MuPDF挙動の保証ではありません。
- `page_conflict` はページ差、`view_conflict` は同ページ・ビュー差、`same_target_both` は両方同一、`wrong_namespace` は宣言側なし・別側有効、`missing` は両方欠損。不正/未対応/他アクションは別表示。JSONに全ビュー引数とnull、両辞書を記録。
- 合成例15リンク：ページ差4、ビュー差2、別側のみ2、宣言側のみ2、両方同じ2、直接1、欠損1、外部リンク対照1（未訪問）。9リンクを選択固定、6リンクは未編集。`Missing` は未解決のまま。名称テーブルを保持し、参照先を捏造しません。

## 対応範囲・注意

- 暗号化なしPDF、1〜500ページ、64MiB以下、ページ注釈1,000、リンク3,000以下。pypdf strict解析。旧辞書・ツリー各2,000キー、深さ20、ノード1,000。重複/未整列キー、不正Limits、循環/共有子、不正ノード種別を拒否。ASCII英数字、`_ . -`、内部空白の1〜64文字。Unicode/BOM等対象外。名称値は配列または`/D`配列を持つ辞書。不正値は推測せず記録。
- `/Subtype /Link` の `/Dest` または `/A` の `/S /GoTo` と `/D`。追加アクション、チェーン、Dest/A併存、不明トークン、外部ページ参照は対象外。URI等別アクションを辿りません。共有注釈は拒否、間接参照を持つ個別リンクのみ編集可。共有GoToアクションは選択リンクで個別化。
- 現PDFのページ間接参照と `/Fit`, `/FitB`, `/FitH`, `/FitBH`, `/FitV`, `/FitBV`, `/XYZ`, `/FitR`、正しい引数数、有限数±1,000,000・小数3桁以内、許容null、正常FitR矩形、非負XYZ倍率。ページ1始まり、PDFユーザ座標。再直列化後に数値意味を検証するが、元字句・実ビュー画面の一致保証ではありません。
- リンク注釈専用。しおり、起動アクション、スクリプト、フォーム、署名、添付、タグ、外部ファイルなどは未検証。AcroForm/Perms/OpenAction/AA/Outlines/OCProperties/Collection/StructTreeRootや他名称カテゴリを持つPDFは複製を拒否。複雑PDFの多くは対象外。複製は再直列化されるためオブジェクト番号・メタデータ表現等が変化し得ます。署名・全バイト保持の保証なし。ページ描画命令ハッシュ、矩形/回転、両名称辞書、未選択監査リンク行、選択直接配列を照合。モデル外の意味の完全保持は保証しません。実際の受領側アプリで確認し、原本・計画を保存してください。

## 実アプリ確認

実PyMuPDF/MuPDF 1.26.6リンクAPI、Poppler 25.03.0 HTML変換、pypdf名称収集APIを5合成経路（前後、旧側のみ、ツリーのみ、空の旧側＋ツリー）で実行。各37/37ページ経路一致、MuPDFの直接ビュー11・名前ビュー21一致、9リンクは両消費経路18/18で選択ページ、直接配列9/9一致。外部リンク対照保持・未訪問。元と複製の全5ページ描画像一致。Poppler HTMLはページ確認でビュー未検証。GUIクリック、Adobe Reader、ブラウザ、実端末、アクセシビリティ、実業務文書は未検証。詳細はexamplesの実処理記録。

独立テストはReportLab 4.4.10、実処理検証はPyMuPDF 1.26.6（別依存、同梱なし、[AGPLまたは商用](https://pymupdf.readthedocs.io/en/latest/about.html#license-and-copyright)）。本体MIT。 `python -m unittest discover -s tests -v` と `python tests/native_check.py --out native-recheck` で再検証。合成例のみ、外部公開・通信・課金なし。
