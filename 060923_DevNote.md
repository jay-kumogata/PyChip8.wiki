## PyChip8開発記

### 2006-09-23

Perlも時代遅れなので，新しいスクリプト言語でも勉強しようかなと思いました．
Pythonか，Rubyかと思ったのですが，PythonがLispに似ているという話を聞いて，断然Pythonをおぼえる気になりました．
Lispは，ずっと昔，言語処理系を作るのに使っていたので，結構愛着ありなのです．

ということで，Pythonのチュートリアル（日本語）を読みました．
暇なときにぱらぱら見るだけで，すぐに理解できました．やっぱり，こういうの得意かもしれません．

それから，言語仕様も大体理解できたので，何か作ってみようと思いました．

- UPnPスタック
- JavaVM

などの候補も出たのですが，Chip-8エミュレータ（InfoChip8）を移植してみることにしました．
言語的に，変数に型がなかったり，いろいろと心配なことがありましたが，だめでも，課題抽出ってことで，やってみましょう．

このシリーズでは，その模様を随時報告します．
Pythonでエミュレータを作るのは，世界初かもしれません．

### 2006-09-24

準備

プログラミングには，Meadow（emacsのこと）を利用しています．
python-modeが使えないので，この[サイト](http://sourceforge.net/project/showfiles.php?group_id=86916&package_id=90384&release_id=375396)から，ダウンロード，インストール（c:\Meadow\site-lisp等）します．

そして，.emacsに以下を追加します．

	(autoload 'python-mode "python-mode" nil t)
	(add-to-list 'auto-mode-alist '("\\.py\\'" . python-mode))
	(add-hook 'python-mode-hook
	          '(lambda()
	             (require 'pycomplete)
	             (setq indent-tabs-mode nil)))


進捗

CPU部から移植を開始しました．以下をコーディングしました．

- CPU.py
  - CPU_Init()：初期化
  - CPU_Fin()：終了化
  - CPU_Step()：N命令を実行するメソッド
    - 1NNN命令
    - 2NNN命令

参考

以下は，「[P/ECE研究室](http://www.piece-me.org/chip8-20040328.txt)」より引用しました．

	1NNN	アドレスNNNへ分岐します．
	2NNN	アドレスNNNに配置されたCHIP-8サブルーチンを呼び出します．
		サブルーチン呼び出しは，16階層まで入れ子にできます．

### 2006-09-29

進捗

平日の暇なときに，作業を実施しました．CPU部から移植を再開しました．以下をコーディングしました．

- CPU.py
  - CPU_Step()：N命令を実行するメソッド
    - 3XKK命令
    - 4XKK命令
    - 5XY0命令
    - 6XKK命令
    - 7XKK命令

参考

以下は，「[P/ECE研究室](http://www.piece-me.org/chip8-20040328.txt)」より引用しました．

	3XKK	VXレジスタの値が即値KKに等しければ，直後の命令の実行をスキップします．
	4XKK	VXレジスタの値が即値KKに等しくなければ，直後の命令の実行をスキップします．
	5XY0	VXレジスタとVYレジスタの値が等しければ，直後の命令の実行をスキップします．
	6XKK	VXレジスタに即値KKを代入します．
	7XKK	VXレジスタに即値KKを加算します．
		(訳注:キャリー検出なしです．VFレジスタは変化しません．)

### 2006-10-02

進捗

CPU部から移植を再開しました．以下をコーディングしました．

- CPU.py
  - CPU_Step()：N命令を実行するメソッド
    - 8XY0命令
    - 8XY1命令
    - 8XY2命令
    - 8XY3命令
    - 8XY4命令
    - 8XY5命令
    - 8XY6命令
    - 8XY7命令
    - 8XYE命令

参考

以下は，「[P/ECE研究室](http://www.piece-me.org/chip8-20040328.txt)」より引用しました．

	8XY0	VXレジスタにVYレジスタの値を代入します．
	8XY1	VXレジスタとVYレジスタの論理和を求め，VXレジスタに格納します．
	8XY2	VXレジスタとVYレジスタの論理積を求め，VXレジスタに格納します．
	8XY3	VXレジスタとVYレジスタの排他論理和を求め，VXレジスタに格納します．(*)

### 2006-10-07

進捗

CPU部から移植を再開しました．以下をコーディングしました．

- CPU.py
  - CPU_Step()：N命令を実行するメソッド
    - 9XY0命令
    - ANNN命令
    - BNNN命令
    - CXKK命令
    - FX1E命令
    - FX33命令
    - FX55命令
    - FX65命令
  - CPU_Read()，CPU_ReadW()：メモリへの読込み
  - CPU_Write()：メモリへの書込み
- System.py : ファイルI/O，グラフィック，サウンド
  - LoadRom()：ROMイメージをRAMへ格納 

### 2006-10-14

進捗

それぞれのクラス（CPU，PPU，等）を統合するクラスSystemを修正しました．
PPUクラスを新規にコーディング開始しました．
CPUクラスは，一部追加しました．

- PPU.py
  - PPU_Init()：初期化処理
  - PPU_Fin()：終了処理
- CPU.py
  - CPU_Step()：N命令を実行するメソッド
    - FX29命令

今後の作業

グラフィックス系をTkinterで実装することを意識しつつ，PPUクラスの処理を実施します．

### 2006-10-15

進捗

PPUクラスを修正開始しました．

- PPU.py
  - PPU_Erase()：画面消去
  - PPU_Draw()：スプライトを表示
  - PPU_*Pixel()：ピクセル表示，等

### 2006-10-21

スクリーンショット

<img src="http://infones.up.seesaa.net/pychip8_061021_1.PNG" width="320px"/>

tkinterによるグラフィック描画が未完成のため，暫定でVRAMの中身をアスキーアートで表示する処理を作成しました．
Pongを実行して，20クロック目のスクリーンショットです．
Pythonでも，効率が悪いというだけで，エミュレータが書けないというわけじゃないみたいです．

進捗

PPUクラス，CPUクラスを修正しました．

- PPU.py
  - PPU_Dump()：画面ダンプ
- CPU.py
  - CPU_Step()：N命令を実行するメソッド
  - CPU_Read()，CPU_ReadW()：メモリへの読込み
  - CPU_Write()：メモリへの書込み

### 2006-10-24

概要

IOクラスに，Delayタイマ，Soundタイマを実装しました．
それにあわせて，Delayタイマ，Soundタイマ関連の命令を実装しました．
pongの30クロックまで，動作を確認しました．

進捗

IOクラスを新規作成しました．CPUクラスを修正しました．

IO.py
  - IO_Init()：初期化処理
  - IO_Fin()：終了処理

CPU.py
  - CPU_Step()：N命令を実行するメソッド

### 2006-10-29

スクリーンショット

<img src="http://infones.up.seesaa.net/pychip8_061029_1.PNG" width="320px"/>

前回のスクリーンショットと同じに見えますが、ボールが移動しているのが見えます．
Pongの400クロック目ぐらいのショットです．
もしかして、ポンについて知らない人がいるかもしれないので、以下、参照です．

- [ポン（ゲーム） wikipedia](http://ja.wikipedia.org/wiki/%E3%83%9D%E3%83%B3_(%E3%82%B2%E3%83%BC%E3%83%A0))

進捗

- System.py
  - Init()
    - 暫定で記述しているDelayタイマとCPUとのタイミング修正
- CPU.py
  - CPU_Step()：N命令を実行するメソッド
    - キーを押している/押していない時の分岐命令を追加

余談

これが終わったら，Javaで作っていたUPnPスタックを，Pythonに移植しようかな．
それから，昨日，OSC2006を見学しました．

以上