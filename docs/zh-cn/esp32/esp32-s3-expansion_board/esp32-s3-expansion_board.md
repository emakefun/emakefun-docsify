# ESP32-S3扩展板

![esp32-s3-expansion-board正视图](picture/esp32-s3-expansion-board_topview.jpg)

## 概述

ESP32-S3扩展板专为ESP32-S3-DevKitC开发板设计，板载电源指示灯，并提供丰富的接口类型，包括2.54mm间距排针、2.54mm间距接线端子、PH2.0防反接电源输入接口以及DC电源插座。扩展板还集成了可直接驱动OV3660摄像头的驱动电路及FPC连接器，支持3.7V-12V宽电压输入，采用BUCK-BOOST电路，最大可输出3A电流，能够轻松驱动舵机等大电流外设。

ESP32-S3扩展板不仅将ESP32-S3-DevKitC的所有引脚完全引出，还额外增加了VIN接口和I2C预留接口。在兼容性方面，它既兼容乐鑫官方ESP32-S3-DevKitC主板（整板宽度25.4mm），也兼容市面上大部分宽度为28.4mm的ESP32-S3-DevKitC主板。

## 原理图

<a href="zh-cn/esp32/esp32-s3-expansion_board/esp32_s3_expansion_board.pdf" target="_blank">点击查看原理图</a>

## 产品参数

- 电源输入接口：PH2.0接口；DC电源插座；2.54mm排针
- 输入电压：3.7V-12V（BUCK-BOOST电路，最大输出电流3A）
- 预留I2C接口 ×2
- 板载OV3660摄像头驱动电路及FPC座子
- 板载2.54mm接线端子
- 产品尺寸：80mm×56mm
- PCB厚度：1.6mm
- M3定位孔直径：3mm
- 电池供电：单节18650；3.7V锂电池包；双节18650
- 兼容主板针脚：22pin

## 摄像头接口引脚说明

| IO口 | OV3660 | 备注        | IO口 | OV3660 | 备注        |
| :--- | :----- | :---       | :--- | :----- | :---       |
| IO4  | SDA    |            | IO17 | D8     |            |
| IO5  | SCL    |            | IO18 | D7     |            |
| —    | RES    | 不受主控控制 | IO13 | PCLK   |            |
| IO6  | VSYNC  |            | IO12 | D6     |            |
| —    | PWDM   | 不受主控控制 | IO11 | D2     |            |
| IO7  | HREF   |            | IO10 | D5     |            |
| IO16 | D9     |            | IO8  | D4     |            |
| IO15 | MCLK   |            | IO9  | D3     |            |

## 机械尺寸图

![esp32-s3-expansion-board尺寸图](picture/esp32-s3-expansion-board尺寸图.png)

## 兼容主板参考

> 注意：以上主板仅作参考，凡是尺寸及IO口与其一致的主板均可兼容，如 [nl-esp32-s3-devkitc](zh-cn/esp32/nl-esp32-s3-devkitc/README_zh.md)。
> 同时兼容乐鑫官方 [ESP32-S3-DevKitC-1开发板](https://docs.espressif.com/projects/esp-dev-kits/zh_CN/latest/esp32s3/esp32-s3-devkitc-1/index.html)。

## 主板插接扩展板动图

![esp32-s3-expansion-board-connet](picture/esp32-s3-expansion-board-connet.webp)
