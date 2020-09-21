**What is an Ecology model?**

An ecology model is a representation of a natural environment using math and few assumptions.
The set initial conditions for an environment, along with a set of costant, is made up of the number of different species, the allowed area and the interaction matrix which we'll see rules all the prey-predator relationships.

**Library goal**

The main goal of this library is to provide a set of functions capable of set up an environment and monitoring its evolution through time.
Also there's an option to add a constant migration flux to the system to study the relationship between the latter and the population size.

**Two approaches** 

The algorithm is based on a 2018 article called _Diversity patterns from ecological models at dynamical equilibrium_ and it proposes two different approaches:
* **I**ndividual **B**ased **M**odel 
* **D**eterministic **C**ontinuous **M**odel.

The first one consider each species individual as one separate array with its relative energy, the species number and a unique **ID** number to keep track of its evolution. 

**Interaction Matrix**

To rules interaction dynamics between species a *N*x*N* matrix called *gamma* is build, where *N* is the overall species number which represent the sum between basal species and animal species. 

The former includes all the species which occupy the lowest trophic level in the food chain.
They can be thought as the species which convert solar energy into resources for the environment.

In the case of **DCM** there's no need of specify the overall number of species because it is considered infinite. Of course there's no such things in computer science, so a significantly great number **S** (>1000) is taken to represent the number of species.
Each time a species enter the system, a specific number of preys (N_preys) is randomly extracted between 1 and a costant **l**, then N_preys are randomly chosen among the present species, so that the relative gamma components are initialized randomly between 0 and a costant **E**, representing the maximum value of energy gain that a predator can achieve eating a prey.


In the particular case of **IBM** there are two method to build the interaction matrix:

* Random mode (**RM**)
* Cascade mode (**CM**)

**RM** ask for two more arguments: basal species and animal species number.
Then for each species, a random number between 1 and a costant **l** representing the maximum number of preys for a predator is assigned.
So, the relative gamma components are initialized with a random number between 0 and **E**.

**CM** ask only for a number representing the overall number of species allowed in the ecosystem (**N.species**).
Since all the species are encapsulated in a sorted numbered array, it treats all the species as potential predators of all the species with a lower species number S.
First, it computes a chance rate of being a predator as the ratio **l/N. species**, where **l** is a prefixed costant.
Consider a species number **S<sub>x</sub>**, then for each species with **S<sub>i</sub>**<**S<sub>x</sub>** there's a chance that **S<sub>x</sub>** individuals became predator of **S<sub>i</sub>** species.

**IBM**
The individual approach treats all the species as discrete units with unique ID and energy value. 
To initialize an IBM object from its class:

'''ruby
eco_system=IBM(Area, Interaction method)
end
'''

**Workflow**

The algorithm follows few initial steps and then allows to "play" with the ecosystem:
* initialize an **IBM** or **DCM** object
* choose their relative argument values (if any)
* The interaction matrix is build






