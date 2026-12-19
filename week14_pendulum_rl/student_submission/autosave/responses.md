# Autosaved RL pendulum responses

- Name: Brian Mai
- Student ID/email: BRIAN.MAI74@login.cuny.edu
- Section: 01

## Reflective check-ins

### action_demo_takeaway

I noticed that without a zero-force action, the agent can never stop pushing and can't fully balance because always applying a non-zero force on it will cause it to always move left or right.

### algorithm_policy_map_texture

I noticed that the blockier map is the Q-table map and that the DQN map is smoother because each bin for the Q-table is independent while the neutral network for DQN interpolates between states with nearby states sharing weights.

### algorithm_table_size

**Choice:** It has 8 times as many rows

### background_design_parts

I noticed that one number the agent observes is the cart position, one action that it can take is to apply a zero-force action, and one behavior that rewarding a pole angle of zero encourages is for the pole to stay upright and the pendulum to stay balanced.

### ethical_observation_vs_reward

I noticed that the agent can observe the animal, but it will only care if the reward function penalizes contact with the animal heavily so that the agent learns not to take actions that will collide with the animal. If the agent can see the animal but the reward never penalizes contact, it would not avoid the animal because it doesn't learn that an action that causes collision with the animal is bad.

### evaluation_replay_curve_DQN_170

I noticed that the graph showed that late in training, the reward the agent learned from and the CartPole scare increased very quickly with the CartPole score reaching near 140, but still didn't grow as fast as Q-learning. In the replay, I saw that the cart was centered and balancing decently at first, but it then steered to the right and lost balance.

### evaluation_replay_curve_Q-learning_120

### evaluation_replay_curve_Q-learning_200

The graph showed that late in training, the reward that the agent learned from was growing very quickly and that the CartPole score was also growing very fast late in training with a score near 300 at the end. In the replay, the cart is ended up near the center and the pole ended up relatively balanced, moving gently to converge there.

### evaluation_replay_curve_Q-learning_300

### evaluation_replay_curve_Q-learning_400

The graph showed that late in training, the reward that the agent learned from started to go up again after dropping a little bit and the CartPole score began to start dropping again after growing a lot, dropping to around 100. In the replay, the cart went to the right initially and was able to balance the pole upright for a little bit before losing control and swinging while it was moving to the left.

### evaluation_replay_curve_Q-learning_500

I noticed that the graph showed that late in training, the reward that the agent learned from and the CarPole score started to drop with the CarPole score finishing around the 100 area. In the replay, I saw that the cart started to the left of the center and continued to move left in order to avoid the animal in the center and was initially keeping the pole very balanced, but once it was very far left, it started to lose some control with pole starting to lean more towards the right side.

### observation_demo_takeaway

I noticed that my longest run used cart position, cart velocity, and pole angular velocity. It balanced for 180 of the 300 steps. One reason extra observations can help Q-learning, resulting in this combination doing better than my own combination, is that it gives it more useful information like how the pole is rotating with the pole angular velocity.

### pendulum_state_variables

I noticed that the angle tells me how much the pendulum is leaning and that the angular velocity tells me how much the pendulum is rotating with the pendulum not rotating with a pole angular velocity of 0.

### policy_map_reading_DQN_170

I noticed that the preferred action depends on the pole angular velocity. In the region where pole angle is negative, positive, or zero, the agent prefers to apply a large negative force if the pole angular velocity is less than 0 and prefers to apply a large positive force if the pole angular velocity is greater than 0. In the blue region where the pole angular velocity is mostly less than or equal 0, the state is centered and balanced near 0, but is in a non-preferred state the further away it is from zero.

### policy_map_reading_Q-learning_120

### policy_map_reading_Q-learning_200

I noticed that in the region where pole angle is 0, the agent prefers to apply 0 cart force. In that gray region where pole angle is 0, the state of the cart and pole is centered and balanced.

### policy_map_reading_Q-learning_300

### policy_map_reading_Q-learning_400

In the region where pole angle is greater than 0 degrees, the agent prefers to apply a large negative force. In the dark blue region where the pole angle is greater than 0, it is showing a state where the pole is not balanced at all and thus a large negative force should be applied on it.

### policy_map_reading_Q-learning_500

I noticed that in the region where pole angle is 0, the agent prefers to mostly apply a strong negative force, but also applies a small positive force sometimes that is basically zero. In the peach region where the pole angle is less than 0 and the pole angular velocity is roughly between -2 and 0, the state that is showing is one where the cart is away from the animal in the center and almost balanced where only a small positive force close to zero is applied.

### reward_abs_angle

I noticed that a signed pole angle would reward one side and punish the other, but absolute value would count both directions the same, either rewarding or punishing both the same. For balancing, -1 x |pole angle| is better than -1 x pole angle because it treats both sides the same by punishing leaning to either side.

### reward_demo_objective

I noticed that one agent balanced while the other spun the pole because for balancing the pole, the reward made balancing worth a positive value while spinning was worth a negative value. For spinning the pole, the reward made balancing worth a negative value while spinning was worth a positive value.

## Mission explanations

### mission_1

**Reward:** I chose this reward function of reward = 1.00 * alive each step + -2.00 * abs(1.00 * cart position [-1,1]) + 4.00 * cos(1.00 * pole angle [-pi,pi]) because I thought that it would be helpful to reward staying alive which teaches the agent to keep the pole upright. Also, in order to teach the agent to keep the cart centered and the pole balanced, I thought that the reward function should punish the cart position for being either left or right, but not zero and that it should reward an upright pole with a pole angle of 0.

**Observation:** I chose these observations because I thought that the agent only needed cart position to learn to keep the cart centered at 0, but didn't need the cart velocity. I chose pole angle, pole angular velocity, and cos(theta) because I thought that this information would be useful to the agent in learning to keep the pole upright at an angle of 0.

**Action:** I chose these actions because I thought that initially, the agent should apply strong forces like -15 and +15 to train quickly, but then could pivot later to smaller and gentler forces like -2 and +2 to not overshoot centering the cart or balancing pole, and can finally use a force of 0 when the cart and pole were fully balanced in order to remain balanced.

**Policy Map:** The preferred push and state value tells me what specific pushes my agent learned in order to keep the pendulum balanced depending on the given pole angle and pole angle velocity. For example, the preferred push and state value tells me that when both the pole angle and the pole angular velocity are negative, the agent prefers a strong negative force of -15. Also, those values tell me that the preferred states with the largest predicted value are when the pole angle and pole angle velocity are near 0 which means that the pendulum is fully balanced.

### mission_2

**Reward:** I chose the reward function reward = 1.00 * alive each step + -2.00 * abs(1.00 * cart position [-1,1]) + 4.00 * cos(1.00 * pole angle [-pi,pi]) because I thought that the agent should be rewarded for keeping the pole upright by giving a higher weight for keeping  the pole angle at 0. Also, I thought that punishing the cart from being offset to the left or the right would help the agent to learn to keep the cart centered.

**Observation:** I chose these observations because I thought that pole angle, pole angular velocity, and cos(theta) would provide useful information for helping keep the pole balanced. Also, I decided to add cart velocity alongside cart position to provide more information to keep the cart centered because the agent was struggling to balance for more than 100 steps before adding cart velocity.

**Action:** I chose these actions because I thought that initially, having a large positive force, which was increased to -30 and +30, would help the agent learn even faster before pivoting to more gentle forces of -2 and +2 to perfect the centering and balancing. Finally, I thought that it can learn to apply a zero-force action when the cart was fully centered and the pole was fully balanced.

**Policy Map:** The preferred push and state value tells me what the agent learned to be the best action and the preferred state depending on the specific pole value and pole angular velocity. For example, the values tell me that my agent mostly prefers large positive forces in the upper red region when the pole angular velocity is greater than 0 and prefers large negative forces in the lower blue region when the pole angular velocity is less than 0. Also, these values tell me that my agent learned that the preferred state is one where the pendulum is balanced with a pole angle and pole angular velocity of 0.

### mission_3

**Reward:** I chose this reward function because I thought that the agent would learn faster if it rewarded an upright pole with a pole angle of 0 a lot because this would teach the agent that this behavior is desired. Also, I thought that the agent would benefit from getting rewarded for staying alive and keeping the pendulum from losing balance.

**Observation:** I chose these observations because I thought that the pole angle, pole angular velocity, and cos(theta) would help provide the needed information for the agent to keep the pole balanced while both the cart position and cart velocity can help the agent avoid collisions with the animal, maintaining a good position. Also, I thought that having the distance to the animal can help the agent with avoiding contact with the animal.

**Action:** I chose these actions because I thought that initially, the agent can learn faster with larger forces of -10 and +10, while not being too high at -15 and +15 where it may struggle to learn and then can use smaller forces of -1 and +1 in order to slowly balance itself out without having to overshoot itself. Finally, the zero-force would allow it to remain balanced without moving when it has achieved a state in which it needs to do so.

**Policy Map:** The preferred push and state value tells me what my agent has learned about when it comes to what it thinks is the best action to perform and state to be in depending on the given pole angle and pole angular velocity. For example, my agent only prefers to apply a large positive force whenever the pole angle is greater than 0 and the pole angular velocity is between 0 and 1. Also, my agent has learned that the best state to be in is one where the pole angle and pole angular velocity is close to 0, meaning that the pole is fully balanced.

## Final reflection

This activity made me more interested in continuing to work on robotics and any other engineering related work. This activity also made me more motivated to explore more about reinforcement learning and how to train agents well. The value that I see in connecting technical work with human and ethical considerations is being able to create things that can improve the lives of people while also respecting human dignity. The thing that stood out to me in this activity was the difference in performance between Q-learning and DQN because I thought that they might have done a bit more similarly despite their differences.
