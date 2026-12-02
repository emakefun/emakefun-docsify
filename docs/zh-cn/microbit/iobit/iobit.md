# io:bit扩展板

io:bit扩展板是一款专门针对microbit做得一个IO扩展板，其引出microbit主板 19路PIN引脚，每个PIN引脚都有VCC和GND与其对应；含有2个独立的3V3和5V引脚，接线方式更加灵活多样；另外引出I2C的SDA和SCL引脚，以及相应的5V和GND引脚，为I2C通信的LCD1602液晶显示屏等模块连接提供更多可能；板载无源蜂鸣器，通过拨动开关来关闭或者打开蜂鸣器；供电方式包含DC头和USB插口供电。

## 扩展板参数

- PCB板厚度：1.6mm
- 小圆孔直径：3.0mm
- 大圆孔直径：4.7mm（兼容乐高孔）
- 尺寸：56*40mm 高15mm
- 重量：18.7g
- USB输入电压：5V
- DC头输入电压：6-12V

## 机械尺寸图

![IO:bit](picture/dimension.png)

## 产品实物图

io:bit扩展板与microbit主板安装示意图，注意方向别插反

![IO:bit](picture/iobit.jpg)

## 硬件接口介绍

![硬件接口](picture/iobit_diagram.jpg)

### io:bit引脚介绍

#### 19路引脚

![19PIN](picture/iobit_19pin_zh.jpg)

io:bit在设计的过程中，充分考虑到对于想要深入使用microbit引脚开发者，把microbit所有IO口全部引出，并且每个PIN引脚都有相应的标号以及引脚功能的简单标识。引脚的蓝色线代表IO引脚、红色线代表VCC、黑色线代表GND。其中，无源蜂鸣器通过跳线帽与P0引脚相连。

#### 3V3、5V、VIN引脚

![引脚](picture/iobit_3_5V_zh.jpg)

扩展板可以对外部传感器提供3.3V、5V、Vin三种电源电源，VIN电压为DC头输入电压决定（6~12V)

#### I2C引脚

![I2C](picture/iobit_i2c_zh.jpg)

io:bit扩展板19路PIN引脚已经包含有I2C通信的P19和P20引脚，为了使用更加灵活方便，对于I2C通信特别设计完整的I2C通信4个引脚，5V引脚、SCL引脚、SDA引脚、GND引脚。

#### 供电插口

![供电插口](picture/iobit_power_zh.jpg)

io:bit扩展板有两种供电方式，在使用的过程中，可以使用USB供电或者DC头的电池供电，当扩展板接通能源时，板载的红色电源指示灯会点亮。**如果需要5V电压或者使用I2C外设时，扩展板必须如上图DC头供电或者扩展板上的micro-usb接口供电**

#### 蜂鸣器切换

![供电插口](picture/iobit_buzzer_switch.jpg)

开关打到左边P0和蜂鸣器断开，P0打到右边，P0引脚和蜂鸣器连通。
