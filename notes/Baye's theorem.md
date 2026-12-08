if $A_1,\dots,A_n$ is a [[Partition (probability theory)|partition]] of a [[Sample space|sample space]], then the [[Posterior probability|posterior probabilities]] of the events $A_i$ [[Conditional probability|conditional]] on an [[Events|event]] $B$ can be obtained from the [[Probability|probabilities]] $P(A_i)$ and $P(B|A_i)$ using the formula

$$
P(A_i|B)=\frac{P(A_i)P(B|A_i)}{\sum^n_{j=1}P(A_j)P(B|A_j)}
$$

in simpler terms,

Baye's theorem is stated mathematically as

$$
P(A|B)=\frac{P(B|A)P(A)}{P(B)}
$$

where $A$ and $B$ are [[Events|events]] and $P(B)\neq0$.

* $P(A|B)$ is a [[Conditional probability|conditional probability]]: the probability of event $A$ occurring given that $B$ is true, also called the [[Posterior probability|posterior]] of $A$ given $B$
*  $P(B|A)$ is a conditional probability: the probability of event $B$ occurring given that $A$ is true, also called the [[Posterior probability|posterior]] of $B$ given $A$
* $P(A)$ and $P(B)$ are the probabilities of observing $A$ and $B$ respectively without any given conditions. $P(A)$, the quantity of interest, is often called "the prior probability" (prior to new evidence), technically both can be called prior, conditioned, or [[Marginal distribution|marginal probabilities]].
