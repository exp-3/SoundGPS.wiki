# コードの概要
## lib
主な機能をここで説明する。残りはおまじない。

説明でピン番号が時々出てくるけど、その時はこれを参照してください
* [ラズパイ2Bのピンアサイン](https://www.raspberrypi.org/documentation/usage/gpio-plus-and-raspi2/)
![rpi2b_pin_assign](https://www.raspberrypi.org/documentation/usage/gpio-plus-and-raspi2/images/gpio-numbers-pi2.png)
### gpio
general purpose I/O。ピンの入力/出力を設定し、また、出力電圧を設定したり、入力電圧を読んだりする。
```c
void example(void) {
  // ピン13をpullup&入力に設定する
  gpio_set_pin_mode(13, GPIO_INPUT_PULLUP);
  gpio_set_pin_mode(13, GPIO_INPUT);

  // ピン13の入力電圧を読む
  // 3.3vが入力されていれば1が、0vが入力されていれば0が返される
  int value = gpio_read(13);

  // ピン47(緑色のLEDに繋がっている)を出力に設定する
  gpio_set_pin_mode(47, GPIO_OUTPUT);

  // ピン47に3.3vを入力する
  gpio_write(47, 1);
}
```

### serial
uartを用いたシリアル通信を司る。
```c
void example(void) {
  // 言わずと知れたprintf
  printf("Hello, World\r\n");

  // printfの内部ではuart0_putc(int c)が呼ばれている
  uart0_putc('a');

  // printfがあれば正直必要ないが、char型のバッファとサイズを指定して
  // 送信することもできる
  char buf[] = "hoge\r\n";
  serial_write(buf, 7); // bufの最後に終端文字'\0'が入り、サイズが6+1となることを忘れずに!

  // 実は文字を読み込むこともできる
  // しかし、現在は文字を受信するまでループする頭の悪い実装なので、非常に遅い。
  // できれば使わないで欲しい
  int c = uart0_getc();
}
```

### timer
現在の時刻を取得、また、タイマー割り込みを設定できる。
```c
void hoge(void) {
  printf("hoge\r\n");
}

void example(void) {
  // 現在の時刻の取得
  // 現在の素のカウンターの値を取得する
  long long int t = syst_get_time();

  // ラズパイが起動してから現在までの経過時間をミリ秒単位で取得する
  t = syst_mills();
  // 経過時間をマイクロ秒単位で取得する
  t = syst_micros();


  // タイマー割り込み
  // タイマー割り込みの周期を10000usに設定
  timer_set_period(10000);

  // タイマー割り込みハンドラとしてhogeを設定し、割り込み有効化
  // 以後、10000us毎にhoge関数が呼び出される
  timer_attach_interrupt(hoge);
}
```

### pwm
本来のpwmとは用法が異なるが、BCM2836にはpwmの機能にserializeというものがある。
これは、データをセットすると、そのデータのbit列に従って、上位bitから順に、一定間隔で出力を切り替えてくれる、というもの。

尚、本来は、入力した値の幅を持つパルス波を出力する機能

波形はピン12から出てくる
```c
void example() {
  // set chip-rate 10kHz
  // this must be larger than 4.7kHz
  pwm_set_frequency(10000);
  // set waveform 0000_0000_0000_0001_0111_1111_1111_1111
  pwm_set_data(0x00017fff);
  // start output
  pwm_start();
}
```
