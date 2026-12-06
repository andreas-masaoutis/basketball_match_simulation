# Simulating a basketball match

The objectives of this project are:

- to simulate a basketball match and 
- to calibrate the simulation using data from an actual basketball league


## The game mechanics

We present a simplified microsimulation of the game mechanics:

- The distribution of seconds a team has possession of the ball follows a Poisson distribution with a mean of 10 seconds. The max number of seconds for each possession is 24, as per the game regulations.

- During a possession a team might not be able to complete an offence, with a probability of 0.25

- If the team does complete an offence, they might score 0, 1, 2, or 3 points, with the followibg probabilities respectively: 0.75, 0.050, 0.150, 0.050

- Every time a team does not score, this leads to a change in possession.

- There is a 50/50 chance of a team winning the jump-ball in the beginning of the first quarter.  At the start of quarters 2, 3 and 4, teams alternate possessions, as per the game regulations.

- The match at regular time might end as a draw. In that case, there is a five minutes overtime, with its own jump-ball.

- We run the simulation for 10000 times and create a probability distribution for total points and also score difference.


## The calibration

We use Play-By-Play data from the NBA for the calibration. The initial simulation uses generic estimates for the needed probabilities, but we can do better than that:

- We first compare the distribution of total points and also of score difference, between the simulation and the NBA.

- We then calculate from the NBA data, the various probabilites we use in the simulation

- Finally, we adjust the probabilities and run the simulation again. We compare again between the simulated and the real data; have we done any better?

- What else can we do for our simulation to be more realistic?


