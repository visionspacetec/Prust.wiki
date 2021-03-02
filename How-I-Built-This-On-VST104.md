
# How To Create This Project For Your Stm32 MCU
**Generating the C code.**
- Start a stm32 project (for example stm32 cube ide).
- Select your device.

You must configure the following;
- FreeRTOS with CMSIS v2 interface.
- a seperate FreeRTOS task defined externally.
- UART to communicate with Prust.
- Other peripherals you want to use.
- Configure timers

As an example for VST104 board I used Stm32CubeIde and did the following;
- Select stm32l496zg as mcu.
- Set async UART5
- From Middlewares > Interface > CMSIS_V2
- From the same page select Tasks and Queues and create a task called prustMain
- Set the task code generation output as external.
- Gave the highest priority.
- Since FreeRTOS uses SysTick used TIM6 for Sys mode.
- PC9 as GpioOutput labeled as USER1_EN
- PG15 as GpioOutput labeled as USER3_EN
- PG12 as GpioOutput labeled as USER4_EN
- PF13 as GpioOutput labeled as USER1_1
- PF15 as GpioOutput labeled as USER1_2
- PF12 as GpioOutput labeled as USER3_1
- PC5 as GpioAnalog and ADC1 in15 as USER4_4
  
All details about the configurations can be found on the *.ioc file but this is the general idea. When you try to build it it should not build because we have not defined the external function for the task named prustMain.   

**Rust Lib**  
Now we will switch to Rust as our OS will do when working, context switching between rust binary to c binary without knowing. You will need rust nightly. You can set it with ``rustup default nightly`` command. 

Write the Rust Crate.  
Create the shim file.  
Link the rust file.
Check out the IDE's link setting and link the rust staticlib.   
You can see more on [here](https://rust-embedded.github.io/book/interoperability/rust-with-c.html)