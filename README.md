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
x = [1 2 3 4];
N = length(x);

X_direct = zeros(1,N);

for k = 0:N-1
    for n = 0:N-1
        X_direct(k+1) = X_direct(k+1) + x(n+1)*exp(-%i*2*%pi*k*n/N);
    end
end

X_fft = fft(x);

disp("DFT using Direct Method:");
disp(X_direct);

disp("DFT using FFT Method:");
disp(X_fft);
```

# OUTPUT: 
<img width="1025" height="606" alt="image" src="https://github.com/user-attachments/assets/8d188c22-ebf6-4611-8d12-7f6f34e5be12" />



# RESULT: 
Thus, the Discrete Fourier Transform (DFT) was computed successfully using both Direct and FFT methods in Scilab. The outputs obtained were identical.
