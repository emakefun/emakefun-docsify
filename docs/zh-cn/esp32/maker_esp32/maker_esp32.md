# MAKER-ESP32使用说明书

[**淘宝购买链接**](https://item.taobao.com/item.htm?spm=a21dvs.23580594.0.0.3c3a3d0dhaSOlC&ft=t&id=688324885925)

![MAKER-ESP32](picture/maker-esp32.jpg)

## 产品简介

MAKER-ESP32是基于乐鑫科技的<a href="https://www.espressif.com/sites/default/files/documentation/esp32-wroom-32_datasheet_cn.pdf" target="_blank">ESP32-WROOM-32E</a>官方模组基础上开发的一款适用于创客教育的产品。模组Flash大小为4MB，集成 2.4 GHz Wi-Fi 和BLE和经典蓝牙。Maker-ESP32板载4路直流电机，2路步进电机，4个舵机带堵转保护，其他能用的IO口全部引出。大电流电机驱动芯片，单路电流最大可达3A，电机的驱动电压和DC头输入电压保持一致，请注意不要超过电机的最大耐压范围，防止电机损坏。Maker-ESP32 V2.0版本输入电压最高可以到24V，非常方便应用在有大电流电机驱动需求场景。

## ESP32-WROOM-32E模组参数

- 模组芯片：ESP32-D0WD-V3（双核 Xtensa® LX6，ECO V3 版本）
- 处理器：双核，最高 240 MHz，600 DMIPS
- 芯片存储: 448 KB ROM / 520 KB SRAM / 16 KB RTC SRAM
- 模组Flash: 4 MB SPI Flash
- 晶振: 40 MHz 主晶振
- 无线：Wi-Fi 802.11 b/g/n 2.4 GHz + Bluetooth 4.2 (BR/EDR + BLE)
- GPIO: 25 个可用（GPIO6–11 保留给 Flash）
- PWM: 16 通道 LEDC
- 工作电压: 3.0 – 3.6 V（推荐 3.3 V）
- 封装尺寸: 25.5 × 18.0 × 3.1 mm，38 引脚，引脚间距 1.27 mm
- 温度：-40 ℃ ~ +85 ℃
- 天线：板载 PCB 天线，增益约 2 dBi

> ⚠️ **注意：**连接Wi-Fi时，请一定使用2.4G频段的Wi-Fi

## 开发板参数

- 接口
  - 电机： 4个, 单个电流峰值达到3A，稳定输出1.5A
  - 步进电机：2个
  - 舵机：4个
  - I2C：5个
  - SPI: 1个
  - IO: 8个
  - 5V插针接口：3个
  - 3.3V插针接口：3个
  - VIN插针接口：3个
- RGB灯：4个
- 串口芯片：CH340G
- 上传接口：V2.0版本为TypeC接口（V1.x老版本为Micro USB接口）
- DC头（5.5-2.1mm）输入电压： V1.x 为 6-16V；V2.0 为 6-24V
- 产品尺寸：80 × 57mm；PCB厚度：1.6mm；净重：35g
- M4定位孔直径：4.6mm，兼容乐高
- 软件支持Arduino IDE、Mixly、Micropython、Mind+、BlockCode

## 引脚说明

![引脚图](picture/esp32_pic.png)

| 功能      | 引脚                           |
| --------- | ------------------------------ |
| 电机M0    | 27、13                         |
| 电机M1    | 4、2                           |
| 电机M2    | 17、12                         |
| 电机M3    | 14、15                         |
| 舵机      | 25、26、32、33                 |
| 步进电机1 | 27、13、4、2                   |
| 步进电机2 | 17、12、15、14                 |
| I2C       | SDA：21 SCL：22                |
| RGB       | 16                             |
| SPI       | 5、 18、19、23                 |
| IO        | 12、14、15、17、34、35、36、39 |

> ⚠️ **注意**</br>
> 1、Motor and IO Switch: 当拨码开关打到IO口端时，M2、M3电机端口不工作，不能驱动电机，引脚为普通端口；当拨码开关打到M2A/M2B/M3A/M3B时，M2、M3为电机端口，可以驱动电机。
> 2、因为ESP32芯片特性，在Arduino框架下，主板的34、35、36、39引脚只能做为模拟输入，不能作为数字输入输出功能。</br>
> 3、在同时使用电机和舵机时，请确保PWM通道不要冲突。</br>

<a href="zh-cn/esp32/maker_esp32/maker-esp32_sch_v1.5.pdf" target="_blank">点击查看Maker-ESP32原理图</a> </br>
<a href="zh-cn/esp32/maker_esp32/maker-esp32_3d.zip" target="_blank">点击下载Maker-ESP32三维模型图</a>

## Maker-ESP32驱动安装

驱动安装请参考此文档：[CH340G驱动安装](zh-cn/driver/ch340_driver/ch340_driver.md)

## Maker-ESP32上传程序方法

各平台程序上传方法请参考：[ESP32系列上传程序方法](zh-cn/esp32/esp32_software_instructions/esp32_software_instructions.md)

**注意**：使用Arduino IDE开发时，请将esp32安装包更新至最新版本。

## Arduino示例程序(ESP32版本>=3.0.0)

<a href="zh-cn/esp32/maker_esp32/esp32_arduino/motorTest.zip" download>点击下载电机示例程序</a></br>
<a href="zh-cn/esp32/maker_esp32/esp32_arduino/rgbTest.zip" download>点击下载RGB灯示例程序</a></br>
<a href="zh-cn/esp32/maker_esp32/esp32_arduino/servoTest.zip" download>点击下载舵机示例程序</a></br>
<a href="zh-cn/esp32/maker_esp32/esp32_arduino/oledTest.zip" download>点击下载OLED示例程序</a></br>
<a href="zh-cn/esp32/maker_esp32/esp32_arduino/motorServotTest.zip" download>点击下载电机舵机综合示例程序</a></br>
<a href="zh-cn/esp32/maker_esp32/esp32_arduino/esp32PS3ControlTest.zip" download>点击下载PS3蓝牙手柄控制电机舵机案例</a></br>
<a href="zh-cn/esp32/maker_esp32/esp32_arduino/28BYJ-48_stepper_test.zip" download>点击下载步进电机示例程序</a></br>
28BYJ-48步进电机，接Stepper1接口为例,接线方式如下表格：

| 步进电机线的颜色 | 引脚(主板背面丝印) |
| ---------------- | ------------------ |
| 橙色             | A01 (27)           |
| 粉色             | A02 (13)           |
| 红色             | VIN                |
| 蓝色             | A03 (4)            |
| 黄色             | A04 (2)            |

### 驱动42步进电机（两相四线）示例（Arduino）

<a href="zh-cn/esp32/maker_esp32/esp32_arduino/42stepper_test.zip" download>点击下载42步进电机示例程序</a></br>
**安装库**：在 Arduino IDE 中，通过“项目” → “加载库” → “管理库”，搜索并找到 **AccelStepper** ，版本选择**1.64**，然后点击安装。

#### 硬件接线

MAKER-ESP32可直接驱动双极性步进电机，将 42 步进电机的四根线连接至 Stepper1 或 Stepper2 端口即可。

**端口对应关系**

| 电机线功能 | Stepper1 引脚 | Stepper2 引脚 |
| ---------- | ------------- | ------------- |
| A+         | A01 (27)      | B01 (17)      |
| A-         | A02 (13)      | B02 (12)      |
| B+         | A03 (4)       | B03 (15)      |
| B-         | A04 (2)       | B04 (14)      |

**接线步骤**

1. 将电机四根线按上表接入对应端口（以 Stepper1 为例）。
2. 将板上的 **Motor and IO Switch** 拨至 **ON（电机方向）**。
3. 用DC头接入 **6-16V** 电源，并打开电源开关。
4. 如果电机转动方向与预期相反，可交换任意一相的两根线（如 A+ 与 A- 互换），或通过软件修改方向。

#### 42步进电机简介

42步进电机（常见如 42BYGH 系列）属于**两相混合式步进电机**，是工业自动化及创客领域最常用的机型之一。其名称中的"42"指安装法兰边长为 42mm，符合 NEMA 17 国际标准，广泛应用于 3D 打印机、小型雕刻机、CNC 机床等设备。标准步距角为 1.8°（即 200 个脉冲转一圈），采用双极性驱动方式，内部设有两个独立线圈，与单向驱动的减速步进电机（如 28BYJ-48）相比，42 步进电机可输出更大的转矩，控制精度更高，适用于对定位精度和动力性能有更高要求的场景。

#### 42步进电机工作原理与相位说明

##### 基本结构

- **定子**：有 8 个磁极，每个磁极上绕有线圈，分成 A、B 两相。
- **转子**：由永磁体和两端带齿的铁芯构成，两端的齿相互错开半个齿距。
- **步距角**：转子 50 个齿，齿距角 7.2°，配合两相四拍通电方式，步距角 = 7.2° / 4 = **1.8°**。

##### 相位与接线

42步进电机的四根引出线分别属于两个独立的线圈（即两相），标记为 **A+、A-、B+、B-**。其中 **A+ 与 A- 为同一相（A相）**，**B+ 与 B- 为同一相（B相）**。由于不同厂家线色标准不统一，仅凭颜色无法确保正确，必须通过测量来确定每根线的归属。

**相位识别步骤**

**工具**：数字万用表（电阻档或蜂鸣档）

1. **找出同一相的两根线**

   - 将万用表调至电阻档（200Ω 量程）或蜂鸣档。
   - 任意测量两根线之间的电阻：
     - 如果阻值很小（通常几欧姆），说明这两根线属于**同一相线圈**。
     - 如果阻值无穷大（不导通），说明它们属于不同相。
   - 重复测量，直到找出**两组**相互导通的线对。每组即为一个线圈（如线圈1和线圈2）。

2. **标记两相**

   - 将第一组两根线暂时标记为 **A 相**（暂称 A1、A2），第二组标记为 **B 相**（B1、B2）。
   - **注意**：此时我们尚无法区分 A1 和 A2 哪个是 A+ 哪个是 A-，但对于双极性驱动，这并不重要。只要将同一相的两根线分别接到驱动器的 A+ 和 A- 端口（顺序可任意），另一相接到 B+ 和 B- 即可。如果电机转向相反，交换任意一相的两根线即可纠正。

### 使用CodexPad-S10手柄控制外设

演示如何使用BLE蓝牙手柄CodexPad-S10手柄进行控制直流电机、舵机等外设，您可以点此链接查看详细说明：[点击查看详细说明](https://gitee.com/nulllab_1/docs_examples_gamepad_peripheral_control/blob/main/examples_description_maker_esp32_base.zh-CN.md#codexpad-s10手柄控制示例maker-esp32开发板基础示例说明)。

## BlockCode示例与无线下载程序

[BlockCode](https://make.blockcode.fun/#/@blockcode/gui-esp32) 是一款图形化编程软件，用户无需编写代码文本，只需将不同功能的程序模块像积木一样拖拽、拼接，即可完成程序的编写。

打开 BlockCode 软件进入 ESP32 硬件后，界面主要分为以下几个区域：

![img](./picture/blockcode-esp32.png)

### 通过蓝牙无线下载

使用蓝牙无线下载程序先要更新 **ESP32 IOT BOARD** 固件，该固件内置蓝牙无线下载功能。先将 MAKER-ESP32 开发板连接到电脑，然后选择“ESP32 IoT Board”，再点击菜单中“恢复 vx.x.x 固件”，在弹出的窗口选择连接的硬件。

![img](./picture/blockcode-esp32-iot-board.png ":size=49%")
![img](./picture/blockcode-firmware.png ":size=49%")

固件更新完，开发板通电启动后，点击下载程序，选择通过蓝牙（BLE）连接，然后选择对应设备点击配对。成功配对后会自动编译下载程序。

![img](./picture/ble-download.png)

### 通过数据线下载

将开发板通过USB数据线与电脑连接后，点击下载程序，选择通过USB连接，然后选择名称为“**ESP32**”的设备点击连接。成功连接后会自动编译下载程序。

[点击下载S10无线手柄连接控制电机和舵机的综合示例程序](zh-cn/esp32/maker_esp32/s10-blockcode.zip ":ignore")

## Mixly示例程序

[**Mixly软件使用方法**](zh-cn/software/mixly/mixly.md) 主板请选择：**Arduino ESP32**

<a href="zh-cn/esp32/maker_esp32/esp32_mixly/esp32_motor_test.zip" download>点击下载电机示例程序</a></br>
<a href="zh-cn/esp32/maker_esp32/esp32_mixly/esp32_rgb_test.zip" download>点击下载RGB灯示例程序</a></br>
<a href="zh-cn/esp32/maker_esp32/esp32_mixly/esp32_servo_test.zip" download>点击下载舵机示例程序</a></br>
<a href="zh-cn/esp32/maker_esp32/esp32_mixly/esp32_oled_test.zip" download>点击下载OLED示例程序</a></br>
<a href="zh-cn/esp32/maker_esp32/esp32_mixly/esp32_motor_servo_test.zip" download>点击下载电机舵机综合示例程序</a></br>
<a href="zh-cn/esp32/maker_esp32/esp32_mixly/esp32_stepper_test.zip" download>点击下载步进电机示例程序</a></br>
<a href="zh-cn/esp32/maker_esp32/esp32_mixly/ps3_controller.zip" download>点击下载PS3控制电机舵机程序</a></br>
使用PS3控制电机舵机程序时，需Mixly云端导入易创空间PS3蓝牙手柄库（[点击查看经典蓝牙手柄PS3和ESP32使用文档](/zh-cn/peripheral/bluetooth_gamepad_ps3/bluetooth_gamepad_ps3.md)）。PS3手柄左侧L1/L2按键控制26号引脚舵机，右侧R1/R2按键控制25号引脚舵机，叉和三角形按键控制33号引脚舵机，正方形按键和圆形按键控制32号引脚舵机；方向键控制四个电机正反转和左右转，左摇杆X轴控制M0电机，左摇杆Y轴控制M1电机，右摇杆X轴控制M2电机，右摇杆Y轴控制M3电机, SELECT/START键控制灯光</br>

## Mind+示例程序

[**初次使用请先查看Mind+软件使用方法**](zh-cn/software/mind_plus/mindplus.zh-CN.md) 主板请选择： **FireBeetle ESP32-E**

![mindplusSelectMainBoard](./picture/mindplusSelectMainBoard.png)

[**maker-esp32 mind+库和应用案例说明**](https://gitee.com/emakefun_mindplus_lib/maker-esp32)

## FAQ

**Q**：Mixly下载程序不成功？

**A**：

1、Mixly的安装路径不要包含中文、空格等特殊字符；放在电脑的根目录下，层级目录不要太深；比如 D:\mixly2.0-win32-x64就是根目录安装；

2、查看串口是否选择正确，如果没有串口，请先安装CH340G驱动；串口不要被其他应用占用；

3、检查程序是否有错误；

**Q**：电机程序上传成功，但是电机不转？

**A**：

1、电机需要DC头供电，V1.x 为 6-16V；V2.0 为 6-24V，建议使用至少两节3.7V锂电池，电源开关是否打到ON；

2、第一步已经完成的话，还出现问题，请检查Motor and IO Switch开关是否拨到电机方向(即 标有ON的方向)；

3、检测程序设置的电机引脚是否和电机实际引脚一一对应；

## 参考链接

[ESP32 技术规格书](https://documentation.espressif.com/esp32_datasheet_cn.pdf)</br>
[快速入门ESP32-IDF 编程指南 latest 文档](https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32/get-started/index.html)</br>
[适用于 VS Code 的 ESP-IDF 扩展 文档](https://docs.espressif.com/projects/vscode-esp-idf-extension/zh_CN/latest/index.html#)</br>
[Getting Started — Arduino ESP32 documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/getting_started.html)</br>
