# IIR-FILTER-DESIGN

# EXP 3 B: DESIGN OF LOW PASS CHEBYSHEV IIR FILTER USING BILINEAR TRANSFORMATION

# AIM: 

# To a design of low pass Chebyshev IIR filter using Bilinear Transformation.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
clc;
clear;
clf;

wp = input("Enter the pass band frequency (Radians) = ");
ws = input("Enter the stop band frequency (Radians) = ");
ap = input("Enter the pass band attenuation (dB) = ");
as = input("Enter the stop band attenuation (dB) = ");
T  = input("Enter the Value of sampling Time = ");

omegap = (2 / T) * tan(wp / 2);
omegas = (2 / T) * tan(ws / 2);
disp(omegap, "omegap = ");
disp(omegas, "omegas = ");

num_N = acosh(sqrt((10^(0.1 * as) - 1) / (10^(0.1 * ap) - 1)));
den_N = acosh(omegas / omegap);
N = num_N / den_N;
disp(N, "N = ");

N = ceil(N);
disp(N, "Round off value of N = ");

omegac = omegap / ((10^(0.1 * ap) - 1)^(1 / (2 * N)));
disp(omegac, "omegac = ");

epsilon = sqrt(10^(0.1 * ap) - 1);
disp(epsilon, "Epsilon = ");

[pols, gain] = zpch1(N, epsilon, omegac);
disp(gain, "Gain");
disp(pols, "Poles");

s = poly(0, 's');
Hs = gain / real(poly(pols, 's'));
disp(Hs, "Analog Low Pass Chebyshev Filter Transfer Function");

z = poly(0, 'z');
Hz = horner(Hs, (2 / T) * ((z - 1) / (z + 1)));
disp(Hz, "Digital LPF Transfer Function H(Z) = ");

[Hw, w] = frmag(Hz, 512);
plot(2 * w, abs(Hw));
xgrid();
xtitle("Frequency Response of Chebyshev IIR LPF", "Normalized Digital Frequency w", "Magnitude");



# CALCULATIONS:
<img width="647" height="1280" alt="BT11" src="https://github.com/user-attachments/assets/944458ee-b324-4c0d-8de7-40400f05d514" />
<img width="772" height="1280" alt="BT22" src="https://github.com/user-attachments/assets/60780c6f-91fe-4eec-817d-133e7e3ef2f3" />
<img width="704" height="1280" alt="BT33" src="https://github.com/user-attachments/assets/1a04fa3e-0a1a-4091-b804-a21c5cff349d" />
<img width="778" height="1280" alt="BT44" src="https://github.com/user-attachments/assets/07a9da5a-1966-4272-9f10-6556c77056dd" />
<img width="769" height="1280" alt="BT55" src="https://github.com/user-attachments/assets/f76e66a1-4c8b-42c0-b3c0-1d9199744de8" />


# OUTPUT: 
<img width="1280" height="663" alt="BT66" src="https://github.com/user-attachments/assets/c34075cb-474f-4f49-ac86-f8f50111daf2" />



# RESULT: 
Thus design of Chebyshev Low pass IIR filter waveforms were plotted and output was
verified.
