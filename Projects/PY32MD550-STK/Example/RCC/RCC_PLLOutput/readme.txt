================================================================================
                                样例使用说明
                             Sample Description
================================================================================
功能描述：
此样例配置系统时钟为PLL，并通过MCO1（PA8）引脚输出，PLL的输入时钟源选择HSI。

Function descriptions:
This sample configures the system clock as PLL and outputs it through the 
MCO1 (PA8) pin. The input clock source for the PLL is set to HSI.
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
2. 按下用户按键；
3. 用示波器监测PA8引脚上的频率，观察到和配置的PLL频率一致。

Example execution steps:
1.Compile and download the program to the MCU and run it.
2.Press the user button.
3.Use an oscilloscope to monitor the frequency on the PA8 pin and observes that
it matches the configured PLL frequency.
================================================================================
注意事项：

Notes:

================================================================================