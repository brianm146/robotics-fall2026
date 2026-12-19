# Mission 1 submission

- Name: Brian Mai
- Student ID/email: BRIAN.MAI74@login.cuny.edu
- Section: 01
- Algorithm: Q-learning
- Observations: cart_position, pole_angle, pole_angular_velocity, cos_theta
- Actions: -15, -2, 0, 2, 15
- Reward function: 1 x alive each step + 1 x cart position + 1 x pole angle
- Steps balanced: 300
- Mean cart offset: 4.5% of half-track

## Explanations

### Reward

I chose this reward function of reward = 1.00 * alive each step + -2.00 * abs(1.00 * cart position [-1,1]) + 4.00 * cos(1.00 * pole angle [-pi,pi]) because I thought that it would be helpful to reward staying alive which teaches the agent to keep the pole upright. Also, in order to teach the agent to keep the cart centered and the pole balanced, I thought that the reward function should punish the cart position for being either left or right, but not zero and that it should reward an upright pole with a pole angle of 0.

### Observation

I chose these observations because I thought that the agent only needed cart position to learn to keep the cart centered at 0, but didn't need the cart velocity. I chose pole angle, pole angular velocity, and cos(theta) because I thought that this information would be useful to the agent in learning to keep the pole upright at an angle of 0.

### Action

I chose these actions because I thought that initially, the agent should apply strong forces like -15 and +15 to train quickly, but then could pivot later to smaller and gentler forces like -2 and +2 to not overshoot centering the cart or balancing pole, and can finally use a force of 0 when the cart and pole were fully balanced in order to remain balanced.

### Policy_Map

The preferred push and state value tells me what specific pushes my agent learned in order to keep the pendulum balanced depending on the given pole angle and pole angle velocity. For example, the preferred push and state value tells me that when both the pole angle and the pole angular velocity are negative, the agent prefers a strong negative force of -15. Also, those values tell me that the preferred states with the largest predicted value are when the pole angle and pole angle velocity are near 0 which means that the pendulum is fully balanced.