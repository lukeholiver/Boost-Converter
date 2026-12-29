# Boost-Converter
Boost Converter built with a 555 timer, designed in KiCAD, with full bringup and validation with a AD3.


# ECE 2300 Final Project Report

**Jake Woodside, Luke Oliver, Dylan Gorecki** — 12/07/2026

## 1 Introduction

### 1.1 Boost converter

A boost converter is a DC to DC power converter that outputs a voltage higher than its source voltage by decreasing the output current. This is useful for applications that require a higher voltage than can be reasonably provided directly by a battery or voltage source, such as a defibrillator.

### 1.2 Project details

![Boost converter circuit schematic](images/fig1-schematic.png)

*Figure 1: Boost Converter Circuit Schematic*

![Boost converter circuit layout](images/fig2-pcb-layout.png)

*Figure 2: Boost Converter Circuit Layout*

For this project, we built a working boost converter by designing a circuit schematic, calculating component values, laying out the circuit, and bringing up the board using components from our lab kit. To build the boost converter, a 555 timer wired as an astable oscillator drives a pulse-width modulated (PWM) signal to a MOSFET. When switched on, the MOSFET shorts the inductor to ground, building energy in the inductor's magnetic field. When the MOSFET is turned off, the inductor's energy is released through a diode into an output capacitor that raises the voltage above the 5 V power supply. The inductor's voltage adds to the input voltage, which boosts the output of the supply. The capacitor smooths the output voltage across a resistor and LED.

## 2 Analytical Model

### 2.1 Inductor Charge Time Calculation

The current supplied to the load is

```math
I_{Load} = \frac{V_{out} - V_{LED}}{R_4} = \frac{12\,\text{V} - 2\,\text{V}}{2200\,\Omega} = 4.545\,\text{mA} \tag{1}
```

The total power drawn from the 12 V output is

```math
P_{Load} = V_{out} I_{Load} = 12\,\text{V}(4.545\,\text{mA}) = 54.55\,\text{mW} \tag{2}
```

The energy consumed by the load during one complete PWM period is

```math
E_{Load} = P_{Load} T = (54.55\,\text{mW})(2\,\text{ms}) = 109.1\,\mu\text{J} \tag{3}
```

Therefore

```math
E_{Load} = 109.1\,\mu\text{J} \tag{4}
```

The energy stored in the inductor is

```math
E_L = \frac{1}{2} L I_{max}^2 \tag{5}
```

If $`E_L > E_{Load}`$, then

```math
I_L = \sqrt{\frac{2E_{Load}}{L}} = \sqrt{\frac{2(109.1\,\mu\text{J})}{33\,\text{mH}}} = 81.31\,\text{mA} \tag{6}
```

The differential equation of the current through the boost converter with the switch ON is:

```math
V_{in} - V_{DS} - R_L i_L - L\frac{di_L}{dt} = 0 \tag{7}
```

Where $`V_{DS}`$ is the voltage drop across the MOSFET from drain to source:

```math
v_{DS} = (v_{GS} - V_t) + \frac{1}{R_D K_n} - \sqrt{\left[(v_{GS} - V_t) + \frac{1}{R_D K_n}\right]^2 - \frac{2V_{DD}}{R_D K_n}} \tag{8}
```

where $`V_t = 1.824\,\text{V}`$, $`K_n = 0.1233\,\text{A V}^{-2}`$, $`V_{DD} = 5\,\text{V}`$, $`v_{GS} = 5\,\text{V}`$, and $`R_D = R_L = 55.4\,\Omega`$. The negative root is taken, as the positive root yields $`v_{DS} > V_{DD}`$.

First,

```math
\frac{1}{R_D K_n} = \frac{1}{(55.4\,\Omega)(0.1233\,\text{A V}^{-2})} = 0.1464\,\text{V} \tag{9}
```

so

```math
(v_{GS} - V_t) + \frac{1}{R_D K_n} = (5\,\text{V} - 1.824\,\text{V}) + 0.1464\,\text{V} = 3.3224\,\text{V} \tag{10}
```

and

```math
\frac{2V_{DD}}{R_D K_n} = 2(5\,\text{V})(0.1464\,\text{V}) = 1.4640\,\text{V}^2 \tag{11}
```

Substituting,

```math
v_{DS} = 3.3224\,\text{V} - \sqrt{(3.3224\,\text{V})^2 - 1.4640\,\text{V}^2} = 3.3224\,\text{V} - 3.0943\,\text{V} = 0.2281\,\text{V} \tag{12}
```

Rearranging gives the following differential equation:

```math
L\frac{di_L}{dt} + R_L i_L = V_{in} - V_{DS} \tag{13}
```

The general solution is

```math
i_L(t) = \frac{V_{in} - V_{DS}}{R_L} + \left(I_{\min} - \frac{V_{in} - V_{DS}}{R_L}\right) e^{-\frac{R_L}{L}t} \tag{14}
```

where

```math
I_{\min} = 0\,\text{A} \tag{15}
```

Therefore,

```math
i_L(t) = \frac{V_{in} - V_{DS}}{R_L}\left(1 - e^{-\frac{R_L}{L}t}\right) \tag{16}
```

The maximum inductor current occurs at the end of the ON interval:

```math
I_{\max} = \frac{V_{in} - V_{DS}}{R_L}\left(1 - e^{-\frac{R_L}{L}t_{on}}\right) = 81.31\,\text{mA} \tag{17}
```

Rearranging the equation to solve for $`t_{on}`$:

```math
t_{on} = -\frac{L}{R_L}\ln\left(1 - I_{\max}\left(\frac{R_L}{V_{in} - V_{DS}}\right)\right) \tag{18}
```

```math
t_{on} = -\frac{33\,\text{mH}}{55.4\,\Omega}\ln\left(1 - 81.31\,\text{mA}\left(\frac{55.4\,\Omega}{5\,\text{V} - 0.2281\,\text{V}}\right)\right) \tag{19}
```

```math
t_{on} = 1.717\,\text{ms} \tag{20}
```

Therefore, the charge time of the inductor must be equal to or greater than 1.717 ms.

### 2.2 R3 & C2 Calculations

$`R_2`$, $`R_3`$, and $`C_2`$ control the PWM signal from the 555 timer. $`R_2`$ is a potentiometer with a variable resistance between 0 Ω and 10k. The duty cycle should fall between 50% and 90%.

To begin, we find an equation for the charging cycle $`T_{on}`$.

```math
V(t) = V(\infty) + (V(0) - V(\infty))e^{-\frac{t}{RC}} \tag{21}
```

```math
\frac{2}{3}V_{cc} = V_{cc} + \left(\frac{1}{3}V_{cc} - V_{cc}\right)e^{-\frac{t}{RC}} \tag{22}
```

```math
\frac{2}{3} = 1 + \left(\frac{1}{3} - 1\right)e^{-\frac{t}{RC}} \tag{23}
```

```math
\frac{1}{3} = \frac{2}{3}e^{-\frac{t}{RC}} \tag{24}
```

```math
\frac{1}{2} = e^{-\frac{t}{RC}} \tag{25}
```

```math
-\frac{t}{RC} = \ln\left(\frac{1}{2}\right) \tag{26}
```

```math
t_{on} = 0.693(RC) = 0.693(R_2 + R_3)C_2 \tag{27}
```

Next, we find an equation for the discharge cycle $`T_{off}`$.

```math
V(t) = V(\infty) + (V(0) - V(\infty))e^{-\frac{t}{RC}} \tag{28}
```

```math
\frac{1}{3}V_{cc} = 0 + \left(\frac{2}{3}V_{cc} - 0\right)e^{-\frac{t}{RC}} \tag{29}
```

```math
\frac{1}{3} = \frac{2}{3}e^{-\frac{t}{RC}} \tag{30}
```

```math
\frac{1}{2} = e^{-\frac{t}{RC}} \tag{31}
```

```math
-\frac{t}{RC} = \ln\left(\frac{1}{2}\right) \tag{32}
```

```math
t_{off} = 0.693(RC) = 0.693(R_3)C_2 \tag{33}
```

Now we can calculate $`T_{total}`$ and write an equation for the duty cycle.

```math
t_{total} = t_{on} + t_{off} \tag{34}
```

```math
t_{total} = 0.693(R_2 + 2R_3)C_2 \tag{35}
```

```math
D = \frac{t_{on}}{t_{total}} = \frac{R_2 + R_3}{R_2 + 2R_3} \tag{36}
```

Next, we can solve for $`T_{total}`$ based on a frequency of 500 Hz

```math
T_{total} = \frac{1}{f} = \frac{1}{500\,\text{Hz}} = 2\,\text{ms} \tag{37}
```

Using the calculated value for $`T_{on}`$ and $`T_{total}`$, we can calculate our duty cycle as

```math
D = \frac{1.717\,\text{ms}}{2\,\text{ms}} = 85.85\% \tag{38}
```

Setting $`C_2 = 0.47\,\mu\text{F}`$ and $`R_2 = 5\,\text{k}\Omega`$, the duty cycle equation can be rearranged to solve for $`R_3`$.

```math
R_3 = \frac{(1 - D)R_2}{2D - 1} = \frac{(1 - 0.8585)(5\,\text{k}\Omega)}{2(0.8585) - 1} \tag{39}
```

```math
R_3 = 980.75\,\Omega \tag{40}
```

Using values from our lab kit, $`R_2`$, $`R_3`$, $`C_2`$ are the following:

```math
R_2 = 5\,\text{k}\Omega \tag{41}
```

```math
R_3 = 1\,\text{k}\Omega \tag{42}
```

```math
C_2 = 0.47\,\mu\text{F} \tag{43}
```

Using these values for $`R_2`$, $`R_3`$, $`C_2`$, the actual time of $`t_{on}`$ becomes

```math
t_{on} = 0.693(R_2 + R_3)C_2 = 0.693(1\,\text{k}\Omega + 5\,\text{k}\Omega)(0.47\,\mu\text{F}) \tag{44}
```

```math
t_{on} = 1.954\,\text{ms} \tag{45}
```

Additionally, using these values for $`R_2`$, $`R_3`$, $`C_2`$, the frequency is

```math
f = \frac{1}{T_{total}} = \frac{1}{0.693(R_2 + 2R_3)C_2} = \frac{1}{0.693(5\,\text{k}\Omega + 2(1\,\text{k}\Omega))0.47\,\mu\text{F}} \tag{46}
```

```math
f = 438.60\,\text{Hz} \tag{47}
```

This is lower than our target frequency, but sufficient for our purposes.

### 2.3 C3 Calculation

The capacitor $`C_3`$ supplies energy to the load to boost the voltage when the inductor is charging. As such, the energy stored in $`C_3`$ must be sufficient to allow for a variation in the voltage equal to or less than 1% of the desired load voltage: $`\Delta V \le 0.12\,\text{V}`$.

```math
\Delta V = \frac{Q}{C_3} = \frac{I_{Load}t_{on}}{C_3} \tag{48}
```

The current supplied to the load is

```math
I_{Load} = \frac{V_{out} - V_{LED}}{R} = \frac{12\,\text{V} - 2\,\text{V}}{2200\,\Omega} = 4.545\,\text{mA} \tag{49}
```

With the known load current, the necessary capacitance can be calculated

```math
C_3 = \frac{I_{Load}t_{on}}{\Delta V} = \frac{(4.545\,\text{mA})(1.954\,\text{ms})}{0.12\,\text{V}} = 74\,\mu\text{F} \tag{50}
```

Using values from our lab kit:

```math
C_3 = 100\,\mu\text{F} \tag{51}
```

### 2.4 Inductor Energy Calculation

Using the derived equation for the maximum inductor current from Section 2.1

```math
I_{\max} = \frac{V_{in} - V_{DS}}{R_L}\left(1 - e^{-\frac{R_L}{L}t_{on}}\right) \tag{52}
```

the inductor energy can be calculated from the inductor charging time $`t_{on} = 1.954\,\text{ms}`$.

```math
I_{\max} = \frac{5\,\text{V} - 0.2281\,\text{V}}{55.4\,\Omega}\left(1 - e^{-\frac{55.4\,\Omega}{33\,\text{mH}}(1.954\,\text{ms})}\right) = 82.9\,\text{mA} \tag{53}
```

With the maximum inductor current, we can calculate the inductor energy

```math
E_L = \frac{1}{2}LI_{max}^2 = \frac{1}{2}(33\,\text{mH})(82.9\,\text{mA})^2 = 113.4\,\mu\text{J} \tag{54}
```

The inductor energy ($`E_L = 113.4\,\mu\text{J}`$) is greater than the energy required by the load ($`E_{Load} = 109.1\,\mu\text{J}`$). Therefore, the input has sufficient energy to power the boost converter.

### 2.5 Analytical Summary

*Table 1: Analytical Design Calculations*

| Parameter | Symbol | Calculated Value |
|---|:---:|:---:|
| Input voltage | $`V_{in}`$ | 5 V |
| Output voltage | $`V_{out}`$ | 12 V |
| Load current | $`I_{Load}`$ | 4.545 mA |
| Load power | $`P_{Load}`$ | 54.55 mW |
| Load energy per period | $`E_{Load}`$ | 109.1 µJ |
| Required maximum inductor current | $`I_{max}`$ | 81.31 mA |
| Minimum inductor charging time | $`t_{on}`$ | 1.717 ms |
| Target switching frequency | $`f`$ | 500 Hz |
| Target switching period | $`T_{total}`$ | 2 ms |
| Required duty cycle | $`D`$ | 85.85 % |
| Calculated timing resistance | $`R_3`$ | 980.75 Ω |
| Minimum output capacitance | $`C_3`$ | 74 µF |

## 3 Numerical Model

### 3.1 KiCad Model

![KiCad schematic](images/fig3-kicad-schematic.png)

*Figure 3: KiCad Schematic*

As seen in Figure 3, the final schematic that was used is the same as the original template, but with values from the analytical solutions for $`C_2`$, $`C_3`$, and $`R_3`$.

### 3.2 Simulation Results

![Simulated output voltage](images/fig4-sim-vout.png)

*Figure 4: Graph of simulated* $`V_{out}`$

![Simulated output voltage ripple](images/fig5-sim-vout-ripple.png)

*Figure 5: Graph of* $`V_{out}`$ *Ripple*

![Simulated PWM signal](images/fig6-sim-vpwm.png)

*Figure 6: Graph of simulated* $`V_{pwm}`$

These simulation results deviate somewhat from the desired outcome. The simulated $`V_{out}`$ is approximately 6% larger than our target and experimental results. This is likely due to the simulation using idealized and simplified parts, with additional losses decreasing the physical circuit's output.

Specifically, Figure 4 shows $`V_{out}`$ asymptotically approaching about 12.7 V, with a small output ripple present. The output reaches its asymptote at around t = 0.7 s.

Figure 6 shows $`V_{pwm}`$, with a period of T = 1.97 ms, which would give a frequency of 507.61 Hz, which is about 1.52% higher than our desired frequency of 500 Hz.

## 4 Experimental Model

### 4.1 Assembled PCB

The boost converter was assembled on the PCB shown in Figure 7, using the component values listed in Table 2. The PWM signal and output voltage were measured with an oscilloscope at the $`V_{pwm}`$ test header (J1) and the $`V_{out}`$ test header (J2), respectively. The potentiometer $`R_2`$ was adjusted until the output met the 12 V specification at a switching frequency of approximately 500 Hz. The illuminated LED ($`D_2`$) confirms that the converter is supplying the load.

![Assembled boost converter PCB](images/fig7-assembled-pcb.jpg)

*Figure 7: Assembled and soldered boost converter PCB under test.*

*Table 2: Selected Component Values*

| Component | Selected Value |
|:---:|:---:|
| $`L`$ | 33 mH |
| $`R_2`$ | 5 kΩ |
| $`R_3`$ | 1 kΩ |
| $`C_2`$ | 0.47 µF |
| $`C_3`$ | 100 µF |

### 4.2 PWM Signal Measurement

Figure 8 shows the measured 555 timer output. The oscilloscope measurements report a period of 1.996 ms, corresponding to a frequency of 500.89 Hz, with a pulse width of 1.681 ms and a duty cycle of 84.22 %. The signal switches between approximately 0 V and 4.4 V.

![Measured PWM signal](images/fig8-measured-pwm.png)

*Figure 8: Measured PWM signal.*

### 4.3 Output Voltage Measurement

Figure 9 shows the measured output voltage across the load. The output varies between a minimum of 11.95 V and a maximum of 12.05 V, giving a peak-to-peak ripple of 97.36 mV. The ripple repeats approximately every 2 ms, matching the PWM period: the voltage rises sharply when the inductor releases its energy to $`C_3`$, then decays linearly as $`C_3`$ supplies the load while the inductor charges.

![Measured output voltage](images/fig9-measured-vout.png)

*Figure 9: Measured output voltage.*

## 5 Results

The specification requires a minimum output of 12 V within 1 %, with a PWM frequency of approximately 500 Hz and a duty cycle between 50 % and 90 %. Table 3 compares the measured values to these requirements and to the analytical design values.

*Table 3: Experimental Results Compared to Required and Analytical Values*

| Parameter | Required | Analytical | Measured |
|---|:---:|:---:|:---:|
| Frequency $`f`$ | 500 Hz | 438.60 Hz | 500.89 Hz |
| Period $`T_{total}`$ | 2 ms | 2.280 ms | 1.996 ms |
| ON time $`t_{on}`$ | – | 1.954 ms | 1.681 ms |
| Duty cycle $`D`$ | 50 % to 90 % | 85.70 % | 84.22 % |
| Minimum $`V_{out}`$ | ≥ 11.88 V | 12.70 V | 11.95 V |
| Maximum $`V_{out}`$ | ≤ 12.12 V | 12.79 V | 12.05 V |
| Ripple $`\Delta V`$ | ≤ 0.12 V | ≤ 0.12 V | 97.36 mV |

## 6 Discussion & Conclusion

All measured values are within given design constraints; the frequency and period are within 1% of our required values. The duty cycle of 84.22% is between 50% and 90%, and the voltage ripple is less than 1%.

Our analytical values deviate significantly from our required values. From Eq. 44, taking $`C_2 = 0.47\,\mu\text{F}`$, $`R_3 = 1\,\text{k}\Omega`$, and a measured $`t_{on}`$ of 1.681 ms, the resistance of the potentiometer, $`R_2`$, comes to 4.2 kΩ. Tuning of the potentiometer during the experiment to reach a frequency of 500 Hz and $`V_{out}`$ of 12 V resulted in this value.

The simulation used $`R_2 = 5\,\text{k}\Omega`$, rather than the approximately 4.2 kΩ found while tuning the potentiometer, so it ran at a different operating point, likely contributing to a $`V_{out}`$ of 12.7 V. Another possible source of error is a timing error with respect to the SPICE model of the 555 timer module; Eq. 35 predicts $`T_{total} = 2.280\,\text{ms}`$ while the simulation showed $`T_{total} = 1.97\,\text{ms}`$, which is a percent difference of −13.6 %. In a future design iteration, we would choose $`R_3`$ and $`C_2`$ so the potentiometer set to 5 kΩ would produce an output of 500 Hz.

## 7 Collaboration Statement

**Jake Woodside:** Calculated analytical values, soldered PCB, took experimental measurements, and wrote analytical and experimental model sections of the report.

**Luke Oliver:** Taught soldering skills, designed PCB layout, took experimental measurements, wrote the Discussion & Conclusion section of the report.

**Dylan Gorecki:** Helped with calculations, soldered parts of the PCB, generated sim results, and wrote the Introduction and Numerical Model of the report.
