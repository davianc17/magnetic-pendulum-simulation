# Chaotic Magnetic Pendulum Simulation

### The Price of Typos: How Slight Differences Can Potentially Alter Results

![Python](https://img.shields.io/badge/Python-3-blue)
![NumPy](https://img.shields.io/badge/NumPy-Scientific_Computing-blue)
![SciPy](https://img.shields.io/badge/SciPy-Numerical_Integration-blue)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Status](https://img.shields.io/badge/Status-Completed-green)

## Interactive Demonstration

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/davianc17/magnetic-pendulum-simulation/blob/main/magnetic_pendulum.ipynb)

[View Project Presentation](magnetic_pendulum_presentation.pdf)

## Project Overview

A Python-based computational physics simulation investigating chaotic behavior and sensitivity to initial conditions in a magnetic pendulum system.

Developed as a final group project for HPR 131G at the University of Rhode Island, the simulation models a freely moving pendulum influenced by three stationary magnets arranged in a triangular formation.

The objective is to investigate how small differences in initial conditions can produce significantly different trajectories and final resting positions, demonstrating the limitations of prediction within deterministic systems.

## Key Features

- Object-oriented simulation architecture
- Customizable physical parameters
- Numerical integration of differential equations
- Individual pendulum trajectory visualization
- Comparison of nearly identical initial conditions
- Animated single and dual pendulum simulations
- Trajectory separation analysis over time
- Pendulum speed analysis
- Basin of attraction generation
- Customizable visualization themes

## Mathematical Model

The simulation models pendulum motion through three competing forces:

- **Gravity:** A restoring force directed toward the center.
- **Magnetism:** Nonlinear attraction toward each stationary magnet.
- **Damping:** Resistance that gradually removes energy from the system.

The combined governing equation is:

$$
\ddot{\mathbf{r}} =
-\frac{g}{L}\mathbf{r}
-\frac{b}{m}\dot{\mathbf{r}}
+\frac{1}{m}\sum_{i=1}^{3}
\frac{K_i(\mathbf{r}_i-\mathbf{r})}
{(\|\mathbf{r}_i-\mathbf{r}\|^2+h^2)^{3/2}}
$$

The system of differential equations is solved numerically using SciPy's `solve_ivp()` with the RK45 integration method.

## Software Architecture

The simulation follows an object-oriented design organized around three primary classes.

| Class | Responsibility |
|---|---|
| Pendulum | Stores physical properties and initial conditions |
| Magnet | Defines magnet positions and attraction strengths |
| Simulation | Calculates forces, integrates equations, compares trajectories, and identifies attractors |

Separate visualization functions handle trajectory plotting, animations, separation analysis, velocity analysis, and basin generation.

This structure separates the computational model from its visualization components.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3 | Core programming language and simulation engine |
| NumPy | Vector operations and numerical calculations |
| SciPy | Differential equation solving and numerical integration |
| Matplotlib | Scientific plotting and data visualization |
| FuncAnimation | Animated pendulum trajectories |
| IPython | Embedded HTML animation rendering |
| Google Colab | Notebook execution and collaborative development |

## Experimental Methodology

1. Configure the physical parameters and initial pendulum position.
2. Simulate the original pendulum trajectory.
3. Introduce a small perturbation to the initial position.
4. Simulate the modified trajectory using identical physical parameters.
5. Compare trajectories, separation distances, and final attractors.
6. Repeat experiments with different initial positions and perturbations.
7. Generate basins of attraction to examine patterns across the system.

## Results and Findings

The simulation demonstrates that deterministic systems can exhibit complex and difficult-to-predict behavior.

Key observations include:

- Similar initial positions can produce substantially different trajectories.
- Different trajectories can converge toward the same attractor.
- Nearly identical initial positions can result in different final attractors.
- Basins of attraction reveal regions of stability and sensitivity.
- Damping eventually reduces motion, illustrating transient chaotic behavior.

These results demonstrate why small measurement errors can significantly affect predictions in nonlinear systems.

## Running the Simulation

### Option 1: Google Colab (Recommended)

1. Select the Open in Colab button above.
2. Run the notebook cells in order.
3. Modify the initial conditions and physical parameters.
4. Execute the visualization cells to explore the results.

### Option 2: Local Jupyter Notebook

Clone the repository:

    git clone https://github.com/davianc17/magnetic-pendulum-simulation.git

Install the required dependencies:

    pip install numpy scipy matplotlib ipython jupyter

Launch Jupyter Notebook:

    jupyter notebook magnetic_pendulum.ipynb

Google Colab-specific file export functionality may require modification when running locally.

## Repository Structure

    magnetic-pendulum-simulation/
    ├── magnetic_pendulum.ipynb
    ├── magnetic_pendulum_presentation.pdf
    └── README.md

## Model Assumptions and Limitations

- Pendulum motion is modeled in two dimensions.
- Magnet positions remain stationary during each simulation.
- The experimental pendulums are released from rest.
- Gravity is approximated using a linear restoring force.
- Damping is modeled as linear resistance.
- Random external disturbances are excluded.
- Basin generation becomes computationally expensive at higher resolutions.
- Numerical integration and finite simulation durations introduce approximation errors.

## Future Improvements

- Optimize basin-of-attraction computation.
- Introduce interactive parameter controls.
- Expand the model to three-dimensional motion.
- Compare alternative numerical integration methods.
- Implement automated tests for force calculations and simulation behavior.
- Compare computational results against a physical magnetic pendulum.

## Skills Demonstrated

- Object-oriented programming
- Scientific computing
- Numerical methods
- Differential equations
- Computational physics
- Algorithm development
- Data visualization
- Mathematical modeling
- Experimental analysis
- Collaborative software development
- Technical documentation

## Academic Context

University of Rhode Island  
Honors Program  
HPR 131G — Chaos Theory  
Fall 2026

## Contributors

- Davian Cabral
- John Fang
- Ivan Koptiev

Developed collaboratively as an Honors course final project.

## Author Profile

[Davian Cabral — LinkedIn](https://www.linkedin.com/in/davian-cabral/) |
[GitHub](https://github.com/davianc17)
