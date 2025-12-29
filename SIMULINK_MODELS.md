# Simulink Models - Assignment 3

## Simulink Model Structure

### 1. **Main Model: `smith_predictor_main.slx`**

#### Required blocks:
- **Reference Signal:** Step or Signal Generator for reference
- **Smith Predictor Structure:** Main subsystem
- **Plant with Delay:** Nonlinear reactor model with delay
- **Scopes:** For results visualization

#### Block configuration:

**1.1. Reference Signal (Step)**
```
Step time: 1
Initial value: 0
Final value: 0.5
Sample time: 0.07
```

**1.2. Smith Predictor Subsystem**
- Input: Error signal (r - y_delayed)
- Output: Control signal (u)
- Contains: Controller, Reference Filter, Plant Model (no delay)

**1.3. Plant with Delay**
- Input: Control signal (u)
- Output: Delayed output (y_delayed)
- Contains: Nonlinear reactor model + Transport Delay

---

### 2. **Subsystem: `smith_predictor_controller.slx`**

#### Internal structure:
```
[Reference] ---> [Reference Filter] ---> [+] ---> [Controller] ---> [Output]
                                          ^
                                          |
[Plant Output] ---> [Plant Model] -------+
                         |
[Delay] <----------------+
```

#### Controller blocks:

**2.1. Reference Filter**
```
Transfer Function: 0.1256/(0.9928*z - 0.8672)
Sample time: 0.07
```

**2.2. Controller (Discrete)**
```
Transfer Function: (0.9928*z - 0.8672)/(z - 1)
Sample time: 0.07
```

**2.3. Plant Model (without delay)**
```
Transfer Function: (-0.04658*z^2 + 0.02241*z + 0.069)/(z^2 - 1.501*z + 0.543)
Sample time: 0.07
```

---

### 3. **Nonlinear Model: `reactor_nonlinear.slx`**

#### Implemented differential equations:
```matlab
% In MATLAB Function block:
function [dCa_dt, dCb_dt] = reactor_dynamics(Ca, Cb, u, Caf)
    % Reactor parameters
    k1 = 6.01;    % [1/min]
    k2 = 0.8433;  % [1/min]
    k3 = 0.1123;  % [mol/(L·min)]

    % Differential equations
    dCa_dt = -k1*Ca - k3*Ca^2 + u*(Caf - Ca);
    dCb_dt = k1*Ca - k2*Cb - u*Cb;
end
```

#### Required blocks:
- **MATLAB Function:** With equations above
- **Integrator** (2x): For Ca and Cb
- **Transport Delay:** 3-minute delay
- **Constant:** For Caf = 5.1

---

### 4. **Filtered Smith Predictor: `filtered_smith.slx`**

#### Difference from basic model:
- Adds **Projection Filter Fe(z)**
- More complex structure for better disturbance rejection

**4.1. Projection Filter**
```
Transfer Function: (0.409141*z^2 - 0.61412*z + 0.222141)/(z^2 - 1.738*z + 0.755)
Sample time: 0.07
```

---

## General Model Settings

### Solver Configuration:
```
Type: Fixed-step
Solver: ode4 (Runge-Kutta)
Fixed-step size: 0.07
Stop time: 1800  (30 minutes)
```

### Data Import/Export:
```
Time: tout
Output: yout
Format: Array
```

---

## How to Use the Models

### 1. **Preparation:**
```matlab
% First execute the main MATLAB script
run('main_code.m')

% Load parameters
load('simulink_parameters.mat')
```

### 2. **Parameter Configuration in Simulink:**
- Open the .slx model
- Go to Model Settings > Model Properties > Callbacks
- In InitFcn callback, add:
```matlab
load('simulink_parameters.mat')
```

### 3. **Simulation:**
- Set simulation time: 30 minutes (1800 seconds)
- Run simulation
- View results in Scopes

---

## Test Scenarios

### Test 1: Reference Tracking
```
Reference: Step from 0 to 0.5 at t=1min
Disturbance: 0
Expected: t_settle ≈ 1.74min, overshoot < 5%
```

### Test 2: Disturbance Rejection
```
Reference: 0
Disturbance: Step of -0.2 in Caf at t=20min
Expected: Rejection in ~3-6 minutes
```

### Test 3: Robustness
```
Reference: Step from 0 to 0.5
Disturbance: Parameter variations ±10%
Expected: Stable system, acceptable performance degradation
```

---

## Important Blocks and Settings

### Transport Delay Block:
```
Delay time: 180  (3 minutes in seconds)
Initial output: 0
```

### Discrete Transfer Function:
```
Sample time: 0.07
Initial states: 0
```

### Scope Configuration:
```
Number of input ports: 3
Time range: auto
Y-limits: auto
Data history: 10000
```

---

## Troubleshooting

### Problem: Unstable simulation
**Solution:**
- Check step size (should be 0.07)
- Confirm parameters were loaded
- Verify initial conditions

### Problem: Results don't match
**Solution:**
- Execute MATLAB code first
- Load simulink_parameters.mat
- Check sampling settings

### Problem: Delay not working
**Solution:**
- Transport Delay must be in seconds (180s)
- Verify Sample Time is correct
- Confirm Initial Output = 0

---

## Required Files

1. `main_code.m` - Main script
2. `simulink_parameters.mat` - Parameters (automatically generated)
3. `smith_predictor_main.slx` - Main model
4. `smith_predictor_controller.slx` - Controller subsystem
5. `reactor_nonlinear.slx` - Nonlinear plant model
6. `filtered_smith.slx` - Version with projection filter

**Note:** The .slx files need to be created in Simulink following the specifications above.
