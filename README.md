# IgbDataGrid – セルにボタンを表示する

IgbDataGrid のセルに、ボタンを表示するサンプルです。
`IgbTemplateColumn` の `Template` にボタンを置くと、その列のセルにボタンを表示できます。ボタンのクリックでは、テンプレートの `context.RowItem` から行のデータを取得できます。

詳しい解説は、KB 記事「[IgbDataGrid – セルにボタンを表示する](https://kb.jp.infragistics.com/?p=8708)」を参照してください。

## ポイント

- [Index.razor](BlazorApp/Pages/Index.razor): `IgbTemplateColumn` の `Template` に `button` を置き、クリックで `TestClick` を呼びます。`context.RowItem` から、クリックされた行のデータ (`SaleInfo`) を取り出して渡しています。

## 実行方法

Visual Studio でソリューション `BlazorApp.sln` を開いて実行してください。
ターゲットフレームワークは net6.0 で、NuGet パッケージ `IgniteUI.Blazor` 21.2.73 を使います。`IgbDataGrid` は非推奨のコントロールのため、記事の作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
