# STM32F767ZI
The project is based on the board STM32F767ZI nucleo. 


The pin PA15 is used as PWM, which is charging the supercapacitor 1F. 
The Supercapacitor is connected to the pin VBAT. 
The supercapacitor is keeping the real time clock running if power supply is not available. 
The used timer is TIM3 channel 3      AF2_TIM3_CH3 charge SCAP 

This timer is additionally triggering ADC 8bit conversions and saving them in FIFO buffer. After the buffer is full - after 16 measurements - 
the DMA transfers the results to a destination array in a burst mode DMA_MBURST_SINGLE. 






