# EXP 1 A : COMPUTATION OF DFT USING DIRECT AND FFT

# AIM: 
To obtain DFT and FFT of a given sequence in Scilab.

# To Obtain DFT and FFT of a given sequence in SCILAB. 

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
// DISCRETE FOURIER TRANSFORM 
```scilab

clc;
clear;
close;

// Input sequence
x = [1 2 3 4];
N = length(x);

// Direct DFT calculation
X = zeros(1,N);

for k = 0:N-1
    for n = 0:N-1
        X(k+1) = X(k+1) + x(n+1)*exp(-%i*2*%pi*k*n/N);
    end
end

// FFT calculation
Y = fft(x);

// Display results
disp("Direct DFT:");
disp(X);

disp("FFT:");
disp(Y);

// Graph plotting
n = 0:N-1;
k = 0:N-1;

scf(1);

subplot(3,2,1);
plot2d3(n,x);
xtitle("Input Sequence","n","x(n)");

subplot(3,2,2);
plot2d3(k,abs(X));
xtitle("Magnitude of DFT","k","Magnitude");

subplot(3,2,3);
plot2d3(k,atan(imag(X),real(X)));
xtitle("Phase of DFT","k","Phase");

subplot(3,2,4);
plot2d3(k,abs(Y));
xtitle("Magnitude of FFT","k","Magnitude");

subplot(3,2,5);
plot2d3(k,atan(imag(Y),real(Y)));
xtitle("Phase of FFT","k","Phase");

```

# OUTPUT: 
<img width="751" height="636" alt="image" src="https://github.com/user-attachments/assets/3e34b257-0f25-4b9d-8cb0-c972b3f4436e" />




# RESULT: 
Thus, the Discrete Fourier Transform (DFT) was computed successfully using both Direct and FFT methods in Scilab. The outputs obtained were identical.
