---
name: unity-cli-setup
description: unity-cli（akiojin/unity-cli）をカレントの Unity プロジェクトに導入する手順。/unity-cli-setup で呼び出すと、CLI 本体のインストール、Unity 側 bridge の導入、Editor との接続確認、プロジェクト用スキルの配置までを行う。
disable-model-invocation: true
argument-hint: "[--with-skills]"
---

# unity-cli 導入手順

導入先は**カレントディレクトリ（Unity プロジェクトのルート）**です。
`unity-cli` は Claude Code から Unity Editor を TCP 経由で操作する Rust 製 CLI です
（[akiojin/unity-cli](https://github.com/akiojin/unity-cli)、MIT）。
公式の Unity CLI（docs.unity.com）とは別物なので混同しません。

引数: $ARGUMENTS

パスは絶対パスを決め打ちせず、環境から解決します。手順を勝手に別の方法へ切り替えません。

## 手順0: 前提の確認

1. カレントディレクトリに `ProjectSettings/ProjectVersion.txt` と `Packages/manifest.json` があること。
   - ない場合は Unity プロジェクトがまだないので、ユーザーに確認してから作成する。
     `-createProject` は**空のフォルダにしか作れない**ため、既存リポジトリに入れるときは一時フォルダに作成し、
     `Assets/` `Packages/` `ProjectSettings/` だけをルートへ移す（`Library/` は移さず Unity に再生成させる）。
     ```powershell
     $ver = "<使う Unity のバージョン>"   # Unity Hub の Installs で確認する
     $unity = Join-Path $env:ProgramFiles "Unity\Hub\Editor\$ver\Editor\Unity.exe"
     & $unity -batchmode -quit -createProject "<一時フォルダ>\NewProject" -logFile "<一時フォルダ>\create.log"
     ```
2. Unity は 2022.3 以降が必要。`ProjectVersion.txt` の `m_EditorVersion` を確認し、
   プロジェクトのバージョンを勝手に変えない。
3. `git status` で未コミットの変更を確認する。手順2で `Packages/manifest.json` と
   `ProjectSettings/ProjectSettings.asset` が書き換わるため、変更があればユーザーに伝える。

## 手順1: CLI 本体のインストール

```powershell
unity-cli --version
```

バージョンが返ればインストール済みなので手順2へ進みます。失敗する場合のみ公式インストーラーを使います。

- Windows（PowerShell）:
  ```powershell
  irm https://raw.githubusercontent.com/akiojin/unity-cli/main/scripts/install.ps1 | iex
  ```
- macOS / Linux:
  ```bash
  curl -fsSL https://raw.githubusercontent.com/akiojin/unity-cli/main/scripts/install.sh | sh
  ```

インストーラーは GitHub Releases のバイナリを `~/.unity/tools/unity-cli/<rid>/` に置き、
`SHA256SUMS` で検証してからインストールします（不一致なら中止）。Windows ではユーザーの PATH に
そのフォルダを追加するため、**新しいシェルを開いてから** `unity-cli --version` を確認します。

注意:
- ユーザー PATH を書き換えるため、Claude Code の自動モードでは権限判定で止められることがあります。
  その場合はユーザーに `! irm https://raw.githubusercontent.com/akiojin/unity-cli/main/scripts/install.ps1 | iex`
  をプロンプトで実行してもらいます。
- バージョンを固定したいときは `UNITY_CLI_VERSION=v0.x.y`、自動更新を止めるときは `UNITY_CLI_NO_AUTO_UPDATE=1`。
  これらが設定されていたら勝手に更新しません。
- GitHub からの `git clone` は Windows のパス長制限でチェックアウトが途中で止まることがあります。
  ソースが必要な場合は `git archive HEAD <パス> | tar -x` で必要な部分だけ取り出します。

## 手順2: Unity 側 bridge の導入と接続

実行前に、次のファイルが書き換わることをユーザーに伝えて了承を得ます。

- `Packages/manifest.json`: OpenUPM の scoped registry と `com.akiojin.unity-cli-bridge`（CLI と同じバージョン）を追加
- `ProjectSettings/ProjectSettings.asset`: 旧 Input Manager だけのプロジェクトでは `activeInputHandler` を Both に変更

Editor でこのプロジェクトを開いている場合は先に閉じてから実行します。

```powershell
unity-cli --output json setup --launch-editor
```

- JSON の `ok` が `false` なら `editor.hint` に従う。初回のインポートは数分かかるので、もう一度 `setup` を実行して待つ。
- Editor を複数起動している場合は、使っていないポートを選び、以降のすべてのコマンドに同じ `--port` を付ける。

## 手順3: 検証

すべて確認してから完了を報告します。

1. `unity-cli --version` が PATH から動く。
2. `unity-cli --output json bridge status` で `versionCheck.status` が `match`。
   - `mismatch` で source が registry なら、ユーザーに伝えてから `unity-cli bridge upgrade`。
   - source が Git URL・ローカルパス・埋め込みなら書き換えず、両方のバージョンを報告する。
3. `unity-cli system ping` が成功し、`versionCheck.status` が `match`。
4. `unity-cli --output json raw get_compilation_state --json '{}'` の `errorCount` が 0。
5. `Packages/packages-lock.json` で `com.akiojin.unity-cli-bridge` と `com.unity.inputsystem` が解決されている。

失敗したら `unity-cli doctor --output json` を実行し、診断コードと hint を報告してから再試行します。

## 手順4: スキルの配置（`--with-skills` 指定時、または必要なとき）

公式スキルは Claude Code プラグインとして配布されています。

```
/plugin marketplace add akiojin/unity-cli
```

プラグインを使わずプロジェクト単位で入れる場合は、リポジトリの
`.claude-plugin/plugins/unity-cli/skills/<スキル名>/` を `.claude/skills/` へコピーし、
ライセンス（`LICENSE`、MIT）を `.claude/licenses/unity-cli.LICENSE` として添えます。
使うものだけを選びます。一般的な 2D/UI 中心のゲームで使う組み合わせの例:

| 用途 | スキル |
| - | - |
| 基本・接続 | unity-cli-usage, unity-project-bootstrap, unity-package-management, unity-editor-tools |
| C# | unity-csharp-edit, unity-csharp-navigate, unity-csharp-reference |
| シーン・オブジェクト | unity-scene-create, unity-scene-inspect, unity-gameobject-edit, unity-prefab-workflow, unity-asset-management |
| テスト・入力・UI | unity-playmode-testing, unity-input-system, unity-ui-automation, unity-ui-toolkit-build |
| 開発ループ | unity-development-loop |

Addressables・Localization・VFX Graph・URP・Tilemap などは、使うと決まったときに追加します。

## 完了後

- テストは `unity-cli raw run_tests --json '{"testMode":"EditMode"}'` で開始し、
  `unity-cli raw get_test_status --json '{}'` を `status` が `completed` になるまで確認する。
  `run_tests` が受け付けられただけでは合格ではない（最終呼び出しの exit 8 は失敗あり）。
- シーン・Prefab・アセットの YAML は直接編集せず、unity-cli で操作する。
- 1つの Unity Editor を同時に複数の担当で操作しない。
- 新しいスキルは次回セッションから有効です。
