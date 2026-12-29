# Reinforcement Learning: Bandits, SARSA and Q-Learning

Two small experiments on exploration and value learning, written in NumPy.

1. **Five-armed bandit:** compares greedy, epsilon-greedy and softmax action selection over 50 runs of 10,000 steps, including the effect of epsilon.
2. **Cliff walking:** compares tabular SARSA and Q-learning on a 4 × 10 grid over 20 runs of 50,000 episodes, including the learned policies.

## Run

```bash
python -m pip install -r requirements.txt
python -m jupyter notebook bandits_sarsa_qlearning.ipynb
```

## Credits

University coursework, University of Alberta, 2024. I implemented the action-selection and learning-update steps.
