Turning on compiler optimizations resulted in every other tx packet getting stuck, looks like it was this issue:

https://community.st.com/s/question/0D50X00009Xkgff/stm32f746-ethernet-dma-transmit-problem

Fixed with:

https://docs.rs/cortex-m/0.5.8/cortex_m/asm/fn.dsb.html
