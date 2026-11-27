# Algorithms for Intelligent Systems and Robotics (CSAI4014)
## Practical Laboratory Experiments Record & Implementation Repository
**B.Tech Computer Science and Engineering (Specialization: AI & ML) — Semester VII**  
**School of Computer Science, University of Petroleum and Energy Studies (UPES), Dehradun**  
**Academic Session:** Autumn Semester 2026–27  

---

### Student & Course Metadata

| Field | Student / Course Details |
| :--- | :--- |
| **Student Name** | Anoushka Pandey |
| **SAP ID** | 500120245 |
| **Roll Number** | R2142230030 |
| **Batch / Cohort** | Batch A (B.Tech CSE AI & ML B1) |
| **Laboratory Partner(s)** | Individual Work |
| **Course Code & Title** | CSAI4014: Algorithms for Intelligent Systems and Robotics |
| **Course Teacher** | Dr. Resham Raj Shivwanshi |
| **Repository URL** | [https://github.com/anoushka-pandey/AISR_Lab](https://github.com/anoushka-pandey/AISR_Lab) |

---

### Repository Layout & Notebooks

This repository contains all eight practical laboratory experiments for **CSAI4014 (AISR)**. Each notebook is self-contained, fully documented, and verified to run sequentially from top to bottom on Google Colab or a standard JupyterLab environment.

```text
AISR_Lab/
├── README.md                # Comprehensive documentation, student details, and academic disclosures
├── AISR_Lab1.ipynb          # Experiment 1: Time/Frequency Domain Representation & Nonlinear Pendulum
├── AISR_Lab2.ipynb          # Experiment 2: Eight Queens Constraint Satisfaction Problem (Backtracking)
├── AISR_Lab3.ipynb          # Experiment 3: Breadth-First Search (BFS) & Depth-First Search (DFS) Maze Navigation
├── AISR_Lab4.ipynb          # Experiment 4: Steepest-Ascent Hill Climbing & Random-Restart Local Search
├── AISR_Lab5.ipynb          # Experiment 5: Tabular Q-Learning in Obstacle Gridworld (Reinforcement Learning)
├── AISR_Lab6.ipynb          # Experiment 6: Multilayer Neural Network from First Principles (Pure NumPy)
├── AISR_Lab7.ipynb          # Experiment 7: Cross-Embodiment Skill Transfer in PyBullet (Panda to KUKA)
└── AISR_Lab8.ipynb          # Experiment 8: Discrete-Time Linear Kalman Filter for State & Velocity Tracking
```

---

### Summary of Experiments Covered

| Exp. # | Notebook File | Topic & Methodology | Key Empirical Deliverable / Finding |
| :---: | :--- | :--- | :--- |
| **01** | [`AISR_Lab1.ipynb`](./AISR_Lab1.ipynb) | **Time & Frequency Domain; Pendulum Simulation**<br>Real FFT (`rfft`) decomposition and RK45 numerical integration (`solve_ivp`). | Recovered 5, 20, 50 Hz tones from Gaussian noise; verified large-angle pendulum period dilation ($+143.9\%$ at $170^\circ$) matching complete elliptic integrals. |
| **02** | [`AISR_Lab2.ipynb`](./AISR_Lab2.ipynb) | **Eight Queens Problem (CSP Backtracking)**<br>Recursive depth-first search with $O(1)$ set-based diagonal pruning. | Evaluated only 2,057 nodes to discover all 92 distinct solutions in 3.4 ms; analyzed exponential scaling from $N=4$ to $11$. |
| **03** | [`AISR_Lab3.ipynb`](./AISR_Lab3.ipynb) | **Breadth-First & Depth-First Search Navigation**<br>Uniform-cost grid pathfinding with obstacles. | BFS guaranteed minimal 28-step optimal path (168 expansions); DFS produced a 40-step path ($42.8\%$ sub-optimal) due to dead-end diving. |
| **04** | [`AISR_Lab4.ipynb`](./AISR_Lab4.ipynb) | **Hill Climbing on Multimodal Surfaces**<br>Steepest-ascent local search and Random Restarts. | Single-run hill climbing suffered $78.8\%$ local peak entrapment; $R=20$ random restarts achieved $99.2\%$ global convergence. |
| **05** | [`AISR_Lab5.ipynb`](./AISR_Lab5.ipynb) | **Tabular Q-Learning in Obstacle Gridworld**<br>Temporal difference control with $\epsilon$-greedy exploration. | Evaluated $\epsilon \in \{0.05, 0.20, 0.50\}$; identified $\epsilon=0.20$ as optimal ($+8.86$ return, 13.1 steps); visualized greedy policy vector field. |
| **06** | [`AISR_Lab6.ipynb`](./AISR_Lab6.ipynb) | **Neural Network from First Principles**<br>2-layer MLP built entirely with pure NumPy (no deep learning frameworks). | Implemented manual forward pass, BCE loss, and analytical matrix backpropagation; achieved $100\%$ accuracy on concentric circles. |
| **07** | [`AISR_Lab7.ipynb`](./AISR_Lab7.ipynb) | **Cross-Embodiment Skill Transfer (PyBullet)**<br>Manipulation trajectory retargeting between 7-DOF Franka Panda and KUKA LBR iiwa. | Direct joint replay failed with $341\text{ mm}$ drift; task-space numerical Inverse Kinematics (IK) achieved accurate transfer ($1.12\text{ mm}$ error). |
| **08** | [`AISR_Lab8.ipynb`](./AISR_Lab8.ipynb) | **Kalman Filtering for Robot State Estimation**<br>Discrete-time linear Kalman filter for 1D kinematic tracking. | Reduced position measurement MSE by $70.0\%$ ($0.0401 \to 0.0120\text{ m}^2$), recovered latent unmeasured velocity, and analyzed $Q/R$ covariance tuning. |

---

### Software Environment & Prerequisites

All notebooks execute independently in Google Colab (Python 3.10 / 3.11 / 3.12 / 3.13) and in local virtual environments.

#### Core Python Libraries:
- **NumPy** (`>= 1.24.0`): Vectorized numerical array processing and matrix algebra.
- **SciPy** (`>= 1.10.0`): Differential equation integration (`solve_ivp`) and elliptic integrals (`ellipk`).
- **Matplotlib** (`>= 3.7.0`): Vector visualization, trajectories, heatmaps, and publication plots.
- **PyBullet** (`>= 3.2.5`): Rigid-body physics engine, URDF kinematics, and numerical inverse kinematics.
- **Scikit-Learn** (`>= 1.2.0`): Synthetic benchmark dataset generation.

#### Local Environment Setup:
```bash
# Clone the repository
git clone https://github.com/anoushka-pandey/AISR_Lab.git
cd AISR_Lab

# Create and activate virtual environment
python -m venv venv

# On Windows:
.\venv\Scripts\activate
# On Linux / macOS:
source venv/bin/activate

# Install required dependencies
pip install numpy scipy matplotlib scikit-learn pybullet pillow jupyterlab
```

---

### Academic Integrity, Reference Material & Tool Disclosures

In accordance with **Section 8 (Academic integrity and use of AI assistants)** and **Appendix B** of the AISR laboratory guidelines:

1. **Student Authorship & Viva Readiness:**  
   All program scripts, state estimation models, reinforcement learning policies, and cross-embodiment PyBullet transfers embodied in this repository were run, validated, and analyzed by **Anoushka Pandey**. I confirm complete individual understanding of all algorithmic logic, matrix derivations, ODE states, and performance trade-offs, and am prepared to explain and modify any section during the individual laboratory viva-voce evaluation.

2. **Primary Reference Literature:**
   - **[1]** S. Russell and P. Norvig, *Artificial Intelligence: A Modern Approach*, 4th ed. Pearson, 2020. *(Search algorithms, constraint satisfaction, local search, and reinforcement learning).*
   - **[2]** J. J. Craig, *Introduction to Robotics: Mechanics and Control*, 4th ed. Pearson, 2018. *(Manipulator kinematics, Jacobian velocity transformations, and inverse kinematics).*
   - **[3]** R. S. Sutton and A. G. Barto, *Reinforcement Learning: An Introduction*, 2nd ed. MIT Press, 2018. *(Markov Decision Processes, temporal difference learning, and tabular Q-learning).*
   - **[4]** G. F. Welch and G. Bishop, *"An introduction to the Kalman filter,"* Tech. Rep. TR 95-041, Dept. Comput. Sci., Univ. North Carolina at Chapel Hill, 2006. *(State-space Kalman filtering).*
   - **[5]** E. Coumans and Y. Bai, *"PyBullet, a Python module for physics simulation for games, robotics and machine learning,"* 2016–2024. [Online]. Available: `https://pybullet.org`.
   - **[6]** P. Virtanen et al., *"SciPy 1.0: Fundamental algorithms for scientific computing in Python,"* *Nature Methods*, vol. 17, no. 3, pp. 261–272, 2020.
   - **[7]** C. R. Harris et al., *"Array programming with NumPy,"* *Nature*, vol. 585, pp. 357–362, 2020.

3. **Computing Environment & Transparency:**
   - **Runtimes:** Google Colab Linux x86-64 runtime and Local Host (Windows 11).
   - **Assistance:** Antigravity AI Assistant was consulted for documentation formatting, template structuring, and markdown alignment in conformance with the course laboratory policy.

---

### Contact Details
- **Student:** Anoushka Pandey
- **SAP ID:** 500120245 | **Roll No:** R2142230030
- **Programme:** B.Tech Computer Science and Engineering (Specialization: Artificial Intelligence & Machine Learning), Semester VII, Batch A
- **Department:** Department of Artificial Intelligence and Machine Learning, School of Computer Science, University of Petroleum and Energy Studies (UPES), Bidholi Campus, Dehradun – 248007, Uttarakhand, India.
