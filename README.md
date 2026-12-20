# EXP 3 : IIR-BUTTERWORTH-FITER-DESIGN

## AIM: 

 To design an IIR Butterworth filter  using SCILAB. 

## APPARATUS REQUIRED: 
PC installed with SCILAB. 

## PROGRAM (LPF): 

```
clc;
clear;
scf(1);
clf();

Fs = 8000;
Fc = 1000;
N = 4;

H = iir(N,"lp","butt",Fc/Fs,[0.1 0.1]);

[mag,fr] = frmag(H,1025);

plot(fr*Fs,mag,"b");
xtitle("Butterworth Low Pass Filter","Frequency (Hz)","Magnitude");
xgrid();

disp(H);
```

## PROGRAM (HPF): 
```
clc;
clear;
scf(2);
clf();

Fs = 8000;
Fc = 1000;
N = 4;

H = iir(N,"hp","butt",Fc/Fs,[0.1 0.1]);

[mag,fr] = frmag(H,1025);

plot(fr*Fs,mag,"b");
xtitle("Butterworth High Pass Filter","Frequency (Hz)","Magnitude");
xgrid();

disp(H);
```

## PROGRAM (BPF):
```
clc;
clear;
scf(3);
clf();

Fs = 8000;
F1 = 1000;
F2 = 2000;
N = 4;

H = iir(N,"bp","butt",[F1 F2]/Fs,[0.1 0.1]);

[mag,fr] = frmag(H,1025);

plot(fr*Fs,mag,"b");
xtitle("Butterworth Band Pass Filter","Frequency (Hz)","Magnitude");
xgrid();

disp(H);
```

## PROGRAM (BSF):
```

clc;
clear;
scf(4);
clf();

Fs = 8000;
F1 = 1000;
F2 = 2000;
N = 4;

H = iir(N,"sb","butt",[F1 F2]/Fs,[0.1 0.1]);

[mag,fr] = frmag(H,1025);

plot(fr*Fs,mag,"b");
xtitle("Butterworth Band Stop Filter","Frequency (Hz)","Magnitude");
xgrid();

disp(H);
```
## OUTPUT (LPF) : 
<img width="1917" height="1052" alt="image" src="https://github.com/user-attachments/assets/d4d7b2d8-0c4c-455a-9a3e-6fe347a4b611" />


## OUTPUT (HPF) :
<img width="1917" height="1052" alt="image" src="https://github.com/user-attachments/assets/52e77c03-dc39-4983-a22d-d3f833017182" />


## OUTPUT (BPF) : 
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/a069134b-9b28-4ed8-9355-5076078b8b19" />


## OUTPUT (BSF) : 
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/1f8ca80a-493d-48e5-b67c-aed63076278a" />

## RESULT: 
Thus, the IIR Butterworth low-pass, high-pass, band-pass and band-stop filters were designed, and their magnitude responses were numerically verified. The gain at each cutoff frequency was approximately −3 dB.
