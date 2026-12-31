# こんにちは、ライチです 🔧

[English](https://github.com/litchi-gh/litchi-gh/blob/main/README_en.md)

趣味でいろんな開発・工作をしています。電子工作、レトロ PC、そして**ポケコン**（ポケットコンピュータ）が好きです。心の友は SHARP **PC-E500**。アイコンはうちの愛犬です 🐶

- 🧮 **ポケコン**：エミュレータ、アセンブラ、VS Code 拡張、ゲーム、ROM の吸い出しまで、PC-E500 で遊ぶための道具を一式そろえています。最近は PC-G850 系にも手を広げています
- 🔌 **電子工作**：ESP32 や Raspberry Pi Pico で基板を起こしたり、古い機器を今の PC で使えるようにしたりしています
- 🤖 **AI と一緒に作る**：頭にため込んでいたアイデアを、AI を相棒に片っ端から形にしています
- 🎬 **動画**：作ったものの解説や、ゲームのプレイ動画を YouTube に上げています
- 🛠️ **作って終わりにしない**：ツールは実際にゲームを作りながら直し、エミュレータは実機と比べて確かめています

📮 X：[@litchi_dev](https://x.com/litchi_dev)　🎬 YouTube：[ライチ開発部](https://www.youtube.com/@%E3%83%A9%E3%82%A4%E3%83%81%E9%96%8B%E7%99%BA%E9%83%A8)

---

## 🌐 ブラウザですぐ試せます（Web 版）

インストールはいりません。**PokeComE500Web** は、ROM がなくても、PC でもスマホでも動きます。

### ▶ [PC-E500 を開く](https://e500web.github.io/)　🏁 [ポケレーサーで遊ぶ](https://e500web.github.io/?bin=https://raw.githubusercontent.com/litchi-gh/pc-e500_games/main/Assembler/PokeRacer/POKERACE.BIN&view=game)

<a href="https://e500web.github.io/"><img src="https://raw.githubusercontent.com/e500web/e500web.github.io/main/images/main.png" width="480" alt="レースゲームを動かしている PokeComE500Web"></a>

| Web アプリ | 内容 | 使えるブラウザ |
|---|---|---|
| **[PokeComE500Web](https://e500web.github.io/)**<br>PC-E500 エミュレータ（[ソース](https://github.com/e500web/e500web.github.io)） | BASIC も機械語も動きます。プログラムを URL や QR コードで共有でき、録画やゲームパッドにも対応。手持ちの ROM も使えます | PC・スマホ |
| **[BeepDump Web](https://e500web.github.io/romdump/)**<br>PC-E500 の ROM 吸い出し（[ソース](https://github.com/e500web/romdump)） | ブザーで鳴らした ROM の録音をドロップすると、ROM ファイルに戻します。実験版です | PC の Chrome |
| **[G850 Transfer Web](https://g850web.github.io/transfer/)**<br>PC-G850 とのデータ転送（[ソース](https://github.com/g850web/transfer)） | BASIC、機械語、ソースを 11 ピンの USB シリアルで送り受けします。Web 版は実機では未確認です | PC の Chrome / Edge |
| **[G850 RomDump Web](https://g850web.github.io/romdump/)**<br>PC-G850 の ROM 吸い出し（[ソース](https://github.com/g850web/romdump)） | 11 ピンの USB シリアルで ROM を吸い出します。Web 版は実機では未確認です | PC の Chrome / Edge |

選んだ ROM や録音、吸い出した ROM は、どこにも送りません。

## ポケコン PC-E500 シリーズ

<img src="https://raw.githubusercontent.com/litchi-gh/pc-e500_emulator_pockecom/main/app/manual/images/window-body.png" width="480" alt="PokeComE500（PC-E500）">

| プロジェクト | 内容 |
|---|---|
| **[PokeComE500](https://github.com/litchi-gh/pc-e500_emulator_pockecom)**<br>エミュレータ | PC-E500 シリーズを実機の ROM のまま PC で動かします。CPU（SC62015）から液晶・キー・周辺機器まで再現。Windows / Ubuntu のウィンドウ版のほか、コマンドラインと AI 用の MCP にも対応 |
| **[PC-E500 開発ツール](https://github.com/litchi-gh/pc-e500_tools)**<br>VS Code 拡張・アセンブラ | VS Code で書いて、エミュレータで動かしてデバッグし、実機へ送るまで。クロスアセンブラ `e500asm`、逆アセンブラ、ハンドブックと解析資料つき |
| **[PC-E500 ゲーム集](https://github.com/litchi-gh/pc-e500_games)**<br>機械語・BASIC | 後ろから見た道を走るレース「ポケレーサー」、ワイヤーフレームのトンネルを紙飛行機で飛ぶ「神飛行」ほか |
| **[BEEP ROMDump](https://github.com/litchi-gh/pc-e500_beep_romdumper)**<br>ROM 吸い出し | 周辺機器なしで ROM を吸い出します。ブザーで鳴らした ROM をスマホで録音して、PC で ROM ファイルに戻します |
| **[PC-E500 on Tang Nano 20K](https://github.com/litchi-gh/pc-e500_fpga)**<br>FPGA | SC62015 を Verilog で一から作り、Tang Nano 20K の上で実機の ROM を動かしました。OLED 表示、BEEP、microSD への SAVE / LOAD（CE-140F 互換）まで実機で動作。開発は終了しています |

## ポケコン PC-G850 シリーズ

<img src="https://raw.githubusercontent.com/litchi-gh/pc-g850_emulator_pockecom/main/app/manual/images/window-body.png" width="480" alt="PokeComG850（PC-G850V）">

| プロジェクト | 内容 |
|---|---|
| **[PokeComG850](https://github.com/litchi-gh/pc-g850_emulator_pockecom)**<br>エミュレータ | PC-G850 シリーズを実機の ROM のまま PC で動かします。CPU（Z80）から液晶・キー・11 ピン通信まで再現。PC-E200 系、PC-G813、PC-G815 の ROM も動きます。画面の作りは PokeComE500 とそろえています |
| **[PC-G850 開発ツール](https://github.com/litchi-gh/pc-g850_tools)**<br>VS Code 拡張・アセンブラ | ASM、BASIC、C をエミュレータで実行・デバッグ。Z80 のクロスアセンブラ `g850asm`、逆アセンブラ、11 ピンでの転送と ROM 吸い出しのアプリ、Z80 アセンブラ講座つき |
| **[PC-G850 ゲーム集](https://github.com/litchi-gh/pc-g850_games)** | ポケレーサーを PC-G850 / G850S / G850V / G850VS に移植しました |

## 電子工作・ハードウェア

| プロジェクト | 内容 |
|---|---|
| **[SR510 Label](https://github.com/litchi-gh/SR510Label)** | 純正ドライバが 32bit 版 Windows 専用のテプラ PRO SR510 を、Windows 11 から WinUSB で直接使う非公式ラベル作成アプリ |
| **[Dreamcast キーボード USB 変換](https://github.com/litchi-gh/pico_dc_keybord_convert)** | Dreamcast のキーボード HKT-4000 を、Raspberry Pi Pico / RP2040-Zero で PC 用の USB キーボードにするファームウェア |
| **[OpenWrt for Archer C3150 V2](https://github.com/litchi-gh/openwrt-tplink-archer-c3150-v2)** | TP-Link Archer C3150 V2 への実験的な OpenWrt 移植と、復旧を前提にした段階的なインストーラ |

ESP32-S3 で PC-E500 を動かす「次世代ポケコン」の基板も開発中です。ソースはそのうち公開します。

---

<sub>SHARP、テプラ（キングジム）など各社とは関係のない、個人のプロジェクトです。</sub>
