# ARM用のToolchainをいれる
[GNU ARM Embedded Toolchain](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads)を適当なダウンロード。これは、コンパイラやリンカなど、arm用のソフトウェア開発で必要となるツールをセットにしたものなので、これを展開。

# コンパイラへのパスを通す
展開したら、そのディレクトリの中のbinディレクトリにパスを通す。Macではどうするべきなのか分からないが、linuxでは.zshrcなどに以下のように記述する。
```sh
# in .zshrc
export PATH=/落としてきたtoolchainのディレクトリまでのパス/bin:$PATH
```

# ライブラリのシンボリックリンクを張る
/toolchainのディレクトリ/gcc/arm-none-eabi/5.4.1のシンボリックリンクをSoundGPS/lib/arm/lib/gccに張る。
次に、/toolchainのディレクトリ/arm-none-eabi/libのシンボリックリンクをSoundGPS/lib/arm/lib/newlibに張る。
また、/toolchainのディレクトリ/arm-none-eabi/includeのシンボリックリンクをSoundGPS/lib/arm/include/newlibに張る。
```sh
$ mkdir SoundGPS/lib/arm
$ mkdir SoundGPS/lib/arm/lib
$ mkdir SoundGPS/lib/arm/include
$ ln -s /toolchainのディレクトリ/gcc/arm-none-eabi/5.4.1 SoundGPS/lib/arm/lib/gcc
$ ln -s /toolchainのディレクトリ/arm-none-eabi/lib SoundGPS/lib/arm/lib/newlib
$ ln -s /toolchainのディレクトリ/arm-none-eabi/include SoundGPS/lib/arm/include/newlib
```

# makeが通るか確認
```sh
$ make // SoundGPSディレクトリ内で
```
もしmakeが通らなかったら言ってください。