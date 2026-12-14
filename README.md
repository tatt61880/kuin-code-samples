# kuin-code-samples

Kuinで書いたプログラムとライブラリの使用例です。「ソース」欄から `main` または `Main` 関数のあるファイルを開けます。

## make でビルドできるサンプル

| サンプル | ソース | 入力・操作 |
| --- | --- | --- |
| BMP画像の色分解 | [bmp_sample.kn](bmp/bmp_sample.kn) | 第1引数にBMPファイルを指定します。省略時は [image.bmp](bmp/image.bmp) を使います。 |
| 円周率 | [pi.kn](pi/pi.kn) | 計算結果を標準出力に表示します。 |
| QRコード | [qr_sample.kn](qrcode/qr_sample.kn) | 固定の文字列と第1引数のファイルをそれぞれQRコードにします。引数を省略すると [data2.txt](qrcode/data2.txt) を使います。 |
| 立体QRコード | [qr_sample3d.kn](qrcode/qr_sample3d.kn) | X・Y・Zの3つのQRコードから立体を作ります。 |
| SHA-1 | [sha1_sample.kn](sha1/sha1_sample.kn) | 第1引数にハッシュ値を調べたいファイルを指定します。 |
| 将棋盤 | [shogi.kn](shogi/shogi.kn) | 左クリックで駒を選択・移動し、右クリックで裏返します。 |
| テトリス | [tetris.kn](tetris/tetris.kn) | 左右キーで移動、上キーで回転、下キーで落下します。 |
| 15パズル | [the15puzzle.kn](the15puzzle/the15puzzle.kn) | 矢印キーで操作します。 |

### ビルドと実行

`kuincl.exe` と `make` を使います。各サンプルのフォルダで `make` を実行すると、ソースと同名の実行ファイルができます。

**`bmp` では `make` で画像の変換まで実行します。** 出力先は入力ファイル名にかかわらず `image_r.bmp`、`image_g.bmp`、`image_b.bmp` です。同名のファイルがあれば上書きします。

`qrcode` では `make` で通常版、`make 3d` で立体版をビルドします。
SHA-1のテスト用の [sha1_test.kn](sha1/sha1_test.kn) は `make` の対象外です。

## 旧版のKuin向けのサンプル

以下のサンプルには makefile がありません。使用するKuinのバージョンは作品によって異なります。

| サンプル | ソース | 入力・操作 |
| --- | --- | --- |
| [3Dカメラ](camera/) | [sample.kn](camera/sample.kn) | 十字キーで視点の向きを変え、R・Lで前後に移動します。 |
| ClickTyping | [click_typing.kn](clicktyping/click_typing.kn) | 画面のキーボードをクリックして文字を入力します。 |
| クロッシング問題 | [crossing.kn](crossing/crossing.kn) | [crossing.txt](crossing/crossing.txt) を読み、交差点の数と実行時間を [answer.txt](crossing/answer.txt) に書き込みます。 |
| [セーブデータの読み書き](ini/) | [IniSample.kn](ini/IniSample.kn) | キャラクターのレベルや強さを `IniTest_data1.knd` に保存します。 |
| [ライフゲーム](lifegame/) | [lifegame.kn](lifegame/lifegame.kn) | マウスで初期配置を作り、スペースキーで再生・一時停止します。 |
| ライフゲーム（画像入力） | [lifegame.kn](lifegame2/lifegame.kn) | 第1引数にBMPファイルを指定します。省略時は [input.bmp](lifegame2/input.bmp) を使います。 |
| [マインスイーパ](minesweeper/) | [Minesweeper.kn](minesweeper/Minesweeper.kn) | 左クリックでマスを開き、右クリックで旗を立てたり外したりします。 |
| リバーシ | [reversi.kn](reversi/reversi.kn) | 左クリックで石を置きます。 |

**クロッシング問題を実行すると、同梱の `answer.txt` が上書きされます。** 当時の解説を残す場合は、実行前に別名で保存してください。
