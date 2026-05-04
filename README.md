# General Purpose Timer (Input Capture Direct Mode)

### What this project is
This project is created to learn what the General Purpose Timer is,
its architecture and how it works. Learn how to configure this timer to Input
Capture Direct Mode, how to configure clock source as LSE and how to capture its signal to TIM2.
This project is developed according to online course [Mastering Microcontroller: Timers, PWM, CAN, Low Power(MCU2)](https://www.udemy.com/course/microcontroller-programming-stm32-timers-pwm-can-bus-protocol/learn) by Kiran Nayak (FastBit Embedded Brain Academy).

### What actually this program does
- configures HSI
- enables and configures LSE
- runs LSE signal over MCO1 (PA8)
- enables and configures TIM2 as general purpose timer
- configures PA0 as TIM2 input capture peripheral CH1
- captures LSE signal as TIM2 clock source in input capture direct mode over CH1

### How to measure TIM2 frequency
- connect MCO1 (PA8) and TIM2 input capture peripheral CH1 (PA0) with wire
- connect logic analyzer CH1 to TIM2's CH1 (PA0)
- run the signal
- measure it over PulseView (frequency must be near 32.768 kHz (LSE crystal oscillator))

![TIM2 PulseView Measure](images/Pasted%20image.png)

### Used devices
- MCU: **STM32F407VET6**
- CPU: **ARM Cortex-M4**
- Debugger: **WeAct 1.0**
- Logic Analyzer: **Saleae Logic 8-channel clone**

### Used software and documentation
- Programming Language: **C**
- Implementation: **HAL**
- IDE: **CLion**
- STM32 Project editor: **STM32CubeMX**
- Reference Manual: **RM0090**
- Analyzing tool: **PulseView**
