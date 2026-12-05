# MATLAB-Based Batch Reactor Design and Simulation

## Project Overview
This project focuses on the mathematical modelling and simulation of a batch reactor using MATLAB.

A first-order irreversible reaction is considered to study the variation of reactant concentration, product concentration, conversion, and reaction rate with respect to time.

## Objectives
- Develop a mathematical model of a batch reactor.
- Apply first-order reaction kinetics.
- Calculate reactant and product concentrations.
- Determine conversion and reaction rate.
- Simulate reactor behaviour using MATLAB.
- Visualize results through graphical plots.

## Software and Tools
- MATLAB
- MATLAB Base Environment
- MATLAB Plotting Functions
- ODE45 (optional numerical solver)

## Mathematical Model

First-order reaction:

A → B

Rate equation:

-rA = kCA

Reactant concentration:

CA = CA0 × exp(-kt)

Product concentration:

CB = CA0 - CA

Conversion:

X = (CA0 - CA) / CA0

Reaction rate:

r = kCA

## Input Parameters

| Parameter | Value |
|---|---|
| Initial concentration (CA0) | 1 mol/L |
| Rate constant (k) | 0.2 min⁻¹ |
| Reaction time | 0–20 min |
| Reaction order | First order |

## Simulation Results

The simulation generates four graphs:

1. Reactant Concentration vs Time
2. Product Concentration vs Time
3. Conversion vs Time
4. Reaction Rate vs Time

## Key Observations

- Reactant concentration decreases exponentially with time.
- Product concentration increases with time.
- Conversion increases as the reaction proceeds.
- Reaction rate decreases due to reactant consumption.

## Future Scope

- Non-isothermal reactor modelling.
- Advanced reaction kinetics.
- Reactor design optimization.
- MATLAB Simulink integration.
- AI and Machine Learning integration.
- Digital twin development.

## Author
Aditya Khedekar

B.Tech Chemical Engineering Student
