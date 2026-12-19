# Mission 2 submission

- Name: Brian Mai
- Student ID/email: BRIAN.MAI74@login.cuny.edu
- Section: 01
- Algorithm: DQN
- Observations: cart_position, pole_angle, pole_angular_velocity, cos_theta, cart_velocity
- Actions: -30, -2, 0, 2, 30
- Reward function: 1 x alive each step + 1 x cart position + 1 x pole angle
- Steps balanced: 120
- Mean cart offset: 12.6% of half-track

## Explanations

### Reward

I chose the reward function reward = 1.00 * alive each step + -2.00 * abs(1.00 * cart position [-1,1]) + 4.00 * cos(1.00 * pole angle [-pi,pi]) because I thought that the agent should be rewarded for keeping the pole upright by giving a higher weight for keeping  the pole angle at 0. Also, I thought that punishing the cart from being offset to the left or the right would help the agent to learn to keep the cart centered.

### Observation

I chose these observations because I thought that pole angle, pole angular velocity, and cos(theta) would provide useful information for helping keep the pole balanced. Also, I decided to add cart velocity alongside cart position to provide more information to keep the cart centered because the agent was struggling to balance for more than 100 steps before adding cart velocity.

### Action

I chose these actions because I thought that initially, having a large positive force, which was increased to -30 and +30, would help the agent learn even faster before pivoting to more gentle forces of -2 and +2 to perfect the centering and balancing. Finally, I thought that it can learn to apply a zero-force action when the cart was fully centered and the pole was fully balanced.

### Policy_Map

The preferred push and state value tells me what the agent learned to be the best action and the preferred state depending on the specific pole value and pole angular velocity. For example, the values tell me that my agent mostly prefers large positive forces in the upper red region when the pole angular velocity is greater than 0 and prefers large negative forces in the lower blue region when the pole angular velocity is less than 0. Also, these values tell me that my agent learned that the preferred state is one where the pendulum is balanced with a pole angle and pole angular velocity of 0.