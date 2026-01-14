# Task Scheduling using ML, DL, and DRL

This project explores various task scheduling algorithms, ranging from traditional techniques to advanced methodologies using Machine Learning (ML), Deep Learning (DL), and Deep Reinforcement Learning (DRL). The goal is to compare performance metrics such as Average Waiting Time and Average Turnaround Time across different scheduling paradigms.

## Project Overview

Task scheduling is a critical aspect of operating systems and distributed systems. This project simulates a multi-tasking environment and evaluates the efficiency of several scheduling strategies.

### Implemented Algorithms

#### 1. Traditional Scheduling Algorithms

- **First-Come, First-Served (FCFS):** Processes are dispatched according to their arrival time.
- **Shortest Job First (SJF):** Selects the waiting process with the smallest execution time.
- **Shortest Remaining Time First (SRTF):** A preemptive version of SJF.
- **Round Robin (RR):** Each process is assigned a fixed time slot (quantum) in a cyclic manner.
- **Priority Scheduling:**
  - Non-Preemptive
  - Preemptive

#### 2. Machine Learning Approaches

- Uses a **Random Forest Classifier** to predict the optimal scheduling algorithm based on task characteristics (arrival time, burst time, priority).

#### 3. Deep Learning Approaches

- Implements a **Multi-Layer Perceptron (MLP)** using TensorFlow/Keras to classify and predict task outcomes and optimal scheduling paths.

#### 4. Deep Reinforcement Learning (DRL)

- **DQN (Deep Q-Network) Agent:** An agent trained within a custom scheduling environment (`SchedulingEnv`) to make dynamic scheduling decisions based on rewards (minimizing waiting time).

## Key Features

- **Task Simulation:** Generates random batches of tasks with varying arrival times, burst times, and priorities.
- **Performance Evaluation:** Provides a comparison table of average waiting time and turnaround time for all traditional algorithms.
- **Data Visualization:** Distribution plots for arrival times, burst times, and priorities, along with training metrics for DL and DRL models.
- **Custom Environment:** A reinforcement learning environment designed explicitly for task scheduling.

## Getting Started

### Prerequisites

To run the notebook, ensure you have the following libraries installed:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow
```

### Running the Project

1. Open the Jupyter Notebook: `tasklab.ipynb`.
2. Run the cells sequentially to:
   - Generate synthetic task data.
   - Execute traditional scheduling algorithms.
   - Perform Exploratory Data Analysis (EDA).
   - Train and evaluate the ML/DL models.
   - Train the DQN Agent for dynamic scheduling.

## Results and Visualizations

The project includes detailed visualizations:

- Histograms of Task Parameters.
- Comparison of Algorithm Efficiency.
- Loss and Accuracy curves for the Deep Learning model.
- Reward scores for the DQN Agent over training episodes.

## License

This project is open-source and available under the MIT License.
