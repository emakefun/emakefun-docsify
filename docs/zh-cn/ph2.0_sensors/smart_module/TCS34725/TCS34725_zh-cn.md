# TCS34725颜色识别

![实物图](picture/color_recognition.png)

## 概述

TCS34725是一款低成本，高性价比的RGB全彩颜色识别传感器，传感器通过光学感应来识别物体的表面颜色。支持红、绿、蓝(RGB)三基色，支持明光感应，可以输出对应的具体数值，帮助您还原颜色本真。

为了提高精度，让颜色管理更加准确。板载自带一个高亮LED，可以让传感器在低环境光的情况下依然能够正常使用，实现”补光”的功能，可以通过LED Switch开关对它进行打开或关闭。颜色识别传感器模块采用I2C通信，拥有PH2.0防反插接口，使用方便。

## 原理图

![原理图](picture/color_recognition_schematic_diagram.jpg)

<a href="zh-cn/ph2.0_sensors/smart_module/TCS34725/Color_Sensor_TCS3472_sch.pdf" target="_blank">点击此处查看原理图</a>

## 模块参数

- 工作电压：5V
- 检测距离：3-10cm
- 时钟频率：0-400KHZ
- 接 口：PH2.0-4pin接口
- 温度范围：-30℃ ~ +70℃
- 通信方式: IIC协议，地址0x29
- 尺 寸： 38.4*22.4mm ，兼容乐高积木和M4螺丝固定孔

## 引脚定义

| 引脚名称 | 描述        |
| -------- | ----------- |
| G        | GND地线     |
| V        | 5V电源引脚  |
| SDA      | I2C数据引脚 |
| SCL      | I2C时钟引脚 |

## 机械尺寸

![alt text](picture/TCS34725_assembly.jpg)

<a href="zh-cn/ph2.0_sensors/smart_module/TCS34725/TCS34725_3d.zip" download>点击下载3d文件</a>

### Arduino函数介绍

```c++
#include "EM_TCS34725.h"

EM_TCS34725 tcs34725;  // 初始化颜色识别 I2C地址为 0x29

void setup() {
  tcs34725.begin();
  Serial.begin(115200);
}

void loop() {
  int r = tcs34725.getRedToGamma();        // 颜色识别传感器读取颜色 并获取Red色值
  int g = tcs34725.getGreenToGamma();      // 颜色识别传感器读取颜色 并获取Green色值
  int b = tcs34725.getBlueToGamma();       // 颜色识别传感器读取颜色 并获取Blue色值
  Serial.print(String("R:") + String(r));  // 串口打印三原色
  Serial.print(",");
  Serial.print(String("G:") + String(g));
  Serial.print(",");
  Serial.println(String("B:") + String(b));
  delay(500);
}
```

<a href="zh-cn/ph2.0_sensors/smart_module/TCS34725/Experiment_of_color_recognition_sensor.zip" download>点击下载Arduino示例</a>

## Mixly图形化示例

![color_mixly](picture/color_recognition_mixly.png)

程序解析：颜色识别模块为I2C通信，将模块与Arduino Uno主板的I2C接口相连，将程序上传到主板中，就可以读取颜色的三色值。

<a href="zh-cn/ph2.0_sensors/smart_module/TCS34725/color_recognition_mixly.zip" download>点击下载Mixly示例</a>

## Mind+图形化示例

mind+ 软件arduino、esp32库为同一个，使用时，在用户库输入以下链接：

https://gitee.com/emakefun_mindplus_lib/color-sensor

[点击查看导入方法](https://mindplus.dfrobot.com.cn/extensions-user-libraries ":ignore")

[点击下载Mind+案例](https://gitee.com/emakefun_mindplus_lib/color-sensor/releases/download/V1.0.0/TCS34725-NLCS11%E9%A2%9C%E8%89%B2%E8%AF%86%E5%88%AB%E4%BC%A0%E6%84%9F%E5%99%A8Mind%20%E7%A4%BA%E4%BE%8B.zip ":ignore")

## Micro:Bit示例程序

<a href="https://makecode.microbit.org/_9Rk2LufUED6j" target="_blank">点击打开MicroBit示例</a>
