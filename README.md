# CS-370

## Project Overview

This project was developed for CS-370 to demonstrate how reinforcement learning and neural networks can solve a pathfinding problem. The scenario involves a treasure-hunt game in which a pirate, acting as a non-player character (NPC), must navigate a maze, avoid obstacles, and reach the treasure. I trained the pirate using deep Q-learning so it could learn effective movements from experience rather than follow a manually programmed route.

## Starter Code and My Contributions

The project began with a Jupyter Notebook and two provided Python classes. `TreasureMaze.py` defined the maze environment, available movements, rewards, and game conditions. `GameExperience.py` provided experience-replay functionality to help the agent learn from previous actions. The starter notebook also contained supporting code, such as the maze configuration, neural network setup, and guidance for completing the training algorithm.

My primary contribution was completing the `qtrain()` training logic. I implemented the agent's training loop, random starting-position selection, epsilon-greedy exploration and exploitation, valid-action selection, experience storage, neural network training from replayed experiences, win-rate tracking, and periodic target-network updates. I also used validation checks to determine whether the trained agent could reach the treasure consistently from different valid starting positions. I retained the provided helper classes rather than modifying them.

In the notebook's recorded run, the training process reached a 100% recent win rate at epoch 861. A separate completion check returned `All starting positions successful: True`, and a test from position `(0, 0)` also reached the treasure. These results demonstrate successful navigation in the supplied maze; they do not imply the agent would automatically solve every possible maze without additional training or testing.

## How the Intelligent Agent Works

At each step, the pirate observes the current maze state and chooses a legal movement: left, up, right, or down. Early in training, the agent explores more often by selecting random valid movements. As training progresses, it increasingly exploits the actions that its neural network predicts will produce the highest future reward.

The neural network estimates Q-values for possible actions. The training process records transitions—including the current state, selected action, reward, next state, and whether the episode has ended—in replay memory. Sampling these experiences helps the model learn from past outcomes. A periodically updated target network is also used to support more stable learning.

## Reflection on Computer Science

### What do computer scientists do, and why does it matter?

Computer scientists study problems, design algorithms, develop software, and evaluate whether their solutions work reliably and efficiently. Their work matters because computing systems support decision-making and problem-solving in areas ranging from entertainment to healthcare and transportation. This project showed me how a complex goal, such as navigating a maze, can be translated into smaller steps that a program can learn to perform.

### How do I approach a problem as a computer scientist?

I begin by defining the goal, identifying the available inputs and actions, and reviewing the constraints of the system. Next, I break the problem into manageable components, choose an appropriate algorithm, implement it, and test its behavior. In this project, that meant understanding the maze environment and starter code, implementing deep Q-learning, monitoring training results, and checking success from multiple starting positions. I learned that a successful-looking training metric is not enough by itself: the solution also needs independent validation and careful debugging.

### What are my ethical responsibilities to the end user and the organization?

My responsibility is to design software that is reliable, transparent about its limitations, and appropriate for its intended use. For an intelligent agent, this includes testing for unexpected behavior, documenting design decisions, and avoiding misleading claims about performance. In a real game, developers should also consider fairness, accessibility, player experience, and how automated behavior affects users. Organizations need maintainable code and honest reporting so that problems can be discovered and corrected rather than hidden behind impressive results.
