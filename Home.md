**What is an Ecology model?**

An ecology model is a representation of a natural environment using math and few assumptions.
The set initial conditions for an environment is made up of the number of different species, the allowed area, the interaction matrix and the migration flux intensity.

**Library goal**

The main goal of this library is to provide a set of functions capable of set up an environment and monitoring its evolution through time.
Also there's an option to add a constant migration flux to the system to study the relationship between the latter and the population size.

**Two approaches** 

The algorithm is based on a 2018 article called _Diversity patterns from ecological models at dynamical equilibrium_ and it proposes two different approaches:
* **I**ndividual **B**ased **M**odel 
* **D**eterministic **C**ontinuous **M**odel.

The first one consider each species individual as one separate array with a



