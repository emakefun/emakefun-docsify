# 霍尔开关传感器

![霍尔开关传感器](picture/hall_switch.png)

## 概述

霍尔开关传感器是基于霍尔效应原理工作的磁控器件，通过磁场变化触发开关信号。其核心优势在于非接触式工作模式，避免了机械磨损，具备长寿命、高可靠性及毫秒级响应速度，可在-40℃至150℃的严苛环境中稳定运行。该传感器主要分为数字型（输出开关信号，用于位置检测）和模拟型（输出连续信号，测量磁场强度）两类，广泛应用于汽车电子（转速检测）、工业自动化（限位控制）、智能家居（门窗感应）等领域，是实现精准磁感检测的关键元件。

## 原理图

![霍尔开关原理图](picture/hall_switch_sch.png)

<a href="zh-cn/ph2.0_sensors/sensors/hall_switch/hall_switch_schematic.pdf" target="_blank">点击此处查看原理图</a>

## 模块参数

- 供电电压：3~5V
- 连接方式：PH2.0-3PIN防反接线
- 模块尺寸：38.4 x 22.4 mm
- 安装方式：M4螺钉兼容乐高插孔固定

| 引脚名称 | 描述                                                     |
| :------- | :------------------------------------------------------- |
| G        | GND                                                      |
| V        | 3~5V电源输入                                             |
| S        | 信号数字输出，无磁场时输出高电平，检测到磁场时输出低电平 |

## 机械尺寸图

![霍尔开关机械尺寸图](picture/hall_switch_size.png)

<a href="zh-cn/ph2.0_sensors/sensors/hall_switch/hall_switch3d.zip" download>点击下载2D和3D文件</a>

## Arduino示例程序

<a href="zh-cn/ph2.0_sensors/sensors/hall_switch/hall_switch_arduino_demo.zip" download>下载示例程序</a>

注意：模块 GND 必须与主控板 GND 共地；S 引脚接数字引脚 D7，通过 `digitalRead(7)` 读取磁场状态。

**接线端口可自行更改，只需注意编程时选择对应引脚，本教程是按照示例程序接口连接。**

![霍尔开关接线图](picture/hall_switch_connect.jpg)

```c++
#define DIGITAL_PIN 7  // 霍尔信号引脚
int digital_value = 0;
void setup() {
  Serial.begin(9600);
  pinMode(DIGITAL_PIN, INPUT);
}
void loop() {
  digital_value = digitalRead(DIGITAL_PIN);
  Serial.print("HallSensor Digital:");
  Serial.println(digital_value);
  delay(200);
}
```

磁铁靠近霍尔模块，串口打印的数字会变化，每200毫秒刷新一次。

## MicroPython示例程序

### ESP32 MicroPython

<a href="zh-cn/ph2.0_sensors/sensors/hall_switch/hall_switch_esp32_micropython.zip" download>点击下载ESP32 MicroPython示例程序</a>

### micro:bit MicroPython

<a href="zh-cn/ph2.0_sensors/sensors/hall_switch/hall_switch_microbit_micropython.zip" download>点击下载micro:bit MicroPython示例程序</a>

###micro:bit MakeCode示例程序

<a href="https://makecode.microbit.org/_YiMV02Ksuc73" target="_blank">动手试一试</a>