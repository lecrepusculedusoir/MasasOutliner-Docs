# 付録3 `cmd://` リンクで使用可能なコマンド一覧

本文中に `cmd://コマンド名` の形式で記述すると、ダブルクリックでアプリケーションの各種ダイアログや機能を直接呼び出すことができます。マニュアルやテンプレート内に「設定を開く」「PDF出力する」といったショートカットリンクを埋め込む際に便利です。

※ コマンド名は大文字・小文字を区別します。

---

## ファイル・入出力・印刷関連

| コマンド記述例 | 実行される機能 |
| :--- | :--- |
| `cmd://newDocAction` | 新規ドキュメントを作成 |
| `cmd://loadAction` | `.olt` ファイルを開くダイアログを表示 |
| `cmd://saveAction` | 現在のドキュメントを上書き保存 |
| `cmd://saveAsAction` | 名前を付けて保存ダイアログを表示 |
| `cmd://importMdAction` | Markdown形式 (`*.md`) のインポート |
| `cmd://importOpmlAction` | OPML形式 (`*.opml`) のインポート |
| `cmd://importWzAction` | WZ形式テキスト (`*.txt`) のインポート |
| `cmd://exportPdfAction` | PDF形式 (`*.pdf`) へのエクスポート |
| `cmd://exportMdAction` | Markdown形式 (`*.md`) へのエクスポート |
| `cmd://exportOpmlAction` | OPML形式 (`*.opml`) へのエクスポート |
| `cmd://printAction` | 印刷設定ダイアログを表示 |
| `cmd://docPropertyAction` | ドキュメントのプロパティを表示 |
| `cmd://exitAction` | アプリケーションの終了 |

---

## 検索・移動・ツール関連

| コマンド記述例 | 実行される機能 |
| :--- | :--- |
| `cmd://searchAction` | 検索バーを表示 (`Ctrl + F`) |
| `cmd://replaceAction` | 置換バーを表示 (`Ctrl + H`) |
| `cmd://navBackAction` | ノード選択履歴を戻る (`Alt + ←`) |
| `cmd://navForwardAction` | ノード選択履歴を進む (`Alt + →`) |
| `cmd://toolTemplateAction` | テンプレート編集サブパネルを開く |
| `cmd://toggleAudioToolBarAction` | 音声コントロールツールバーの表示 / 非表示切り替え |

---

## 設定・ヘルプ関連

| コマンド記述例 | 実行される機能 |
| :--- | :--- |
| `cmd://appConfigAction` | アプリケーション設定ダイアログを表示 |
| `cmd://highlightConfigAction` | カスタムハイライト設定ダイアログを表示 |
| `cmd://dateConfigAction` | 日付形式設定ダイアログを表示 |
| `cmd://timeConfigAction` | 時刻形式設定ダイアログを表示 |
| `cmd://onlineManualAction` | オンライン操作マニュアルをブラウザで開く (`F1`) |
| `cmd://aboutAction` | バージョン情報・ライセンスダイアログを表示 |
