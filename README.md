# Reinforcement Learning for Bacillaria Collective Dynamics

**Research Project | Reinforcement Learning · Computational Biology · Hydrodynamic Simulation**

This research project investigates the application of reinforcement learning to the control and analysis of collective dynamics in *Bacillaria* diatom colonies.

Conducted during a research internship at **LadHyX – École Polytechnique**, this work combines reinforcement learning algorithms with physics-based multi-body hydrodynamic simulations to investigate how control strategies can influence the collective motion of biologically coupled systems.

The research framework integrates two reinforcement learning approaches:

- **Q-learning:** Tabular reinforcement learning for discrete control.
- **Proximal Policy Optimization (PPO):** Policy-gradient reinforcement learning implemented using Stable-Baselines3 and PyTorch.

A custom Gymnasium environment was developed to connect learning agents with the underlying hydrodynamic simulation, enabling the design, training, and evaluation of different control strategies.

The framework provides an experimental platform for studying the relationship between control policies, hydrodynamic interactions, and emergent collective behavior in microscopic biological systems.

**Research internship:** June – August 2025
**Research laboratory:** LadHyX – École Polytechnique, France
**Author:** Ely Cheikh Abass

---

## Research Context and Objectives

The collective motion of *Bacillaria* diatom colonies results from the interaction between their constituent structures and the surrounding fluid environment.

These colonies consist of elongated components whose relative configurations and interactions contribute to the overall dynamics of the system. Understanding and controlling these dynamics requires accounting for both mechanical constraints within the colony and hydrodynamic interactions between its components.

This project explores reinforcement learning as a computational approach to investigate control strategies in such physically coupled systems.

The main research objectives are:

1. **Learning-based control:** Investigate how reinforcement learning agents can learn control policies that promote specific collective motion objectives.
2. **Physics-based learning environment:** Integrate reinforcement learning algorithms with a multi-body hydrodynamic simulation to preserve the physical dynamics of the system during training.
3. **Reward engineering:** Design and investigate different reward formulations to study their influence on the behavior learned by the agents.
4. **Algorithmic investigation:** Implement and experiment with tabular Q-learning and PPO within the same simulation framework.
5. **Computational performance:** Improve the simulation workflow to support computationally demanding reinforcement learning experiments.

---

## Research Methodology

The experimental framework combines three main components:

1. A multi-body hydrodynamic simulation of the diatom colony.
2. A custom reinforcement learning environment based on Gymnasium.
3. Learning algorithms responsible for selecting control actions based on the observed colony state.

### Experimental Framework

```text
       Multi-Body Hydrodynamic Simulation
                      |
                      v
             Colony State Extraction
                      |
                      v
              Gymnasium Environment
                      |
                      v
             Reinforcement Learning
                 /          \
                /            \
          Q-learning          PPO
                \            /
                 \          /
                      |
                      v
               Control Actions
                      |
                      v
             Physical Simulation
                      |
                      v
             Reward Computation
                      |
                      v
              Policy Optimization
                      |
                      v
             Learned Control Policy
```

This closed-loop framework enables learning agents to interact with the physical simulation and progressively optimize their control policies according to a specified collective motion objective.

### 1. Multi-Body Hydrodynamic Simulation

The physical simulation is based on a multi-body framework derived from **RigidMultiblobsWall**.

The colony is represented as a collection of elongated structures composed of multiple blobs, allowing the simulation to model the physical interactions between its constituent components.

The simulation framework handles:

- Hydrodynamic interactions between individual components.
- Mechanical constraints between rods.
- Interactions governing the relative positions of neighboring rods.
- Time integration using numerical schemes.
- Evolution of the colony configuration.
- Different computational implementations, including Python, C++, and CUDA support.

The simulation provides the physical dynamics underlying the reinforcement learning environment.

### 2. Reinforcement Learning Environment

A custom environment, `DiatomEnv`, was developed in `common/sim_env.py` using the Gymnasium interface.

It provides the interaction layer between reinforcement learning algorithms and the underlying multi-body simulation.

The environment defines the following components:

| Component | Description                                                |
| --------- | ---------------------------------------------------------- |
| State     | Gaps between the rods composing the colony                 |
| Actions   | Displacement of an individual rod in a specified direction |
| Reward    | Based on the resulting collective motion                   |
| Dynamics  | Governed by the multi-body hydrodynamic simulation         |

At each interaction step, the agent receives an observation of the colony configuration, selects a control action, and observes the resulting physical evolution through the simulation.

The reward is then computed according to the selected control objective.

### 3. Reinforcement Learning Algorithms

#### Q-learning

A tabular Q-learning implementation was developed to investigate discrete control policies for the colony.

The algorithm learns an action-value function representing the expected cumulative reward associated with different state-action pairs.

The implementation includes:

- Training and policy learning.
- Configurable learning and discount factors.
- Q-table persistence.
- Policy validation across simulation episodes.
- Hyperparameter optimization experiments.

#### Proximal Policy Optimization (PPO)

PPO was implemented using Stable-Baselines3 and PyTorch.

This approach provides a policy-gradient framework for investigating flexible control strategies within the simulation environment.

The implementation includes:

- Policy training.
- Configurable training parameters.
- Model checkpointing.
- Hyperparameter optimization experiments.

Both approaches provide complementary experimental methods for investigating reinforcement learning in physics-based biological systems.

---

## Reward Engineering and Collective Motion Objectives

An important aspect of this research is the design of reward functions that translate physical motion objectives into optimization signals for reinforcement learning agents.

Several reward formulations were implemented to investigate different aspects of the colony's collective behavior.

| Reward Function    | Mathematical Definition / Objective                                     |
| ------------------ | ----------------------------------------------------------------------- |
| `VELOCITY`         | ( \|\mathbf{v}\_{cm}\| ): Center-of-mass velocity magnitude             |
| `CM_DISTANCE`      | ( \|\Delta\mathbf{r}\_{cm}\| ): Distance traveled by the center of mass |
| `X_DISPLACEMENT`   | ( \Delta x\_{cm} ): Displacement along the X-axis                       |
| `CIRCULAR_ZONES`   | Reward based on circular spatial zones                                  |
| `FORWARD_PROGRESS` | Progress along a specified direction                                    |

These reward functions allow the investigation of different collective motion objectives and provide a basis for studying how reward design influences the behaviors learned by reinforcement learning agents.

For directional motion experiments, `FORWARD_PROGRESS` supports the specification of a target direction through an angular parameter.

---

## Experimental Configuration

Simulation and training parameters are defined through YAML configuration files.

An example configuration is shown below:

```yaml
input_file_path: "./inputfile_bacillaria.dat"
output_directory: "./"

# Colony configuration
nb_blobs: 10
nb_rods: 9

# Simulation parameters
dt: 0.0025
nb_step: 200

# Training parameters
nb_episodes: 2000
learning_rate: 0.1
discount_factor: 0.6

# Reward configuration
reward_method: "FORWARD_PROGRESS"
reward_angle: 90.0
```

The configuration system allows experiments to be performed with different colony geometries, simulation parameters, training settings, and collective motion objectives.

| Parameter         | Description                               |
| ----------------- | ----------------------------------------- |
| `nb_blobs`        | Number of blobs per rod                   |
| `nb_rods`         | Number of rods in the colony              |
| `dt`              | Simulation time step                      |
| `nb_step`         | Number of simulation steps per episode    |
| `nb_episodes`     | Number of training episodes               |
| `learning_rate`   | Learning rate                             |
| `discount_factor` | Discount factor                           |
| `reward_method`   | Selected reward formulation               |
| `reward_angle`    | Target direction for directional progress |

---

## Repository Structure

```text
RL_diatoms/
│
├── q_learning/
│   ├── train.py
│   ├── validate.py
│   ├── main.py
│   ├── hyperparams_tunning.py
│   └── config.yaml
│
├── ppo/
│   ├── train.py
│   ├── hyperparams_tunning.py
│   └── config.yaml
│
├── common/
│   ├── sim_env.py
│   ├── utils.py
│   ├── multi_bodies_bacillaria1.py
│   ├── multi_bodies_utilities1.py
│   ├── post_process_imagery.py
│   └── copy_sim_folders_remote.py
│
├── requirements.txt
└── README.md
```

### Module Overview

| Module                               | Research Role                                      |
| ------------------------------------ | -------------------------------------------------- |
| `q_learning/`                        | Tabular reinforcement learning experiments         |
| `ppo/`                               | Policy-gradient reinforcement learning experiments |
| `common/sim_env.py`                  | Custom Gymnasium environment                       |
| `common/utils.py`                    | Shared utilities and configuration management      |
| `common/multi_bodies_bacillaria1.py` | Multi-body hydrodynamic simulation                 |
| `common/multi_bodies_utilities1.py`  | Physical simulation utilities                      |
| `common/post_process_imagery.py`     | Simulation post-processing and visualization       |
| `common/copy_sim_folders_remote.py`  | Remote simulation file management                  |

---

## Installation and Reproducibility

### Requirements

- Python 3.8+
- CUDA (optional, for GPU acceleration)

### Clone the Repository

```bash
git clone https://github.com/Heartpray3/RL_diatoms.git

cd RL_diatoms
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Main Dependencies

| Package           | Version | Purpose                                      |
| ----------------- | ------- | -------------------------------------------- |
| Gymnasium         | 1.1.1   | Reinforcement learning environment interface |
| Stable-Baselines3 | 2.6.0   | PPO implementation                           |
| NumPy             | 1.26.4  | Numerical computing                          |
| SciPy             | 1.11.4  | Scientific computing                         |
| Matplotlib        | 3.10.0  | Scientific visualization                     |
| PyYAML            | 6.0.2   | Experiment configuration                     |
| PyTorch           | 2.7.1   | Deep learning framework                      |

The YAML configuration files provide a centralized way to specify the parameters required to reproduce training experiments.

---

## Running Experiments

All experiments are configured through the YAML files located in their respective algorithm directories.

### Q-learning

From the repository root:

```bash
python3 -m q_learning.main \
    --config q_learning/config.yaml
```

Alternatively, run the training script directly:

```bash
cd q_learning

python train.py \
    --input_file_path "./inputfile_bacillaria.dat" \
    --output_directory "./results" \
    --nb_blobs 10 \
    --nb_rods 9 \
    --nb_episodes 1000 \
    --reward_method "FORWARD_PROGRESS"
```

### PPO

Run the PPO training script:

```bash
cd ppo

python train.py \
    --input_file_path "./inputfile_bacillaria.dat" \
    --output_directory "./results" \
    --nb_blobs 10 \
    --nb_rods 9 \
    --nb_episodes 1000 \
    --reward_method "FORWARD_PROGRESS"
```

---

## Policy Evaluation

A validation workflow is provided for evaluating trained Q-learning policies.

```bash
cd q_learning

python validate.py \
    --config config.yaml \
    --qtable q_table.pkl \
    --episodes 5
```

The validation procedure allows learned policies to be evaluated across multiple simulation episodes.

This provides a basis for examining the behavior of learned control policies beyond the training process.

---

## Hyperparameter Optimization

Dedicated scripts are provided to investigate the influence of training hyperparameters on learning performance.

### Q-learning

```bash
cd q_learning

python hyperparams_tunning.py
```

### PPO

```bash
cd ppo

python hyperparams_tunning.py
```

These experiments support the exploration of training configurations and the identification of suitable hyperparameter settings for the respective learning algorithms.

---

## Results and Scientific Analysis

The framework generates experimental outputs during training and simulation.

Depending on the algorithm and configuration, these outputs include:

- Learned Q-tables.
- Trained PPO models.
- Training logs and performance metrics.
- Simulation trajectories.
- Center-of-mass motion data.
- Post-processing and visualization outputs.

The `output_directory` parameter specifies where experimental results are stored.

### Computational Performance

An additional objective of the research internship involved improving the computational efficiency of the simulation workflow.

Through performance optimization, simulation runtime was reduced by approximately **2×**.

This improvement helped reduce the computational cost associated with simulation-based reinforcement learning experiments.

### Post-Processing and Visualization

The module `common/post_process_imagery.py` provides tools for analyzing simulation outputs.

Its capabilities include:

- Generating colony trajectory plots.
- Visualizing center-of-mass motion.
- Processing simulation imagery.
- Analyzing the behavior of learned control policies.

These tools support the qualitative and quantitative analysis of the collective dynamics produced by reinforcement learning agents.

---

## Research Contributions

The main contributions of this internship project include:

- **Learning-based control framework:** Development of a reinforcement learning workflow for investigating collective dynamics in *Bacillaria* diatom colonies.
- **Simulation integration:** Coupling of reinforcement learning agents with a physics-based multi-body hydrodynamic simulation.
- **Custom RL environment:** Development of a Gymnasium-compatible environment adapted to the physical and geometric properties of the colony.
- **Algorithm implementation:** Implementation of tabular Q-learning and PPO-based learning approaches.
- **Reward engineering:** Design and implementation of multiple reward formulations to investigate different collective motion objectives.
- **Experimental methodology:** Development of training, validation, and hyperparameter optimization workflows.
- **Computational optimization:** Reduction of simulation runtime by approximately 2×.

Together, these contributions establish an experimental framework for studying learning-based control in hydrodynamically coupled biological systems.

---

## Scientific Background and Acknowledgments

This research builds upon the **RigidMultiblobsWall** simulation framework.

The initial code structure was inspired by previous implementations developed by Julien and Stefanie.

The project was conducted as part of a research internship at:

**LadHyX – Laboratoire d'Hydrodynamique de l'École Polytechnique**

The work explores the intersection of computational biology, hydrodynamic modeling, and reinforcement learning.

---

## Author

**Ely Cheikh Abass**

Research Intern – Reinforcement Learning
LadHyX, École Polytechnique
June – August 2025

- GitHub: [@Heartpray3](https://github.com/Heartpray3)
- LinkedIn: [Ely Cheikh Abass](https://www.linkedin.com/in/ely-cheikh-abass/)

---

## License and Usage

This repository contains code developed as part of an academic research project.

All rights to the original code remain subject to the applicable ownership and licensing conditions. The underlying simulation framework and third-party components may be subject to separate licenses.

Please contact the author or relevant rights holders before redistributing or reusing code where permission is required.
