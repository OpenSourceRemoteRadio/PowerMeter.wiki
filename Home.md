# Welcome to the PowerMeter wiki!
# Update in progress
# Overview

Power meter is used to monitor the power of the signals transmitted or received in a radio. Power meter is implemented in the Downlink or Uplink line up at different points so that the power level of the signal is checked and maintained at the desired level using a gain block. The peak to average power (PAPR) can be calculated using power meter. For this the power meter has a peak detector block and an accumulator block.

![Block Diagram](https://github.com/OpenSourceRemoteRadio/PowerMeter/blob/master/doc/images/main_block.jpg)

## Interface Specification

Refer the interface specification and description given below.

![Interface Diagram](https://github.com/OpenSourceRemoteRadio/PowerMeter/blob/master/doc/images/interface.jpg)

![Interface Specification](https://github.com/OpenSourceRemoteRadio/PowerMeter/blob/master/doc/images/interface_des.jpg)

## I Q Splitter

Refer the block diagram of IQ splitter

![IQ splitter](https://github.com/OpenSourceRemoteRadio/PowerMeter/blob/master/doc/images/iq_splitter.jpg)

Input for Power meter IP is 32 bit IQ concatenated data. IQ concatenated data is split in to I and Q in IQ splitter block. Instantaneous value of power can be found out by the formula I2+Q2.. I component and Q component from the IQ splitter block output is squared by multiplier block. I2 component and Q2 components are added and I2+Q2. Is derived to find the instantaneous power value.

## Peak Detector Block

The highest peak in a signal is detected using peak detector. Refer the following block diagram.

![Peak Detector](https://github.com/OpenSourceRemoteRadio/PowerMeter/blob/master/doc/images/peak_detector.jpg)

Peak detector block has a comparator logic which compares each sample with the previous sample. If the current input sample is greater than the previous sample value, the current sample value is latched to the output. On the other hand, the previous value is retained as the highest peak. This will be compared with the next input sample and the process continues.
For a period of 1 ms, the comparison process is carried out and the maximum value will be latched as the peak at the peak detector output. Every one millisecond the process reinitializes. Peak detector output is stored in a register location. This can be accessed by external source like HPS

## Accumulator

Block diagram for accumulator is given below.

![Accumulator](https://github.com/OpenSourceRemoteRadio/PowerMeter/blob/master/doc/images/accumulator.jpg)

Accumulator is implemented by an AddSLoad block and latch. Accumulator simply adds each sample value and accumulates the results. AddSLoad block is used to implement the accumulator block so that once in 1 ms, the accumulator gets cleared. Every instance input sample is added with the accumulated value and latched. The addSload block output is the sum of two inputs, when the ‘s’ value is low. When ‘s’ is high, value at the input port ‘v’ is driven to the output of AddSload block. In the current implementation, input port ‘s’ is tied to ‘pulse_1ms’ signal. Every 1 ms once a pulse arrives at ‘s’ input and the output AddSload block is cleared, since a constant zero value is given at the ‘v’ input. The output of the accumulator is also stored in a memory location, which can be read out by HPS or Nios.

## Tools and Tool versions used in developing this design

* Quartus, 16.1.0 build 196
* DSP Builder, 16.1.0
* Matlab, R2016a

## Resource usage

The resource usage for the various DSPBA design blocks targeted to Arria 10, 10AS066N2F40I1SGES is

| Resource | Resource usage |
| --------------------- | --------------------- |
| Logic Utilization (In ALMs) | 376 |
| Registers - Total | 1039 |
| Total DSP blocks | 1 |
| M20K blocks | 0 |
| Block memory bits | 0 |


## FMAX

| Clock domains | Fmax(MHz) | Target frequency |
| ------------------ | ------------------ | ------------------ |
| Power meter block | 652.74 MHz | 491.52 MHz |

## System Integration

![System Integration](https://github.com/OpenSourceRemoteRadio/PowerMeter/blob/master/doc/images/sys_integration.jpg)

HPS loads the 32-bit input data stream to the patter buffer FIFO. Pattern buffer output is looped back and captured at the capture buffer. This data is fed to the power meter block. Power meter splits the I and Q components from input data and finds the peak and average power values and stores in register locations. This could be read and Peak to Average Ratio of power could be computed in HPS.
