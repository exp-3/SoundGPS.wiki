# はじめに
## 環境構築
### ARM用のToolchainをいれる
[GNU ARM Embedded Toolchain](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads)を適当な場所にダウンロード。これは、コンパイラやリンカなど、arm用のソフトウェア開発で必要となるツールをセットにしたものなので、これを展開。

### コンパイラへのパスを通す
展開したら、そのディレクトリの中のbinディレクトリにパスを通す。Macではどうするべきなのか分からないが、linuxでは.zshrcなどに以下のように記述する。
```sh
### in .zshrc
export PATH=/落としてきたtoolchainのディレクトリまでのパス/bin:$PATH
```

### ライブラリのシンボリックリンクを張る
/toolchainのディレクトリ/lib/gcc/arm-none-eabi/5.4.1のシンボリックリンクをSoundGPS/rpi/lib/arm/lib/gccに張る。
次に、/toolchainのディレクトリ/arm-none-eabi/libのシンボリックリンクをSoundGPS/rpi/lib/arm/lib/newlibに張る。
また、/toolchainのディレクトリ/arm-none-eabi/includeのシンボリックリンクをSoundGPS/rpi/lib/arm/include/newlibに張る。
```sh
$ ln -s /toolchainのディレクトリ/lib/gcc/arm-none-eabi/5.4.1 SoundGPS/rpi/lib/arm/lib/gcc
$ ln -s /toolchainのディレクトリ/arm-none-eabi/lib SoundGPS/rpi/lib/arm/lib/newlib
$ ln -s /toolchainのディレクトリ/arm-none-eabi/include SoundGPS/rpi/lib/arm/include/newlib
```

### makeが通るか確認
```sh
$ make // SoundGPS/rpiディレクトリ内で
```
もしmakeが通らなかったら言ってください。

----
## Hello, World!
### main関数
main関数として以下のプログラムを用意する。
```c
#include "rpi.h"

#include <stdio.h>

int main(void) {
  rpi_init();

  while(1) {
    printf("Hello, World!\n");
  }

  return 0;
}
```

### make
```sh
$ make
```

### プログラムの書き込み
1. SDカードをPCで開き、bootパーティション内のkernel.imgを削除する。
1. makeして出来上がったkernel.imgをbootパーティションに書き込む。
1. SDカードをPCから抜いて、Raspberry Piに差し込む。
![kernel.imgを変更する例](images/getting_started/SD_card.png)

尚、ここで横着して、kernel.imgを削除せずに上書きして済まそうとすると、何故かSDカードが認識されなくなるので注意。

###通信をする前に，

Macの場合，serial通信用のケーブルに使われているマイコンのデバイスが無いことがある．

ケーブルの型番をgoogleで検索して，使われているチップを調べて，そのチップのデバイスをググってinstallする．

### 通信してみる

以下のようにケーブルをピンに接続する。
![ピンとケーブルの色対応](images/getting_started/pin_assign.JPG)

screenコマンドによりシリアル通信ができる。
以下のサイトが参考になるかも
* [Mac の screen コマンドでシリアル通信](http://qiita.com/hideyuki/items/9258f33180d98ad0cb1e)
* [screenコマンド一覧](http://www.limy.org/program/screen.html)

(他にもminicom, TeraTerm, SmartCOMなど、シリアル通信のためのソフトウェアは色々あるので、試してみると良いかも。僕はscreenを使うとterminalがバグるのでminicomを使ってます。また、とある友人はSmartCOMをめっちゃ推してました。)

以下のコマンドを実行
```sh
$ sudo screen デバイス名 115200
```
デバイス名は環境によって異なるが、例えば僕のUbuntu環境下では以下のようになる。
```sh
$ sudo screen /dev/ttyUSB0 115200
```
これで、
```sh
Hello, World!
Hello, World!
...
```
と出力されれば成功。
