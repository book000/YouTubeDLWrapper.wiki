# Download & Usage

Tips: エラーが発生するときは[トラブルシューティング](https://github.com/book000/YouTubeDLWrapper/wiki/Troubleshooting)を閲覧することをお勧めします。

**ここに表示されているスクリーンショットは古いものもあるかもしれませんが、わざわざ古いものをダウンロードしたりせず最新のものをダウンロードしてください。**

## 1. [Releases](https://github.com/book000/YouTubeDLWrapper/releases) から、最新のYouTubeDLWrapper.exeをダウンロード

![](https://i.imgur.com/6nTy3eT.png)

## 2. デスクトップとかにフォルダを作って、そこにダウンロードしたYouTubeDLWrapper.exeを配置(移動)

![](https://i.imgur.com/u7WYvYg.png)

## 3. [youtube-dl Download Page](https://rg3.github.io/youtube-dl/download.html) から、Windows exeをクリックして最新のyoutube-dl.exeファイルをダウンロード

![](https://i.imgur.com/wz5t9j7.png)

## 4. ダウンロードしたyoutube-dl.exeを先ほどのフォルダに配置(移動)

![](https://i.imgur.com/zGGj5gl.png)

## 5. YouTubeDLWrapper.exeを起動。

**「発行元を確認できませんでした。このソフトウェアを実行しますか？」と聞かれたら、「実行(R)」をクリック**  
**左下の「このファイルを開く前に常に確認する(W)」のチェックを外すことをお勧め。**

![](https://i.imgur.com/xHjWTaK.png)

## 6. ダウンロードしたいYouTubeの動画のURLを用意する

今回は私がアップロードしている動画「[定点観測①](https://www.youtube.com/watch?v=oTs8rFGn7G4)」を使うことにする。  
この動画のURLは「`https://www.youtube.com/watch?v=oTs8rFGn7G4`」なので、これをコピー(ショートカットキー: Ctrl+C)する。

## 7. ウィンドウ上部のテキストボックスに貼り付ける

既に「`https://www.youtube.com/watch?v=`」と書かれているテキストボックスの中身を消して(Ctrl+Aを押したあとにBackspaceキーでOK)、貼り付ける(ショートカットキー: Ctrl+V)。

![](https://i.imgur.com/7XZJlDT.png)

## 8. 貼り付けたら、その隣にある「Add」をクリックする

キュー(ダウンロードするリスト)への追加処理が行われ、成功すると中央部のリストに追加される。  
複数可能なので、必要な動画分6～8を繰り返す

![](https://i.imgur.com/zRGCfFJ.png)

## 9. 中央部右の「Download Start」をクリックする

黒いウィンドウ(コマンドプロンプト)が出現し、ダウンロード処理が開始する。  
**「発行元を確認できませんでした。このソフトウェアを実行しますか？」と聞かれたら、左下の「このファイルを開く前に常に確認する(W)」のチェックを外し、「実行(R)」をクリック**  
(チェックを外さないと、複数動画処理時にいちいちポップアップが出現しうざい)

![](https://i.imgur.com/rqzWc7v.png)
![](https://i.imgur.com/IVrCwZ2.png)

## 10. 処理完了と出たら、YouTubeDLWrapper.exeを置いたフォルダと同じところに「output」というフォルダが出来ているので、その中を確認

黒いウィンドウが閉じ、「処理終了」のポップアップが出たら、OKを押してそのポップアップを閉じ、先ほどYouTubeDLWrapper.exeを置いたフォルダの中に「`output`」というフォルダが出来ているのでそれを開く。

![](https://i.imgur.com/r4eTWve.png)

## 11. 動画がダウンロードされていれば成功

画像のように、「`output`」フォルダ内に動画ファイルがあればダウンロード完了。

![](http://puu.sh/CC2TH/9619e4f039.png)

## 12. 必要に応じて、MediaConverterなどを用いてmp3などに変換。

MediaConverterの使い方の解説は[こちら](https://github.com/book000/MediaConverter/wiki)から。