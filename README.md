<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/media/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/media/banner-light.svg">
    <img alt="Task Scheduling. Classic CPU schedulers against ML, deep learning and RL." src="docs/media/banner-light.svg" width="880">
  </picture>
</p>

<p align="center">
  A Jupyter notebook that runs six classic CPU scheduling algorithms on simulated workloads, then tests whether learned schedulers can do better: a Random Forest and an SVM, a neural network that picks an algorithm for each workload, and a DQN agent that picks the next task directly.
</p>

<p align="center">
  <img alt="Python 3" src="https://img.shields.io/badge/Python-3-15181c?style=flat-square">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-RF%20%C2%B7%20SVM-15181c?style=flat-square">
  <img alt="TensorFlow / Keras" src="https://img.shields.io/badge/TensorFlow-Keras-15181c?style=flat-square">
  <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-notebook-be185d?style=flat-square">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-15181c?style=flat-square"></a>
</p>

<p align="center">
  <img alt="A bar chart of average waiting time over 300 test workloads, lower is better. SRTF, the ML-selected and the DL-selected algorithms tie at about 25. SJF follows at about 27, then non-preemptive priority, FCFS and preemptive priority at about 38 to 39, the DRL agent at about 47 and Round Robin with quantum 2 at about 52." src="docs/media/comparison.webp" width="880">
</p>

## Findings

- **SRTF had the lowest average waiting time** of the six classic algorithms, as theory predicts for a preemptive shortest-job policy.
- **The learned algorithm selectors matched SRTF and did not beat it.** The Random Forest, the SVM and the neural network all reached 82.5% accuracy at picking the best algorithm for a workload. SRTF is the best choice in 165 of the 200 test workloads, so that is the same accuracy as always answering "SRTF". In the final comparison they tie with SRTF because they almost always choose it.
- **The DQN agent did not learn a useful policy** in 200 training episodes: its score does not trend upward, and exploration was still at 37% when training stopped. It finished behind every classic algorithm except Round Robin.

So on this simulated workload the classic SRTF remains the scheduler to beat. The notebook is useful as a harness for trying better features, a richer environment or longer RL training.

## What the notebook does

| Section | Content |
|---|---|
| Data generation | A `Task` class and a generator for random batches of tasks, each with an arrival time, burst time and priority |
| Classic algorithms | A `Scheduler` with FCFS, SJF, SRTF, Round Robin (quantum 2), and non-preemptive and preemptive priority, reporting average waiting and turnaround time |
| Exploratory analysis | Distributions and correlations over 2,000 generated tasks |
| ML dataset | 500 workloads of 10 to 50 tasks. Each is summarised by six features (mean and spread of burst times, burst skew, mean priority, task count and arrival density) and labelled with the algorithm that gave the lowest waiting time |
| Machine learning | A Random Forest with confusion matrix and feature importances, and an RBF-kernel SVM |
| Deep learning | A Keras network (64 → 32 → softmax, with dropout) trained on the same features |
| Reinforcement learning | `SchedulingEnv`, where the state is the burst time and priority of up to five waiting tasks and the action picks the next one to run; a DQN agent trained for 200 episodes |
| Final comparison | All nine methods on 300 fresh workloads |

<p align="center">
  <img alt="The DQN training score over 200 episodes. The score swings between about minus 200 and minus 750 with no upward trend." src="docs/media/dqn-training.webp" width="720">
</p>

## A small worked example

On one five-task batch, the classic algorithms gave:

| Algorithm | Avg. waiting | Avg. turnaround |
|---|---|---|
| FCFS | 9.4 | 16.6 |
| SJF | 8.6 | 15.8 |
| **SRTF** | **3.2** | **10.4** |
| Round Robin (q = 2) | 6.8 | 14.0 |
| Priority, non-preemptive | 9.4 | 16.6 |
| Priority, preemptive | 8.2 | 15.4 |

## Run it

```sh
git clone https://github.com/SamisDone/Task-Scheduling-using-Traditional-ML-DL-DRL.git
cd Task-Scheduling-using-Traditional-ML-DL-DRL
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow jupyter
jupyter notebook tasklab.ipynb
```

Run the cells from top to bottom. The data is generated randomly, so your numbers will differ slightly from the ones above. The notebook is saved with its outputs, so you can also read the results on GitHub without running it.

## License

[MIT](LICENSE)
