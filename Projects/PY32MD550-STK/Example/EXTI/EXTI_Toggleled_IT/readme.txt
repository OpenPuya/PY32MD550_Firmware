================================================================================
                                样例使用说明
                             Sample Description
================================================================================
功能描述：
此样例演示了GPIO外部中断功能，按键（PA12）引脚上的每一个上升沿都会产生中断，中断
函数中LED灯会翻转一次。

Function descriptions:
This example demonstrates the GPIO external interrupt function, where each
rising edge on the key (PA12) pin generates an interrupt, and the LED light
in the interrupt function flips once.

================================================================================
测试环境：
测试用板：PY32MD550_STK
MDK版本： 5.28
IAR版本： 9.20
GCC版本：GNU Arm Embedded Toolchain 10.3-2021.10

Test environment:
Test board: PY32MD550_STK
MDK Version: 5.28
================================================================================
使用步骤：
1. 编译下载程序到MCU，并运行；
2. 每按一次用户按键，观察到LED翻转一次；

Example execution steps:
1.Compile and download the program to MCU and run it;
2.Observe the LED flipping once every time the user presses the button;

================================================================================
注意事项：

Notes:

================================================================================