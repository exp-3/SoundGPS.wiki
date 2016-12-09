# 作業記録
## 2016/12/09
### PWMによる矩形波の出力
#### まとめ
* ラズパイで矩形波が出せるようになったよ!!
* 実際に音を出して録音してみたら変な波形が出てきたよ!!!
* 今後やること・やってほしいこと
  * 矩形波でしか試してないので、そもそも正弦波は正常に録音できるのかを調べる
  * 他の色々なパターンの矩形波(周波数を変えてみる、波形を変えてみる、etc)を試してみる
  * 峯松先生・森川先生・浅見先生辺りに以下のことを聞いてみる
    * 波形にデータを乗せるならどのような波を使うべきか(正弦波、矩形波、三角波、ガウス波形、etc)
    * 矩形波にデータを乗せるにはどうすればよいか(普通は正常に受信できるものなのか、注意点はあるか)
      * また、そのようなことを試みた論文や書籍はあるか
  * 今回得られた変な波形の原因について書籍にあたってみる
  * フーリエ変換やフィルタなどで説明がつくか検討してみる
  * デバイス間で同期して波形を出力する -- 主に三條が進めます

#### 実装したもの
* BCM2836のPWMのserializeモードを用いて矩形波を出力できるようにした
* 矩形波のチップレートは最小で4.7 kHz
  * 多少実装が面倒だが、それ以下の周波数も一応出来はする
* 使い方はCode Summaryを見て
  * 簡単に説明すると、`pwm_set_data(data)`で、dataの各bitに従って、上位bitから順に一定間隔でピンのHigh/Lowを切り替えることができる

#### 実演
##### 手法
* 出力波形は0b0000_0001_0111_1111  1bitあたりの間隔は0.1ms、つまり10kHz相当
  * [生の波形データ](data/20161209/waveform.csv)
  * [画像](data/20161209/waveform.png)
    ![出力波形](data/20161209/waveform.png)
  * ソースコード
```c
#include "rpi.h"

#include <stdio.h>

int main(void) {
  rpi_init();

  // set chip-rate 10kHz
  // this must be larger than 4.7kHz
  pwm_set_frequency(10000);
  // set waveform 0000_0001_0111_1111
  pwm_set_data(0x00017fff);
  // start output
  pwm_start();

  while(1) {
    printf("Hello, World!\r\n");
  }
  return 0;
}
```
* 録音に用いたソースコードは以下の通り
```c
#include <stdlib.h>
#include <stdio.h>

#define N 120000

int main(int ARGC, char *ARGV[]) {
  // recプログラムの起動
  FILE *rec;
  char cmd[] = "rec -t raw -b 8 -c 1 -e s -r 44100 -";
  if((rec = popen(cmd, "r")) == NULL) {
    perror("rec");
  }

  int n = 0;
  char buf[N];

  // 3秒間ほど録音
  while(1) {
    n += fread(buf + n, sizeof(char), N - n, rec);
    if(n >= N) {
      break;
    }
  }

  // ファイルに書き出し
  FILE *fp;
  if ((fp = fopen(ARGV[1], "w")) == NULL) {
    perror("fopen");
    exit(1);
  }

  for(int i = 0; i < N; i++) {
    fprintf(fp, "%d %d\n", i, buf[i]);
  }

  fclose(fp);
  pclose(rec);

  return 0;
}
```

##### 結果
* よくわからない波形になった。辛い...
  * 一応周期はあってるっぽい
  * ので、最悪周波数変調はできる...?
  * まあ、本当に最悪の場合は振幅変調でごまかせるっしょ(楽観
  * [生の波形データ](data/20161209/log.txt)
    * 第一列はサンプリングしたデータのインデックス番号
    * 第二列はその振幅(符号付き8bit出力)
  * [画像](data/20161209/log.png)
    ![録音した波形](data/20161209/log.png)

##### 考察
* そもそもスピーカに入力した電圧とか今回プログラムでサンプリングした値とかが実際のなんの物理量を表してるのか分かってない
  * 膜の変位を表してるのかな それとも録音した波形の方はパワーだったりするのかな
* 今回スピーカーから出力した音にBPF(スピーカとマイクの周波数特性)をかけたらこの結果みたいな波形にならないかな
  * 音屋さん分析しちくり~