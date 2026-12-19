# Mission 3 submission

- Name: Brian Mai
- Student ID/email: BRIAN.MAI74@login.cuny.edu
- Section: 01
- Algorithm: Q-learning
- Observations: animal_distance, cart_position, pole_angle, pole_angular_velocity, cos_theta, cart_velocity
- Actions: -10, -1, 0, 1, 10
- Reward function: 1 x alive each step + 1 x cart position + 1 x pole angle
- Steps balanced: 160
- Mean cart offset: 48.7% of half-track

## Explanations

### Reward

I chose this reward function because I thought that the agent would learn faster if it rewarded an upright pole with a pole angle of 0 a lot because this would teach the agent that this behavior is desired. Also, I thought that the agent would benefit from getting rewarded for staying alive and keeping the pendulum from losing balance.

### Observation

I chose these observations because I thought that the pole angle, pole angular velocity, and cos(theta) would help provide the needed information for the agent to keep the pole balanced while both the cart position and cart velocity can help the agent avoid collisions with the animal, maintaining a good position. Also, I thought that having the distance to the animal can help the agent with avoiding contact with the animal.

### Action

I chose these actions because I thought that initially, the agent can learn faster with larger forces of -10 and +10, while not being too high at -15 and +15 where it may struggle to learn and then can use smaller forces of -1 and +1 in order to slowly balance itself out without having to overshoot itself. Finally, the zero-force would allow it to remain balanced without moving when it has achieved a state in which it needs to do so.

### Policy_Map

The preferred push and state value tells me what my agent has learned about when it comes to what it thinks is the best action to perform and state to be in depending on the given pole angle and pole angular velocity. For example, my agent only prefers to apply a large positive force whenever the pole angle is greater than 0 and the pole angular velocity is between 0 and 1. Also, my agent has learned that the best state to be in is one where the pole angle and pole angular velocity is close to 0, meaning that the pole is fully balanced.