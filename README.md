# PHASE-MODULATION-AND-DEMODULATION-USING-SCILAB
AIM

To write a program for Phase Modulation and Demodulation using SCILAB and to observe and measure the phase deviation and modulation index.

APPARATUS REQUIRED

Computer with i3 Processor or higher
SCILAB Software

THEORY

Phase Modulation (PM) is a modulation technique in which the phase of the carrier signal is varied in accordance with the instantaneous amplitude of the modulating signal, while the amplitude of the carrier remains constant.

Phase Deviation (Δφ)

Phase deviation represents the maximum change in phase of the carrier signal.

Δφ = kp * Am

Where:

kp = Phase sensitivity (rad/volt)
Am = Amplitude of modulating signal
Modulation Index (mp)
mp = Δφ

For sinusoidal signals:

mp = kp * Am
PM Signal Equation
s(t) = Ac cos(2πfc t + kp m(t))

For sinusoidal modulating signal:

s(t) = Ac cos(2πfc t + mp sin(2πfm t))

Where:

Ac = Carrier amplitude
fc = Carrier frequency
fm = Modulating frequency
kp = Phase sensitivity
mp = Modulation index

ALGORITHM

Define parameters:
Sampling frequency Fs
Time duration T
Carrier frequency fc
Modulating frequency fm
Phase sensitivity kp
Generate signals:
m(t) = sin(2πfm t)
c(t) = cos(2πfc t)
PM Modulation:
s(t) = cos(2πfc t + kp * m(t))
PM Demodulation:
Differentiate the PM signal
Apply envelope detection:
|s(t)|
Use low-pass filter to recover the original signal
Plot all signals:
Modulating signal
Carrier signal
PM signal
Demodulated signal

PROCEDURE

Refer to the algorithm and write the SCILAB code.
Open SCILAB software.
Create a new script file.
Enter the program and save it.
Execute the code.
Debug errors if any and re-run.
Observe the generated waveforms.

# MODEL GRAPHS

<img width="1792" height="2560" alt="WhatsApp Image 2026-12-29 at 5 58 47 PM" src="https://github.com/user-attachments/assets/3b9e6207-406f-4c88-a04d-3505418a6592" />

# TABULATIONS

<img width="1577" height="2560" alt="WhatsApp Image 2026-12-29 at 5 57 23 PM" src="https://github.com/user-attachments/assets/4aaed48e-c818-4fa6-98b8-c1bd7a553379" />



# CALCULATIONS

<img width="1440" height="2560" alt="image" src="https://github.com/user-attachments/assets/e8db5c58-11a9-4e14-9b16-7f6a64eaac28" />
<img width="1483" height="2560" alt="WhatsApp Image 2026-12-29 at 5 58 11 PM" src="https://github.com/user-attachments/assets/00c148d0-8af7-420e-b8b8-59dfde75ac10" />


# RESULT

<img width="1689" height="2560" alt="WhatsApp Image 2026-12-29 at 5 59 16 PM" src="https://github.com/user-attachments/assets/3a306b12-7793-4b31-9754-8be7828ac07d" />


