# ESP32-IOT-BOARD V2.0

![esp32_iot_board](picture/esp32_iot_board_v2.0.jpg)
## 产品介绍

ESP32 IOT BOARD V2.0是基于乐鑫科技 <a href="https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_cn.pdf" target="_blank"> ESP32-D0WD-V3芯片</a> 设计的一款适用于创客教育的开发板。板载4MB SPI Flash，集成2.4 GHz Wi-Fi和蓝牙双模通信。主板采用PH2.0端口引出全部可用引脚，防反接设计，方便外接传感器、搭建应用场景。

V2.0相比V1.0的主要变化：

- **接口调整**：去除电机驱动芯片和对应电机接口，新增额外两路I2C排针接口
- **宽压供电**：支持DC头（3.7~16V）、Type-C、PH2.-0电源三种供电方式，自动切换
- **天线可扩展**：板载2.4GHz天线，预留IPEX座可外接高增益天线
- **免按键烧录**：板载自动下载电路（DTR/RTS控制EN/IO0），插Type-C即可下载程序
- **本主板不再板载电机驱动芯片，电机等大功率设备请通过外部驱动模块连接**

## 产品参数

### 主控参数

- 双核Xtensa LX6处理器，最高主频240 MHz
- 448 KB ROM，520 KB SRAM，16 KB RTC SRAM
- QSPI支持多个flash/SRAM
- 内置8 MHz振荡器，支持自校准
- 内置RC振荡器，支持自校准
- 支持外置2 MHz至60 MHz的主晶振（如果使用Wi-Fi/蓝牙功能，则目前仅支持40 MHz晶振）
- 支持外置32 kHz晶振，用于RTC，支持自校准
- 2个定时器群组，每组包括2个64-bit通用定时器和1个主系统看门狗
- 1个RTC定时器
- RTC看门狗
- 34个GPIO口
- 12-bit SAR ADC，多达18个通道
- 带有专用DMA的以太网MAC接口，支持IEEE 1588
- 双线汽车接口（TWAI®，兼容ISO11898-1）
- IR(TX/RX)

### 主板参数

- 采用乐鑫ESP32芯片（第三代最新版本ESP32-D0WD-V3），板载4MB SPI Flash
- 采用PH2.0端口，防止反接，导致元器件短路烧坏
- 烧录端口使用Type-C接口，板载自动下载电路，免按键烧录
- 15路PH2.0接口：8个3PIN（P1-P8）、4个4PIN（P9-P12）、2个5PIN（P13、P14）、1个6PIN（P15）
- 4路I2C接口（2路PH2.0、2路排针），2路舵机接口（IO0、IO25）
- BOOT按键（BOOT）、复位按键（Reset）
- 输入电压：DC输入（5.5-2.1mm）3.7~16V；Type-C输入5V；支持电池输入
- 板载2.4GHz天线，预留IPEX外接天线座
- 产品尺寸：70mm x 54mm；PCB厚度：2mm；净重：20.9g
- M4定位孔，兼容乐高

## 硬件说明

### 接口与引脚说明

**PH2.0接口**

| 接口 | 针数 | 引脚定义 | 说明 |
| ---- | ---- | ---- | ---- |
| P1 | 3PIN | GND / +3V3 / IO5 | 数字接口 |
| P2 | 3PIN | GND / +3V3 / IO2 | 数字接口 |
| P3 | 3PIN | GND / +3V3 / IO39 | 仅输入 |
| P4 | 3PIN | GND / +3V3 / IO36 | 仅输入 |
| P5 | 3PIN | GND / +3V3 / IO35 | 仅输入 |
| P6 | 3PIN | GND / +3V3 / IO34 | 仅输入 |
| P7 | 3PIN | GND / +3V3 / IO25 | 数字接口 |
| P8 | 3PIN | GND / +3V3 / IO26 | 数字接口 |
| P9 | 4PIN | GND / +5V / IO15 / IO14 | 双IO |
| P10 | 4PIN | GND / +5V / IO13 / IO12 | 双IO |
| P11 | 4PIN | GND / +3V3 / IO36 / IO18 | 双IO |
| P12 | 4PIN | GND / +3V3 / IO39 / IO19 | 双IO |
| P13 | 5PIN | GND / +3V3 / IO27 / IO26 / IO25 | 三IO |
| P14 | 5PIN | GND / +3V3 / IO33 / IO32 / IO23 | 三IO |
| P15 | 6PIN | GND / +5V / IO14 / IO17 / IO16 / IO15 | 四IO |

**I2C接口**

| 引脚 | 定义 |
| ---- | ---- |
| 1 | GND |
| 2 | +5V |
| 3 | SDA（IO21） |
| 4 | SCL（IO22） |

**舵机接口**

| 端口 | 引脚定义 |
| ---- | ---- |
| 端口A | GND / +5V / IO0 |
| 端口B | GND / +5V / IO25 |

**BOOT按键（IO0）**

按下可使IO0拉低，配合复位按键进入下载模式。板载自动下载电路通常已处理，一般无需手动操作。

>**注**：1. 因为ESP32芯片特性，在Arduino模式下，主板的34、35、36、39引脚不能作为输出；并且34、35、36、39引脚作为输入时，不能设置上拉或下拉模式。</br>2. IO0为启动模式引脚（BOOT），板载自动下载电路已处理，正常烧录无需手动操作。</br>3. 引脚顺序以实物丝印为准。

### 按键与指示灯

- **复位按键（B1）**：按下复位主板<br>
- **BOOT按键（BOOT1）**：按住BOOT键再按复位键（或重新上电），可进入下载模式；板载自动下载电路通常已处理，一般无需手动操作<br>
- **蓝色LED灯**：作为下载检测使用，下载程序时闪烁<br>
- **电源指示灯（P）**：上电后点亮<br>

### 天线

主板板载2.4GHz PCB天线，并预留IPEX座，可外接高增益天线以增强Wi-Fi/蓝牙信号。使用Wi-Fi时请连接2.4GHz频段网络。

## 原理图

![111](picture/schematic_diagram_v2.0.png)

<a href="zh-cn/esp32/esp32_iot_board_v2.0/ESP32_IOT_BOARD_V2.0.pdf" target="_blank">点击此处查看原理图</a>

## 尺寸说明

![尺寸图](picture/dimension_diagram.jpg)

## 引脚说明图

![esp32_iot_board_v2.0_pin](picture/esp32_iot_board_v2.0_pinout.jpg)

## ESP32-IOT-BOARD V2.0驱动安装

驱动安装请参考此文档：[CH340G驱动安装](zh-cn/driver/ch340_driver/ch340_driver.md)

## ESP32-IOT-BOARD V2.0上传程序方法

该主板支持使用Arduino IDE、MicroPython等代码编程，也支持Mixly、Mind+等图形化编程。

### 通过Arduino IDE下载程序

各平台程序上传方法请参考：[ESP32系列上传程序方法](zh-cn/esp32/esp32_software_instructions/esp32_software_instructions.md)

### FAQ

**Q**：Mixly下载程序不成功？<br>
**A**：1. Mixly的安装路径不要包含中文、空格等特殊字符；放在电脑盘符的根目录下，层级目录不要太深；比如D:\mixly2.0-win32-x64就是根目录安装；<br>
1. 查看串口是否选择正确，如果没有串口，请先安装CH340G驱动；串口不要被其他应用占用；<br>
2. 检查程序是否有错误；<br>
**Q**：使用Wi-Fi时连接不上网络？<br>
**A**：1. 请使用2.4GHz频段的网络，ESP32不支持5GHz频段；<br>
1. 检查天线是否正常，必要时可通过IPEX座外接天线增强信号；
