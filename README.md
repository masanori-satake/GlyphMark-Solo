# GlyphMark-Solo

[![Version](https://img.shields.io/badge/version-v1.2.1-blue.svg)](package.json)
[![Visual Studio Marketplace](https://vsmarketplacebadges.dev/version/masanori-satake.glyphmark-solo.svg?label=Marketplace&color=blue)](https://marketplace.visualstudio.com/items?itemName=masanori-satake.glyphmark-solo)
[![Open VSX](https://img.shields.io/open-vsx/v/masanori-satake/glyphmark-solo?label=Open%20VSX)](https://open-vsx.org/extension/masanori-satake/glyphmark-solo)
[![GitHub release (latest by date)](https://img.shields.io/github/v/release/masanori-satake/GlyphMark-Solo)](https://github.com/masanori-satake/GlyphMark-Solo/releases)

<p align="center">
  <strong>Language / 言語:</strong> <a href="#english">English</a> | <a href="#japanese">日本語</a>
</p>

---

<a id="english"></a>
## English

**GlyphMark-Solo** — your own glyphs on the files and folders you hunt for.

The Explorer tree shows file types, but not what *you* are looking for. GlyphMark-Solo lets you assign a glyph — a mark you choose yourself, like a stamp on a map — to a catalog of items. Matching files and folders then carry that glyph next to their name, so what you hunt for floats up by glyph alone, without searching.

![Glyphs in the Explorer tree, next to Git's M badge](images/explorer-glyphs.png)

---

<a id="en-toc"></a>
### 📑 Table of Contents

- [💡 Key Features](#en-key-features)
- [📦 Installation & Updates](#en-installation)
- [🗂️ The Catalog](#en-catalog)
- [🚀 Assigning Marks](#en-assigning-marks)
- [⌨️ Commands](#en-commands)
- [🔧 Settings](#en-settings)
- [📋 Requirements](#en-requirements)
- [📝 Notes](#en-notes)
- [🔒 Data Storage & Privacy](#en-privacy)
- [🛠️ Developer Documentation](#en-developer-docs)
- [📄 License](#en-license)

---

<a id="en-key-features"></a>
### 💡 Key Features

- **Your icon theme stays untouched.** Marks are Explorer badges (FileDecoration). They never replace icons and never claim a colour, so Git's `M` / `U` badges and change colours keep working, side by side (`M, ✦`).
- **Silent until you choose.** Nothing is assigned by default. An item without a glyph does nothing.
- **100% local.** Git history and file stats only. No tracking, no network, zero dependencies.

---

<a id="en-installation"></a>
### 📦 Installation & Updates

#### Method 1: Install from Visual Studio Marketplace (Recommended)

##### A. Install via VS Code UI

1. Open the Extensions view (`Ctrl+Shift+X`).
2. Search for **GlyphMark-Solo**.
3. Click **Install**.

##### B. Install via Web Browser

Open the [Visual Studio Marketplace page](https://marketplace.visualstudio.com/items?itemName=masanori-satake.glyphmark-solo) and click **Install**.

#### Method 2: Install from Open VSX Registry

Open the [Open VSX page](https://open-vsx.org/extension/masanori-satake/glyphmark-solo) and follow the instructions there. This is the route for editors that use Open VSX (for example VSCodium).

#### Method 3: Install from VSIX Package File (Offline / Manual)

1. Download the `.vsix` file from [GitHub Releases](https://github.com/masanori-satake/GlyphMark-Solo/releases).
2. In the editor, open the Extensions view → **…** menu → **Install from VSIX…** and select the file.

Updates are delivered through the same channel you installed from.

---

<a id="en-catalog"></a>
### 🗂️ The Catalog

| Item | Looks at |
|---|---|
| Created recently | first commit within N days |
| Updated recently | last commit (or file time) within N days |
| Updated frequently | at least M commits within N days |
| Not updated for a long time | last update older than N days |
| Last edited by me | last commit author is you (git config) |
| Last edited by a named person | last commit author matches a name/email (repeatable) |
| Name contains text | file name contains a string (repeatable) |
| Path contains text | relative path contains a string (repeatable) |
| Large file | size at least N KB |

When several items match, the badge shows the first one in list order — the list order is the priority order, and the assignment form reorders rows by drag & drop; the tooltip lists every match with its evidence (for example `✦ Created recently — created 5d ago`). A folder carries the highest-priority mark found inside it, with counts in its tooltip (`◆ Path contains text — 12 inside`). Toggle folder marks with `glyphmark.folderBadges`.

---

<a id="en-assigning-marks"></a>
### 🚀 Assigning Marks

Run **GlyphMark: Edit Mark Assignments** from the Command Palette. The one-screen form lists the catalog; click a mark cell to open the glyph palette (or type any 1–2 character glyph), adjust the parameters, and save to your user settings or the workspace settings (handy for sharing a legend with your team). The palette opens on monochrome symbols drawn in the editor's UI font, so marks sit quietly next to Git's letter badges; a Symbols / Emoji toggle in the palette switches to colour emoji instead (setting `glyphmark.paletteStyle`, default `symbol`).

The same assignments live in settings as `glyphmark.marks`, so you can also edit them as JSON:

```jsonc
"glyphmark.marks": [
  { "item": "createdRecent", "glyph": "✦", "days": 30 },
  { "item": "updatedFrequently", "glyph": "↻", "days": 90, "minCount": 10 },
  { "item": "pathContains", "glyph": "◆", "text": "docs/" }
]
```

Run **GlyphMark: Recalculate Marks** after big history changes; commits and checkouts are also picked up automatically via the git HEAD watcher.

---

<a id="en-commands"></a>
### ⌨️ Commands

| Command | Description |
|---|---|
| `GlyphMark: Edit Mark Assignments` | Opens the one-screen form for assigning glyphs to catalog items. |
| `GlyphMark: Recalculate Marks` | Recalculates the marks, for example after big history changes. |

---

<a id="en-settings"></a>
### 🔧 Settings

| Setting | Default | Description |
|---|---|---|
| `glyphmark.marks` | `[]` | Mark assignments: a list of catalog items with a chosen glyph. Items without an entry do nothing. The list order is the priority order. |
| `glyphmark.folderBadges` | `true` | Show aggregated marks on folders (a folder carries the highest-priority mark found inside it). |
| `glyphmark.paletteStyle` | `symbol` | Glyph palette shown first in the assignment form: monochrome symbols (`symbol`) or colour emoji (`emoji`). This only switches the picker palette — marks already assigned do not change. |

---

<a id="en-requirements"></a>
### 📋 Requirements

- **VS Code**: `v1.90.0` or later.
- Git-based items read the workspace's git history; in folders without git, time-based items fall back to file modification times (see Notes).
- Virtual workspaces are not supported (the extension reads local git history and file stats). In Restricted Mode, the extension does not run git in the workspace and ignores workspace-folder values of `glyphmark.marks`; marks from user settings and file times/sizes still work.

---

<a id="en-notes"></a>
### 📝 Notes

- Badges are limited to 1–2 characters by VS Code — that is why marks are glyphs, not words like `[New]`. The full wording lives in tooltips.
- Git statistics come from one `git log` pass per repository. In folders without git, time-based items fall back to file modification times (noted in the tooltip); author and frequency items simply do not match there.
- Up to 20,000 files per workspace folder are considered.

---

<a id="en-privacy"></a>
### 🔒 Data Storage & Privacy

Everything happens locally. The extension reads only git history and file stats, plus your `glyphmark.*` settings; assignments are stored in the user or workspace settings you choose when saving. There is no tracking, no network access, and zero runtime dependencies.

---

<a id="en-developer-docs"></a>
### 🛠️ Developer Documentation

- Development and release rules for contributors and AI agents: [AGENTS.md](AGENTS.md)
- Build & test (vanilla JS, no build step):

```bash
npm run check        # syntax check for all JS
npm test             # unit tests (node --test)
npm run package      # build the VSIX (runs the version check first)
```

---

<a id="en-license"></a>
### 📄 License

[MIT License](LICENSE)

---

<a id="japanese"></a>
## 日本語

**GlyphMark-Solo** — 探したいファイルとフォルダに、自分のグリフを。

エクスプローラのツリーはファイルの形式は教えてくれますが、**自分が探しているもの** は教えてくれません。GlyphMark-Solo は、項目カタログに自分で選んだグリフ（地図に打つスタンプのようなマーク）を割り当てる拡張です。該当するファイルとフォルダの名前の横にそのグリフが付くので、探し物が検索するまでもなくグリフだけで浮かび上がります。

![エクスプローラーのツリーに付いたグリフ。GitのMバッジと並んで見えます](images/explorer-glyphs.png)

---

<a id="ja-toc"></a>
### 📑 目次

- [💡 主な機能](#ja-key-features)
- [📦 インストールと更新](#ja-installation)
- [🗂️ 項目カタログ](#ja-catalog)
- [🚀 マークの割り当て](#ja-assigning-marks)
- [⌨️ コマンド](#ja-commands)
- [🔧 設定](#ja-settings)
- [📋 動作環境](#ja-requirements)
- [📝 注意](#ja-notes)
- [🔒 データの保存とプライバシー](#ja-privacy)
- [🛠️ 開発者向けドキュメント](#ja-developer-docs)
- [📄 ライセンス](#ja-license)

---

<a id="ja-key-features"></a>
### 💡 主な機能

- **アイコンテーマには触りません。** マークはエクスプローラのバッヂ（FileDecoration）です。アイコンを差し替えず、色も主張しないので、Git の `M` / `U` バッヂや変更色はこれまでどおり働き、並んで共存します（`M, ✦`）。
- **選ぶまで静かです。** 既定では何も割り当てません。グリフのない項目は何もしません。
- **100% ローカル。** 材料は git 履歴とファイル情報だけ。トラッキングなし、ネットワークなし、依存ゼロ。

---

<a id="ja-installation"></a>
### 📦 インストールと更新

#### 方法 1: Visual Studio Marketplace からのインストール（推奨）

##### A. VS Code UI からインストール

1. 拡張機能ビューを開きます（`Ctrl+Shift+X`）。
2. **GlyphMark-Solo** を検索します。
3. **インストール** をクリックします。

##### B. Web ブラウザからインストール

[Visual Studio Marketplace のページ](https://marketplace.visualstudio.com/items?itemName=masanori-satake.glyphmark-solo) を開いて **Install** をクリックします。

#### 方法 2: Open VSX Registry からのインストール

[Open VSX のページ](https://open-vsx.org/extension/masanori-satake/glyphmark-solo) を開いて、そちらの案内に従ってください。Open VSX を使うエディタ（VSCodium など）向けの経路です。

#### 方法 3: VSIX パッケージファイルからのインストール（オフライン／手動）

1. [GitHub Releases](https://github.com/masanori-satake/GlyphMark-Solo/releases) から `.vsix` ファイルをダウンロードします。
2. エディタで拡張機能ビュー → **…** メニュー → **VSIX からインストール…** を開いて、ファイルを選択します。

更新は、インストールした経路と同じ経路で届きます。

---

<a id="ja-catalog"></a>
### 🗂️ 項目カタログ

| 項目 | 見るもの |
|---|---|
| 新しく作られた | 初回コミットが N 日以内 |
| 最近更新された | 最終コミット（または更新日時）が N 日以内 |
| 頻繁に更新されている | 直近 N 日に M 回以上コミット |
| 長く更新されていない | 最終更新が N 日より前 |
| 自分が最後に編集した | 最終コミットの作者が自分（git config） |
| 指定した人が最後に編集した | 最終作者が名前／メールに一致（複数行可） |
| 名前に文字を含む | ファイル名に文字列を含む（複数行可） |
| パスに文字を含む | 相対パスに文字列を含む（複数行可） |
| サイズが大きい | サイズが N KB 以上 |

複数項目に一致した場合、バッヂは並び順で最初の1つになります。並び順がそのまま優先順位で、割り当てフォームでは行をドラッグ＆ドロップで並び替えられます。ツールチップに一致した全項目と根拠（例：`✦ 新しく作られた — 作成 5日前`）が並びます。フォルダには配下の最優先マークが付き、件数はツールチップに出ます（`◆ パスに文字を含む — 配下に 12 件`）。フォルダのマークは `glyphmark.folderBadges` で切り替えます。

---

<a id="ja-assigning-marks"></a>
### 🚀 マークの割り当て

コマンドパレットから **GlyphMark: マーク割り当てを編集** を開きます。一画面のフォームにカタログが並ぶので、マークのセルをクリックしてグリフパレットから選ぶ（または1〜2文字の任意のグリフを入力する）、パラメータを調整する、保存先（ユーザー設定／ワークスペース設定。チームで凡例を共有するならワークスペース側）を選んで保存します。パレットは、エディタの UI フォントで単色に描かれるシンボルから開きます。Git の文字バッヂの隣でも浮きません。カラーの絵文字が好みなら、パレット内の「シンボル／絵文字」切り替えで変更できます（設定 `glyphmark.paletteStyle`、既定は `symbol`）。

割り当ては設定 `glyphmark.marks` にも同じ形で残るので、JSON で直接編集することもできます。

```jsonc
"glyphmark.marks": [
  { "item": "createdRecent", "glyph": "✦", "days": 30 },
  { "item": "updatedFrequently", "glyph": "↻", "days": 90, "minCount": 10 },
  { "item": "pathContains", "glyph": "◆", "text": "docs/" }
]
```

履歴が大きく変わったときは **GlyphMark: マークを再計算** をどうぞ。コミットやチェックアウトは git HEAD の監視で自動的に拾います。

---

<a id="ja-commands"></a>
### ⌨️ コマンド

| コマンド | 説明 |
|---|---|
| `GlyphMark: マーク割り当てを編集` | 項目カタログへのグリフ割り当てを行う一画面のフォームを開きます。 |
| `GlyphMark: マークを再計算` | マークを再計算します（履歴が大きく変わったときなど）。 |

---

<a id="ja-settings"></a>
### 🔧 設定

| 設定 | 既定値 | 説明 |
|---|---|---|
| `glyphmark.marks` | `[]` | マーク割り当て：項目カタログへのグリフの割り当て一覧。項目にエントリがなければ何もしません。並び順がそのまま優先順位です。 |
| `glyphmark.folderBadges` | `true` | フォルダにも集約したマークを表示します（フォルダには、配下で見つかった最優先のマークが付きます）。 |
| `glyphmark.paletteStyle` | `symbol` | 割り当てフォームで最初に表示するグリフパレットです。単色のシンボル（`symbol`）かカラーの絵文字（`emoji`）かを選びます。切り替わるのは選択パレットだけで、割り当て済みのマークは変わりません。 |

---

<a id="ja-requirements"></a>
### 📋 動作環境

- **VS Code**: `v1.90.0` 以降。
- git 由来の項目はワークスペースの git 履歴を読みます。git のないフォルダでは、時間系の項目はファイルの更新日時で代替します（「注意」を参照）。
- 仮想ワークスペースは未対応です（ローカルの git 履歴とファイル情報を読むため）。制限モードでは、ワークスペース内で git を実行せず、`glyphmark.marks` のワークスペース設定値を採用しません。ユーザー設定のマークと、更新日時・サイズの項目は引き続き動きます。

---

<a id="ja-notes"></a>
### 📝 注意

- バッヂは VS Code の仕様で1〜2文字までです。`[New]` のような単語ではなくグリフなのはそのためで、言葉の意味はツールチップ側に残ります。
- git の統計はリポジトリごとに `git log` を一括で流して集計します。git のないフォルダでは、時間系の項目はファイルの更新日時で代替し（ツールチップに明記）、作者・頻度の項目は一致しません。
- 対象はワークスペースフォルダごとに最大 20,000 ファイルです。

---

<a id="ja-privacy"></a>
### 🔒 データの保存とプライバシー

すべてローカルで完結します。読むのは git 履歴とファイル情報、それに `glyphmark.*` 設定だけです。割り当ては、保存時に選んだユーザー設定／ワークスペース設定に保存されます。トラッキングなし、ネットワークなし、実行時依存ゼロです。

---

<a id="ja-developer-docs"></a>
### 🛠️ 開発者向けドキュメント

- 開発・リリースのルール（コントリビュータと AI エージェント向け）：[AGENTS.md](AGENTS.md)
- ビルドとテスト（バニラ JS、ビルドステップなし）：

```bash
npm run check        # 全 JS の構文チェック
npm test             # ユニットテスト（node --test）
npm run package      # VSIX をビルド（先に版数チェックを実行）
```

---

<a id="ja-license"></a>
### 📄 ライセンス

[MIT License](LICENSE)
