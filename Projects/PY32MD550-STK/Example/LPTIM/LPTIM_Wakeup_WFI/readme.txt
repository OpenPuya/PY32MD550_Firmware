================================================================================
                                样例使用说明
                             Sample Description
================================================================================
功能描述：
此样例演示了LPTIM连续模式中断唤醒STOP模式。

Function descriptions:
This example demonstrates the LPTIM continuous mode interrupt wake-up STOP mode.
================================================================================
测试环境：
测试用板：PY32MD550_STK
MDK版本： 5.28

Test environment:
Test board: PY32MD550_STK
MDK Version: 5.28
================================================================================
使用步骤：
1. 编译并下载程序到MCU，并运行。
2. 按下按键进入STOP模式。
3. 199毫秒后唤醒STOP模式并循环进入STOP模式再唤醒。
4. LED等每隔199毫秒翻转一次；

Example execution steps:
1. Compile and download the program to the MCU and run it.
2. Press the button to enter STOP mode.
3. After 199 milliseconds, wake up from STOP mode and repeat the process of 
   entering STOP mode and waking up.
4. LEDs flip every 199 milliseconds.
================================================================================
注意事项：

Notes:

================================================================================