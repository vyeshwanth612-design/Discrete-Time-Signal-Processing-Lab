# EXP 1 B :  ANALYSIS OF DFT WITH AUDIO SIGNAL

# AIM: 

  To analyze audio signal by removing unwanted frequency. 

# APPARATUS REQUIRED: 
   
   PC installed with SCILAB/Python. 

# PROGRAM: 

```scilab

// EXPERIMENT 1B: ANALYSIS OF DFT WITH AUDIO SIGNAL

clc;
clear;
close;

// Step 1: Generate audio signal
Fs = 10000;
N = 1000;
t = (0:N-1)/Fs;

x = sin(2*%pi*500*t) + 0.5*sin(2*%pi*4000*t);

// Step 2: Calculate DFT
X = fft(x);

// Step 3: Frequency axis
f = (0:N-1)*Fs/N;

// Step 4: Apply Low Pass Filter
fc = 1000;
Xf = X;

for k = 1:N
    if f(k) > fc & f(k) < Fs-fc then
        Xf(k) = 0;
    end
end

// Step 5: Calculate IDFT
y = real(ifft(Xf));

// Step 6: Display original audio signal
scf(0);
clf();

subplot(3,1,1);
plot(t(1:200), x(1:200));
xtitle("Original Audio Signal", "Time (seconds)", "Amplitude");
xgrid();

// Step 7: Display DFT spectrum
subplot(3,1,2);
plot(f(1:N/2), abs(X(1:N/2))/N);
xtitle("DFT Frequency Spectrum", "Frequency (Hz)", "Magnitude");
xgrid();

// Step 8: Display filtered audio signal
subplot(3,1,3);
plot(t(1:200), y(1:200));
xtitle("Filtered Audio Signal", "Time (seconds)", "Amplitude");
xgrid();

// Final result
disp("DFT Analysis Completed Successfully");

```
# OUTPUT: 

1.original audio signal:

<img width="717" height="196" alt="image" src="https://github.com/user-attachments/assets/f2e393aa-5cd7-4a50-bc98-656c8914968e" />

2.DFT frequency spectrum:

<img width="698" height="197" alt="image" src="https://github.com/user-attachments/assets/51323800-1ca0-4bd0-8aa7-aae66a694e05" />

3.filtered audio signal:

<img width="722" height="195" alt="image" src="https://github.com/user-attachments/assets/8545fc04-a354-48e6-9e16-9589bab3849f" />


# RESULTS
Thus, the audio signal was successfully analyzed using DFT. Unwanted high-frequency components were removed using a low-pass filter, and the filtered signal was reconstructed using IDFT.
