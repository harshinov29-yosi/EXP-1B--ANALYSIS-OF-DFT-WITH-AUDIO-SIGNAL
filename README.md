# EXP-1B--ANALYSIS-OF-DFT-WITH-AUDIO-SIGNAL

**EXP 1 B : ANALYSIS OF DFT WITH AUDIO SIGNAL**

**AIM:**

To analyze audio signal by removing unwanted frequency.

**APPARATUS REQUIRED:**

PC installed with SCILAB/Python.

**PROGRAM:**

```
clc;
clear;
close;

// DFT ANALYSIS OF AUDIO SIGNAL

// Read audio file
[x, Fs] = wavread("audio.wav");

// Convert stereo signal into mono
if size(x,2) == 2 then
    x = (x(:,1) + x(:,2))/2;
end

// Calculate number of samples
N = length(x);

// Time duration
t = (0:N-1)/Fs;

// Display audio details
disp("Audio Sampling Frequency:");
disp(Fs);

disp("Total Number of Samples:");
disp(N);

disp("Audio Duration:");
disp(N/Fs);

// Calculate DFT using FFT
Y = fft(x);

// Calculate magnitude
M = abs(Y);

// Frequency calculation
freq = (0:N-1)*Fs/N;

// Extract positive frequencies
half = floor(N/2);

freq_pos = freq(1:half);
mag_pos = M(1:half);

// Calculate phase spectrum
P = atan(imag(Y), real(Y));
phase_pos = P(1:half);

// Plot results
scf(1);
clf();

subplot(3,1,1);
plot(t,x);
xtitle("Input Audio Signal","Time (s)","Amplitude");
xgrid();

subplot(3,1,2);
plot(freq_pos,mag_pos);
xtitle("DFT Magnitude Spectrum","Frequency (Hz)","Magnitude");
xgrid();
subplot(3,1,3);
plot(freq_pos,phase_pos);
xtitle("DFT Phase Spectrum","Frequency (Hz)","Phase (Radians)");
xgrid();

disp("Audio DFT Analysis Completed Successfully.");
```

**OUTPUT:**

<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/bad5729d-c91c-4919-9773-5aa2ebda3142" />
<img width="700" height="525" alt="image" src="https://github.com/user-attachments/assets/4e6fb872-a4db-49c1-a961-b50f42398951" />

**RESULTS**

Thus, the DFT analysis of the audio signal was successfully performed using Scilab. The audio signal was read, transformed into the frequency domain using FFT, and its magnitude and phase spectra were obtained.
