BlackJack Reinforcement Learning
A Python implementation of BlackJack using reinforcement learning algorithms: SARSA and Double Q-Learning.
Features

SARSA Algorithm: On-policy temporal difference learning
Double Q-Learning: Off-policy learning with reduced maximization bias
Rule Variations: Support for modified game rules
Visualization: Performance tracking and results plotting

Requirements
pythonimport matplotlib.pyplot as plt
import random
import numpy as np
from collections import defaultdict
Rule Variations
The implementation supports two rule variations that can be enabled by setting boolean parameters to True:
1. No Face Cards

Parameter: no_face_cards = True
Effect: Removes face cards (Jack, Queen, King) from the deck
Default: False (standard deck with face cards)

2. 6:5 Blackjack Payout

Parameter: blackjack_pays_6_to_5 = True
Effect: Changes blackjack payout from standard 3:2 to 6:5
Default: False (standard 3:2 payout)

Usage

Set your desired rule variations by modifying the boolean parameters
Run the simulation to train agents using SARSA and Double Q-Learning
Compare performance between algorithms and rule variations
View results through generated plots

Algorithms

SARSA: State-Action-Reward-State-Action learning
Double Q-Learning: Uses two Q-tables to reduce overestimation bias

Output
The program generates visualizations showing the learning progress and performance comparison between the two reinforcement learning approaches under different rule conditions.