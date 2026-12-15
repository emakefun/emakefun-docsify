# MAKER-ESP32-S3 使用说明书

## 1. 产品说明
### 1.1 模块实物图

![maker-esp32-s3正视图](picture/)

### 1.2 概述

   MAKER-ESP32-S3是基于乐鑫科技的 <a href="https://documentation.espressif.com/esp32-s3-wroom-1_wroom-1u_datasheet_cn.pdf" target="_blank">ESP32-S3-WROOM-1</a> 模组基础上开发的一款适用于创客教育的标志性产品，Flash大小16MB，集成 2.4 GHz、Wi-Fi 和低功耗蓝牙MCU模组的单芯片方案。板载4路编码电机和直流电机，最大驱动电流3A，编码电机和直流电机复用驱动引脚，即同一个端口，不能同时驱动编码电机和直流电机。

### 1.3 ESP32-S3模组参数

* 384 KB ROM，512 KB SRAM，16 KB RTC SRAM
* 最大 16 MB Flash（Quad SPI）、最大 16 MB PSRAM
* 内置快速 RC 振荡器（通常 17.5 MHz，频率可调节）
* 内置慢速 RC 振荡器（通常 136 kHz，频率可调节）
* 需要外置的主晶振，40 MHz 集成晶振
* 支持外置 32 kHz 晶振，用于 RTC
* 2 个定时器组，共 4 个 54 位通用定时器
* 1 个 RTC 定时器
* 3 个看门狗定时器：2 个主系统看门狗定时器（MWDT），1 个 RTC 看门狗定时器（RWDT）
* 36 个 GPIO 口
* 12-bit SAR ADC × 2 ，共 20 个模拟通道
* 双线汽车接口（TWAI®，兼容 ISO11898-1）
* LCD / Camera 接口、GDMA
* 单精度浮点运算单元(FPU)
* 全速 USB 2.0  OTG ，USB串口/JTAG控制器

### 1.4 原理图

### 1.5 产品参数

* 4个编码电机端口（E0、E1、E2、E3）；4个直流电机端口（M0、M1、M2、M3）与编码电机复用；电流最大达到3A
* 其中E0(A:38 B:12 +:42 -:41)，E1(A:40 B:39 +:1 -:2)，E2(A:46 B:47 +:45 -:48)，E3(A:13 B:14 +:18 -:21)
* 5个I2C插针接口,1个SPI插针接口
* 4个舵机接口（10、15、16、17）
* 17个IO引脚(4、5、6、7、11、12、13、14、18、21、38、39、40、45、46、47、48)
* 输入电压： 6-16V
* 产品尺寸：80mm×57mm；PCB厚度：1.6mm
* M4定位孔直径：4.6mm，兼容乐高
* 软件支持Mixly、Arduino IDE、MicroPython

### 1.6 引脚说明

![引脚说明](picture/)

## 2. MAKER-ESP32-S3 Arduino，Mixly，Mind+使用方法

驱动安装请参考此文档：[CH340G驱动安装](zh-cn/driver/ch340_driver/ch340_driver.md)

各平台程序使用方法请参考：[ESP32系列上传程序方法](zh-cn/esp32/esp32_software_instructions/esp32_software_instructions.md)

**注意**：使用Arduino IDE开发时，请将esp32更新至最新版本。

### 2.1 Mixly示例程序

### 2.2 Mind+示例程序

### 2.3 Arduino示例程序

<a href="zh-cn/esp32/maker-esp32-s3/esp32_arduino/servoTest.zip" download>点击下载舵机示例程序</a>

<a href="zh-cn/esp32/maker-esp32-s3/esp32_arduino/oledTest.zip" download>点击下载OLED示例程序</a>

### 2.4 Arduino 使用方法

#### 2.4.1 驱动编码电机与直流电机

打开Arduino IDE，点击库管理-> 搜索 nulllab_encoder_motor -> 安装 -> 全部安装。

![安装库](picture/nulllab_encoder_motor.png)

等待安装完即可。

安装完成后，库管理中就添加了三个库文件：nulllab_ab_encoder、nulllab_encoder_motor、nulllab_motor_driver。

nulllab_ab_encoder : 编码计数；

nulllab_encoder_motor : 驱动编码电机；

nulllab_motor_driver : 驱动直流电机。

![库文件](picture/nulllab.png)

##### 2.4.1.1 驱动电机示例文件以及常用函数说明

###### 2.4.1.1.1 示例文件说明

驱动编码电机示例说明：([Nulllab Encoder Motor Arduino Lib:示例](https://gitee.com/nulllab-arduino/encoder_motor_arduino_lib#%E7%A4%BA%E4%BE%8B))

详情可查看上述链接的如下位置：

![示例文件说明](picture/examples.png)

驱动直流电机示例说明：([Nulllab Motor Driver Arduino Lib: 示例](https://gitee.com/nulllab-arduino/motor_driver_arduino_lib#%E7%A4%BA%E4%BE%8B))

![示例文件说明](picture/motor_examples.png)

###### 2.4.1.1.2 常用函数说明

驱动编码电机函数说明：([Nulllab Encoder Motor Arduino Lib:函数](https://gitee.com/nulllab-arduino/encoder_motor_arduino_lib#api))

详情可参考上述链接的如下位置：

![函数说明](picture/API.png)

驱动直流电机函数说明：([Nulllab Motor Driver Arduino Lib: 函数](https://gitee.com/nulllab-arduino/motor_driver_arduino_lib#api))

![函数说明](picture/motor_api.png)

##### 2.4.1.2 使用Arduino IDE调试编码电机

###### 2.4.1.2.1 接线说明

将编码电机的信号线连接到电机驱动板的对应引脚，并外接DC电源，通过 Type-C 接口连接电脑。如下图所示：

![接线说明](picture/)

###### 2.4.1.2.2 配置说明

选择主板型号，例如ESP32S3 Dev Module，点击确定。

![选择主板型号](picture/esp32s3_dev_module.png)

配置 Flash 大小: 工具 -> Flash Size -> 16 MB(128Mb)。

![配置 Flash Size ](picture/flash.png)

配置 PSRAM 大小：工具 -> PSRAM -> OPI PSRAM。

![配置 PSRAM 大小](picture/PSRAM.png)

##### 2.4.1.3 打开示例程序

打开Arduino IDE，点击文件->示例->nulllab_encoder_motor->detect_phase_relation，然后点击打开。

![打开示例程序](picture/detect_phase_relation.png)

选择COM口，然后点击上传。

![上传程序](picture/COM.png)

打开电源开关。

打开串口监视器。

![打开串口监视器](picture/115200.png)

我们发现电机开始转动，串口监视器中的RPM为负值。而我们设置的PWM为正值，所以我们应该将构造函数中的phase_relation参数设置为nulllab::EncoderMotor::kBPhaseLeads。

![串口监视器](picture/111.png)

![修改参数](picture/114.png)

修改参数后，我们再上传程序，后发现电机开始转动，串口监视器中的RPM为正值。

![串口监视器](picture/115.png)

至此，我们这个示例函数的任务就结束啦。以后我们使用这个编码电机构造函数时，用现在这个参数就可以了。例如下个程序：
打开示例程序run_speed。

![打开示例程序run_speed](picture/run_speed.png)

我们用一个编码电机E0并以上面的示例参数为例，我们应该将构造函数中的phase_relation参数设置为nulllab::EncoderMotor::kBPhaseLeads。

![修改参数](picture/phase_relation.png)

修改参数后，我们再上传程序后，发现我们RPM的输出和我们设置的RPM值基本一致。

![串口监视器](picture/118.png)

我们再将目标速度设置为-20，看看效果。

![串口监视器](picture/119.png)

观察到与我们设置的RPM值基本一致，电机方向也正确。

至此我们编码电机已经调试结束。若发现与我们的预期不符，请再次检查电机连接是否正确，电机驱动板是否有问题，以及电机是否有问题。

### 2.5 MicroPython 使用方法
