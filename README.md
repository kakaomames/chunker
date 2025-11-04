# Chunker

**Minecraftの世界をJava EditionとBedrock Editionの間で変換する**

Chunkerは、JavaとBedrock Minecraftの世界を変換できるJavaアプリケーションです。世界を変換するためのシンプルなインターフェースを提供し、ゲームの異なるバージョン間で世界をアップグレードおよびダウングレードすることができます。

サポートされているフォーマット:

- Bedrock
    - 1.12.0
    - 1.13.0
    - 1.14.0 - 1.14.60
    - 1.16.0 - 1.16.220
    - 1.17.0 - 1.17.40
    - 1.18.0 - 1.18.30
    - 1.19.0 - 1.19.80
    - 1.20.0 - 1.20.80
    - 1.21.0 - 1.21.120
- Java
    - 1.8.8
    - 1.9.0 - 1.9.3
    - 1.10.0 - 1.10.2
    - 1.11.0 - 1.11.2
    - 1.12.0 - 1.12.2
    - 1.13.0 - 1.13.2
    - 1.14.0 - 1.14.4
    - 1.15.0 - 1.15.2
    - 1.16.0 - 1.16.5
    - 1.17.0 - 1.17.1
    - 1.18.0 - 1.18.2
    - 1.19.0 - 1.19.4
    - 1.20.0 - 1.20.6
    - 1.21.0 - 1.21.10

**マイクロソフト クリエイター ドキュメント:**
https://learn.microsoft.com/en-us/minecraft/creator/documents/chunkeroverview?view=minecraft-bedrock-stable

アプリの使用
--------

Chunkerのビルド済みコピーは[リリースセクション]（https://github.com/HiveGamesOSS/Chunker/releases）にあります。それ以外の場合は、自分でチャンカーを構築する方法については、構築セクションを参照してください。

オペレーティングシステムに応じて適切なバージョンのアプリケーションをダウンロードすると、Chunkerの電子ベースのフロントエンドを実行できるようになります。

Chunkerのデフォルトは、使用可能なメモリの最大75%です。Chunkerを起動するときに量を指定することで、これをカスタマイズできます。`Chunker.exe -Xmx8G`は8ギガバイトです。

Chunkerは`-Xmx`と`-Xms`をバッキングJVMに転送します。他のオプションを提供したい場合は、`--java-options="..."を使用してください。`。

CLIの使用
--------

**要件**

- Java 17以上

Chunkerのビルド済みコピーは[リリースセクション]（https://github.com/HiveGamesOSS/Chunker/releases）にあります。それ以外の場合は、自分でチャンカーを構築する方法については、構築セクションを参照してください。

Chunkerは、コマンドラインアプリケーションまたはUIとして実行できます。Chunkerをコマンドラインアプリケーションとして使用するには、次のように実行します。:

`java -jar chunker-cli-VERSION.jar -i "my_world" -f BEDROCK_1_20_80 -o output`

次のパラメータは必須です:

- `-i` / `--inputDirectory` - 入力ディレクトリとして使用する必要があるアプリケーションに対するパス。
- `-o` / `--outputDirectory` - 出力ディレクトリとして使用する必要があるアプリケーションに対するパス。
- `-f` / `--outputFormat` - 世界を形式に変換する出力形式は: `EDITION_X_Y_Z`,
  e.g. `JAVA_1_20_5`, `JAVA_1_20`, `BEDROCK_1_19_30`.

さらに、以下のパラメータがサポートされています:

- `-m` / `--blockMappings` - ブロックマッピングを含むjsonファイルまたはjsonオブジェクトへのパス。
- `-s` / `--worldSettings` - Jsonファイルまたはワールド設定を含むjsonオブジェクトへのパス。
- `-p` / `--pruning` - Jsonファイルまたは剪定設定を含むjsonオブジェクトへのパス。
- `-c` / `--converterSettings` - コンバーター設定を含むjsonファイルまたはjsonオブジェクトへのパス。
- `-d` / `--dimensionMappings` - 次元マッピングを含むjsonファイルまたはjsonオブジェクトへのパス。
- `-k` / `--keepOriginalNBT` - NBTは、Chunkerによって処理された入力から出力にコピーする必要があることを示します。
  これは、出力形式が入力と同じで、最適な結果を得るには、変換前に入力世界を出力フォルダにコピーする必要があります。

`https://chunker.app`のWebインターフェイスを使用して、[詳細設定]を介して、あなたの世界の設定をエクスポートできます。

設定->コンバーター設定タブ、CLIは入力ディレクトリからの設定のプリロードもサポートしています。

間違った入力を提供することで、Chunkerに利用可能なフォーマットを一覧表示させることもできます。

例: `java -jar chunker-VERSION.jar -f ?`.

Building
--------

**要件**

- Git
- Java 17 or higher
- Gradle (Optional)

**メモ:** Chunkerは`app`と`cli`に分かれており、appはアプリケーションとcliに電子フロントエンドを提供します

は、変換/統合変換に使用できる純粋なJavaアプリケーションです。

**Steps**

1.`git clone git://github.com/HiveGamesOSS/Chunker.git` でこのリポジトリをクローンします。

2.`./gradlew build`でプロジェクトを構築します。

3.`build/libs/`からバイナリを取得します（CLI jar、ネイティブCLI実行可能ファイル、または電子フロントエンドとして）。

Chunkerは、Java LevelDB実装の独自のフォーク、https://github.com/HiveGamesOSS/leveldb-mcpe-java/も使用しています。

試練となる
--------

Chunkerは、データを検証するために可能な限り自動テストを試みます。この例として、ブロック識別子がBedrockとJavaのパレットに対して検証されます。これにより、ビルドプロセスで誤ったマッピングの問題を特定できます。`-x test` を `./gradlew build` コマンドに追加することで、ビルドプロセスのテストをスキップできます。

一部のテストは、「LongRunning」タグが付いたデフォルトのテストスイートから除外されています。これは、完全に完了するまでに数分かかる可能性があるためです。


現在サポートされていない機能
--------
Chunker を使用すると、次の機能が変換されません (または変換が制限されています):

- エンティティ（絵画/アイテムフレームを除く）。
- 構造データ（例：村/要塞）。

ライセンスと法律
--------

このプロジェクトはMITのライセンスを取得しており、詳細は[LICENSE]（LICENSE）で確認できます。

このプロジェクトはHive Gamesによって維持されています。このプロジェクトはMojang Studiosから資金援助を受けています。Mojang Studiosとその親会社であるMicrosoftは、このプロジェクトの内容について一切の責任を負いません。

採用中です！
--------

Chunker、「The Hive」Minecraftのフィーチャーサーバーなどを維持する会社であるHive Gamesに参加してください！[採用ページをチェックしてください。](https://jobs.playhive.com/software-engineer-java-186860/)
