# kuin_ini

[Ini.kn](Ini.kn) の `CIni` クラスを使うと、複数の文字列や整数を1つのセーブデータにまとめられます。Kuin 1.01用です。

## 保存形式

一般的なINIファイルとは形式が異なります。1行に1件ずつ、`セクション名@キー名=値` の形で記録します。

```text
あなた@レベル=3
ライバル@レベル=4
```

[IniSample.kn](IniSample.kn) では、キャラクター名をセクション名にして、レベルや強さなどを `IniTest_data1.knd` に保存します。

## CIniのメソッド

`Init` でファイル名を指定します。`GetStr` と `GetInt` は、指定したセクションとキーの組み合わせが見つからないときに第3引数の値を返します。

```text
func Init(filename_: []char): @CIni

func SetStr(sections_: []char, key_: []char, value_: []char): bool
func GetStr(sections_: []char, key_: []char, default_: []char): []char

func SetInt(sections_: []char, key_: []char, value_: int): bool
func GetInt(sections_: []char, key_: []char, default_: int): int
```

作者の環境では、`.knd` ファイルは次のフォルダに保存されました。

```text
C:\Users\%USERNAME%\AppData\Roaming\MUP26ZR2TCP6KRT48EPSU6ZWBZKHJSMC
```

## 更新履歴

| バージョン | 日付 | 変更内容 |
| --- | --- | --- |
| v0.60 | 2014-02-16 | Kuin 1.01に対応 |
| v0.50 | 2013-10-19 | Kuin 1.00でコンパイルできるように修正 |
| v0.02 | 2013-05-04 | クラス名の先頭にCを追加し、動作に必要な最小限のStdフォルダを同梱 |
| v0.01 | 2013-04-28 | 初公開 |

作者はTatt（[X](https://twitter.com/tatt61880) · [GitHub](https://github.com/tatt61880)）です。
