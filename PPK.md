## Script Data
Script DataはLevelごとにProperty Editorで編集できます。

### Keys


| Key        | Default Value           | 概要  |
| ------------- |:-------------:| -----:|
| Debug      | false | 現在はゲームーオーバーになるかどうか。   trueの時はゲームオーバーにならない |
| Distance      | 0 | 移動距離。UIと連動している。  ステージ1は0、ステージ2は250、  ステージ3は500、ステージ4は750に初期値を設定している |
| HeightGameOver | -5 | PPKのZ座標がこの値より小さいとゲームオーバーなる。|
| HP |  3 | PPKのHP。0になるとゲームオーバー  |
| MaxRollCount | 1 | ボタンを押し続けた時に、rollが出来る最大の回数。0を指定して場合でも1回はrollする。 |
| RollSpeed | 5 | rollをした時の移動スピード |
| RunSpeed | 4.8 | runをした時の移動スピード |
| UnrivaledTime | 1 | 無敵になる時間。ダメージを食らうと指定した時間、無敵になりダメージを受けなくなる |