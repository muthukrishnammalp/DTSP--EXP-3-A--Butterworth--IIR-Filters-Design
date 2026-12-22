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
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/68a3a01d-d318-4c9f-b10d-af985b2c259e" />


## OUTPUT (HPF) :
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/978ba011-a1f1-4c5e-a2f8-184f1b34ad43" />


## OUTPUT (BPF) : 
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/9635ed4d-8f71-4e11-a24d-98d554ef2e3e" />


## OUTPUT (BSF) : 
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/59cfef88-a4f8-4f69-8a52-b75f5839e810" />

## RESULT: 
Thus, the IIR Butterworth low-pass, high-pass, band-pass and band-stop filters were designed, and their expected magnitude responses were obtained.
