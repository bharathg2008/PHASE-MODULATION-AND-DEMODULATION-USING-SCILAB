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

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/bc9f68cb-25f2-4098-bea9-5fb806fc54f0" />


# TABULATIONS

<img width="852" height="1406" alt="WhatsApp Image 2026-12-28 at 11 42 42 PM" src="https://github.com/user-attachments/assets/3bc4d9ef-8fea-42f6-a4f0-0a781a29e35f" />


# CALCULATIONS

<img width="1050" height="1600" alt="WhatsApp Image 2026-12-28 at 11 42 50 PM" src="https://github.com/user-attachments/assets/572832e1-0321-4944-ac08-b8d7a5deadcc" />

<img width="799" height="1600" alt="WhatsApp Image 2026-12-28 at 11 43 04 PM" src="https://github.com/user-attachments/assets/f3aac8c2-c113-4bcf-ab0a-85516d21f27d" />

# MARK SPLIT UP

<img width="1600" height="970" alt="WhatsApp Image 2026-12-28 at 11 43 17 PM" src="https://github.com/user-attachments/assets/5c61f758-d1ef-4e0f-a9c3-636c5859dcc3" />



# RESULT

<img width="1600" height="651" alt="WhatsApp Image 2026-12-28 at 11 43 30 PM" src="https://github.com/user-attachments/assets/242c1238-67d0-4510-ba29-3a45e7bd0e74" />


