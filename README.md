This project focuses on the design, simulation, and partial hardware implementation of an analog signal processing interface, developed for the Analog Integrated Circuits Systems course. The system processes a differential input signal through multiple analog stages, performing amplification, filtering, gain control, and signal rectification.

The interface is composed of four cascaded stages, each responsible for a specific signal-conditioning task:

Stage 1 – Instrumentation Amplifier

The first stage is a three-op-amp instrumentation amplifier designed to amplify a small differential voltage signal. It provides high input impedance and good common-mode rejection while achieving a linear gain of 7. The stage was analyzed in terms of gain, bandwidth, CMRR, PSRR, slew rate, and signal linearity.

Stage 2 – Low-Pass Analog Filter

The second stage is a low-pass filter implemented using a KHN topology with three operational amplifiers. The filter has:

unity gain in the passband

cutoff frequency around 10 kHz

quality factor Q = 1.41

This stage removes high-frequency noise and prepares the signal for further processing.

Stage 3 – Programmable Gain Amplifier (PGA)

The third stage implements a non-inverting programmable gain amplifier with multiple selectable gain levels. The gain can be adjusted in four steps (5 dB, 7 dB, 9 dB, 11 dB) using a resistor network controlled by a multiplexer. This stage allows dynamic control of signal amplification depending on the input amplitude.

Stage 4 – Precision Full-Wave Rectifier

The final stage is a precision full-wave rectifier built with operational amplifiers and diodes. It converts the AC input signal into a rectified output while maintaining linear amplification with a gain of 2.

Simulation and Analysis

The circuit was designed and analyzed in LTspice, where each stage was characterized using multiple analyses, including:

DC operating point analysis (DCOP)

AC frequency response

Transient analysis

Total Harmonic Distortion (THD) evaluation

Hardware Implementation

The main stages of the circuit were also implemented on a breadboard using the OP482 operational amplifier and tested with the ADALM2000 measurement module and the Scopy software environment. Practical measurements highlighted differences between simulation and real hardware caused by component tolerances, breadboard parasitic effects, and power supply limitations.

Project Outcome

The project demonstrates the complete development workflow of an analog signal processing system, from theoretical design and simulation to practical implementation and testing. It highlights both the advantages of simulation tools and the challenges encountered when implementing analog circuits in real hardware environments.
