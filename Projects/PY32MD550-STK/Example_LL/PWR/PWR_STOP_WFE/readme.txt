================================================================================
                                样例使用说明
                             Sample Description
================================================================================
功能描述：
此样例演示了在stop模式下，使用GPIO事件唤醒。

Function descriptions:
This example demonstrates using GPIO event wake-up in stop mode.
================================================================================
测试环境：
测试用板：PY32MD550_STK
MDK版本： 5.28

Test environment:
Test board: PY32MD550_STK
MDK Version: 5.28
================================================================================
使用步骤：
1. 编译下载程序到MCU，并运行；
2. LED灯亮，按下按键，LED灯灭，进入stop模式；
3. 在PA06上产生一个上升沿，程序退出stop模式；
4. LED以500ms的间隔进行翻转。

Example execution steps:
1. compile and download the program to MCU and run it;
2. When the LED is on press the key,the LED goes off and enters stop mode;
3. generate a rising edge on PA06 and the program exits stop mode;
4. the LED are toggled in 500ms intervals.
================================================================================
注意事项：

Notes:
================================================================================