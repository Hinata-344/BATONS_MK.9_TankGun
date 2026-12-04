# BATONS MK.9 — TANK GUN

大砲2門を積んだ戦車ロボット。MK.10と合体してMK.11 Diabloになる。

<img src="images/main.jpg" width="420" alt="MK.9">

- 資料の日付: 2022-12-18
- 作者: 三好陽向 (Hinata Miyoshi)

## 概要

- サーボで「溜めて開放」する大砲×2
- キャタピラ走行
- [WildRush(MK.10)](https://github.com/Hinata-344/BATONS_MK.10_WildRush) と合体 → [Diablo(MK.11)](https://github.com/Hinata-344/BATONS_MK.11_Diablo)

## 操作

市販のテレビ用赤外線リモコン(ELECOM ERC-TV01SBK-MU)

| キー | 動作 |
|---|---|
| 2 / 8 | 前進 / 後退 |
| 4 / 6 | 左 / 右 |
| 5 | 停止 |
| 12 / 10 | 右の大砲 / 左の大砲 |
| 11 | 大砲を引く(ホーム位置) |
| 放送切換 | ロボット切り替え |
| 電源 | リセット |

## ハードウェア

| 項目 | 内容 |
|---|---|
| マイコン | Arduino UNO(回路図より) |
| モータードライバ | L298N(写真より) |
| 赤外線受信 | D9 |
| モーター制御 | D2〜D5 |
| 大砲サーボ | 右 D7 / 左 D6 |

## 回路図・配線

![circuit.png](docs/circuit.png)


## プログラム

- [`firmware/TankGun/TankGun.ino`](firmware/TankGun/TankGun.ino) — 走行と大砲の制御

使用ライブラリ: IRremote, Servo

> IRremote は `decode(&results)` を使う旧API(2.x系の書き方)。新しい版ではそのままコンパイルできない。

Pagesで保管していたコードを `.ino` に書き出したもの。再ビルドは未確認。

## 3Dモデル

- [`models/BikeBody.stl`](models/BikeBody.stl)
- [`models/TankBody.stl`](models/TankBody.stl)
- [`models/cannon.stl`](models/cannon.stl)
- [`models/preat.stl`](models/preat.stl)
- [`models/wheel.stl`](models/wheel.stl)

## ギャラリー

<img src="images/01.jpg" width="420">
<img src="images/02.jpg" width="420">
<img src="images/03.jpg" width="420">
<img src="images/04.jpg" width="420">
<img src="images/05.jpg" width="420">

## BATONSシリーズ

[MK.1](https://github.com/Hinata-344/BATONS_MK.1_FOS) / [MK.2](https://github.com/Hinata-344/BATONS_MK.2) / [MK.3](https://github.com/Hinata-344/BATONS_MK.3_MAICR) / [MK.4](https://github.com/Hinata-344/BATONS_MK.4_QWPR) / [MK.5](https://github.com/Hinata-344/BATONS_MK.5_Tricycle) / [MK.6](https://github.com/Hinata-344/BATONS_MK.6_QuickBlast) / [MK.7](https://github.com/Hinata-344/BATONS_MK.7_RhinoBike) / [MK.8](https://github.com/Hinata-344/BATONS_MK.8_BigLion) / **MK.9** / [MK.10](https://github.com/Hinata-344/BATONS_MK.10_WildRush) / [MK.11](https://github.com/Hinata-344/BATONS_MK.11_Diablo) / [MK.12](https://github.com/Hinata-344/BATONS_MK.12_Advance) / [MK.13](https://github.com/Hinata-344/BATONS_MK.13_TinyCompanion) / [MK.14](https://github.com/Hinata-344/BATONS_MK.14_Tony2) / [MK.15](https://github.com/Hinata-344/BATONS_MK.15_RollingShell) / [MK.16](https://github.com/Hinata-344/BATONS_MK.16_SparkleChaser) / [MK.17](https://github.com/Hinata-344/BATONS_MK.17_Beak) / [MK.18](https://github.com/Hinata-344/BATONS_MK.18_Gobbler) / [MK.19](https://github.com/Hinata-344/BATONS_MK.19)
