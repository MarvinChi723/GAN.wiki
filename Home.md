# GAN(Generative Adversarial Network)
## Definition:
GAN is a generative model, and here we means model that takes a training set, consisting of samples drawn from a distribution P_data, and learns to represent an estimate of that distribution somehow. GAN is designed focus primarily on sample generation although it is possible to design GANs to do other tasks.

1. maximum likelihood estimation:
the basic idea of maximum likelihood is to define a model that provides an estimate of a probability distribution, parameterised by parameter θ.

* maximum likelihood = minimising KL divergence
* KL divergence: is a measure (but not a metric) of the non-symmetric difference between two probability distributions P and Q. is a measure of the information gained when one revises one's beliefs from the prior probability distribution Q to the posterior probability distribution P. Math defination:
  ![alt text](https://wikimedia.org/api/rest_v1/media/math/render/svg/b1c44a164308ced602825bacc5122ca7d4715c78)
---
## The classification of GAN:
  ![alt text](https://monaen.gitbooks.io/computer-vision-learning-notes/content/assets/Screenshot%20from%202017-01-09%2001:18:27.png)

1. Markov Chain: a process satisfies the **Markov property** if one can make predictions for the future of the process based solely on its present state just as well as one could knowing the process's full history; i.e., conditional on the present state of the system, its future and past states are independent.
* Markov property: A stochastic process has the Markov property if the conditional probability distribution of future states of the process (conditional on both past and present states) depends only upon the present state, not on the sequence of events that preceded it. 
2. Boltzmann machine: A Boltzmann machine is a type of stochastic recurrent neural network and Markov Random Field
3. Empirical distribution function: It is the distribution function associated with the empirical measure of a sample. This cumulative distribution function is a step function that jumps up by 1/n at each of the n data points. Its value at any specified value of the measured variable is the fraction of observations of the measured variable that are less than or equal to the specified value.
  ![alt text](https://en.wikipedia.org/wiki/Empirical_distribution_function#/media/File:Empirical_CDF.png)