# XamRichTextEditor でフォントを変更する

XamRichTextEditor で、ドキュメント全体の既定のフォントを変更するサンプルです。
システムにインストールされたフォントを `ListBox` に一覧表示し、選択されたフォントを `DocumentSettings.DefaultCharacterSettings` の `FontSettings` (`Ascii` と `EastAsia`) に設定します。

詳しい解説は、KB 記事「[XamRichTextEditor でフォントを変更する](https://kb.jp.infragistics.com/?p=6066)」を参照してください。

## ポイント

- [MainWindow.xaml.cs](XamRichTextEditor_ChangeFonts/MainWindow.xaml.cs): `FontList_SelectionChanged` で、選択したフォント名から `CharacterSettings` を作り、ドキュメントの `RootNode.Settings` に設定しています。コンストラクターで、サンプルの段落も追加しています。
- [MainWindow.xaml](XamRichTextEditor_ChangeFonts/MainWindow.xaml): フォント一覧の `ListBox` と `XamRichTextEditor` です。

## 実行方法

Visual Studio でソリューション `XamRichTextEditor_ChangeFonts.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework v4.8 で、Infragistics WPF 20.2 のアセンブリを参照します。これらのアセンブリは NuGet ではなく、Infragistics 製品のインストールによる参照です。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
