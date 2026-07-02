================================================================================
                                样例使用说明
                             Sample Description
================================================================================
功能描述：
此样例演示了COMP比较器轮询功能，PA1作为比较器正端输入，32/64VREFBUF作为比较器负端输
入，当PA1的电压大于32/64VREFBUF电压时，LED灯亮，小于32/64VREFBUF电压时,LED灯灭。

Function descriptions:
This example demonstrates the interrupt function of the COMP comparator, with PA1
as the positive input and 32/64VREFBUF as the negative input. When the voltage of PA1
is greater than 32/64VREFBUF voltage, the LED lights up, and when it is less than 
32/64VREFBUF voltage, the LED lights up.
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
2. 配置PA1输入1.03V电压，LED灯亮
3. 配置PA1输入1.02V电压, LED灯灭

Example execution steps:
1.Compile and download the program to MCU and run it;
2.Configure PA1 input voltage of 1.03V, LED light on
3.Configure PA1 input voltage of 1.02V, LED light off
================================================================================
注意事项：

Notes:
================================================================================