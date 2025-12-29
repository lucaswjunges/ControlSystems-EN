# MATLAB and Simulink Code Documentation

This directory contains all code and models used in Assignment 3 on chemical reactor control with measurement delay.

## Files Overview

### 1. **`main_code.m`** - Main Implementation Script
**Description:** Primary script containing complete implementation

**Contents:**
- Transfer function discretization
- Discrete PI controller design
- Reference filter design
- Smith Predictor implementation
- Filtered Smith Predictor design
- Basic robustness analysis
- Plot generation
- Simulink parameter export

### 2. **`auxiliary.m`** - Advanced Analysis Functions
**Description:** Complementary functions for advanced analyses

**Available Functions:**
- `analise_resposta_temporal()` - Detailed time response analysis
- `comparacao_controladores()` - Compare different controllers
- `analise_estabilidade()` - Gain and phase margins
- `simulacao_com_ruido()` - Testing with measurement noise
- `analise_robustez_detalhada()` - Robustness with parametric variations
- `gerar_relatorio()` - Automatic report generation (.txt)
- `executar_todas_analises()` - Execute all functions

### 3. **`SIMULINK_MODELS.md`** - Simulink Documentation
**Description:** Complete specifications for Simulink models

**Contents:**
- Main model structures
- Block configuration details
- Simulation parameters
- Test scenarios
- Troubleshooting guide

## Usage Guide

### **Step 1: Execute Main Script**
```matlab
% In MATLAB, run:
run('main_code.m')
```
**What it does:**
- Calculates all parameters
- Generates basic plots
- Saves `simulink_parameters.mat`

### **Step 2: Complementary Analyses**
```matlab
% Execute specific functions:
analise_resposta_temporal();
analise_estabilidade();

% Or execute all:
executar_todas_analises();
```

### **Step 3: Simulink (Optional)**
- Create models according to `SIMULINK_MODELS.md`
- Load `simulink_parameters.mat`
- Run simulations

## Expected Results

### **Generated Plots:**
1. **Step response** with Smith Predictor
2. **Bode diagram** of controller
3. **Reference filter** - frequency response
4. **Controller comparison**
5. **Stability margins**
6. **Robustness analysis** with variations

### **Output Files:**
- `simulink_parameters.mat` - Parameters for Simulink
- `automatic_report.txt` - Report with results
- MATLAB figure windows

## Key Parameters

```matlab
% Important values from assignment:
ts = 0.07;              % Sampling period [s]
delay = 3;              % Transport delay [min]
Caf_nominal = 5.1;      % Input concentration [mol/L]
u_nominal = 1;          % Operating point [1/min]

% Discrete controller:
C(z) = (0.9928*z - 0.8672)/(z - 1)

% Reference filter:
Fr(z) = 0.1256/(0.9928*z - 0.8672)
```

## Technical Q&A

### **Common Questions:**

**1. "Which command did you use for discretization?"**
   - `C_discrete = c2d(C_continuous, ts, 'tustin')`

**2. "How did you implement the delay?"**
   - `delay_z = z^(-delay_samples)`

**3. "What function did you use for stability analysis?"**
   - `[Gm, Pm, Wgm, Wpm] = margin(open_loop_system)`

**4. "How did you calculate settling time?"**
   - `info = stepinfo(system)` → `info.SettlingTime`

### **Commands You Should Know:**
- `tf()` - Create transfer function
- `c2d()` - Continuous to discrete conversion
- `feedback()` - Closed-loop system
- `step()` - Step response
- `bode()` - Bode diagram
- `margin()` - Stability margins
- `rlocus()` - Root locus

## Important Notes

1. **Always execute the main script first**
2. **Verify that you have Control System Toolbox installed**
3. **For Simulink, you must create models manually**
4. **Plots appear in separate windows**
5. **If errors occur, verify all variables are defined**

## Implementation Tips

### Controller Design Methods

**PI Controller (Assignment 1) - Pole Placement:**
"I used the Pole Placement technique. First, I linearized the nonlinear system around the operating point and obtained a first-order transfer function between C<sub>B</sub> and u. Then, I defined the desired poles based on performance specifications: settling time of 1.6 minutes and overshoot less than 5%. For a first-order system, I placed the dominant pole at s = -3/1.6 = -1.875. The PI controller was calculated to force the closed-loop system to have this dominant pole."

**PID Controller (Assignment 2) - Root Locus:**
"I used the Root Locus technique for a second-order model. First, I drew the root locus of the C<sub>B</sub>/u transfer function. Then, I navigated through the root locus to find a point that met the desired performance specifications. I chose a point with dominant poles that would result in the specified settling time and overshoot. The controller gain was determined by this chosen point on the root locus."

**Smith Predictor (Assignment 3):**
"For the Smith Predictor, I reused the controller from Assignment 2, but applied it within the predictor structure. The internal controller was the same PID from root locus, but now operating on the model without delay. The Smith Predictor structure compensates for the 3-minute delay using an internal process model."

**Reference Filter:**
"The reference filter was designed to cancel unwanted controller zeros that caused overshoot. I calculated a filter that cancels these zeros and guarantees unity gain at steady state."

## Presentation Guidelines

- **Show knowledge of basic commands**
- **Admit if you don't know specific details**
- **Focus on methodology, not exact numbers**
- **Use auxiliary functions to demonstrate "additional work"**

---

**Note:** The code is commented and organized for easy understanding. If asked to show a specific part, you can navigate using the code comments.
