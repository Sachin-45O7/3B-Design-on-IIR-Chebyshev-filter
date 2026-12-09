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
<img width="647" height="1280" alt="BT11" src="https://github.com/user-attachments/assets/5051d65b-b96d-461d-b360-99303dd1acb3" />
<img width="772" height="1280" alt="BT22" src="https://github.com/user-attachments/assets/5e86be35-29f2-42a7-ab16-38363c0c4d4e" />
<img width="704" height="1280" alt="BT33" src="https://github.com/user-attachments/assets/54238ad4-3763-4a42-b1d7-15d9c323568f" />
<img width="778" height="1280" alt="BT44" src="https://github.com/user-attachments/assets/21697820-f6a5-4407-9a5f-bdfcf9b657e5" />
<img width="769" height="1280" alt="BT55" src="https://github.com/user-attachments/assets/3e2e9fda-c8a9-4ea7-969f-9000b9516975" />


# OUTPUT: 
<img width="1280" height="663" alt="BT66" src="https://github.com/user-attachments/assets/12f42699-3c89-472e-9ba2-b6c73eb95abf" />



# RESULT: 
Thus design of Chebyshev Low pass IIR filter waveforms were plotted and output was
verified.
