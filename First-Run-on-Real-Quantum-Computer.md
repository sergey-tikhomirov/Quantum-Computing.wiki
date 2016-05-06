There are two differences between simulation of quantum computer and real one.

1. Not all circuits for the simulator can be implemented in the language of real computer.

2. Real quantum computer is not perfect. It creates little errors during the execution. This can be a curse or a bless.

## Restrictions on circuits

In real IBM quantum processor CNOT gate can be implemented only on one qbit Q2.
Since CNOT is the only available gate creating entanglement it is a huge restriction.

![](https://github.com/sergey-tikhomirov/Quantum-Computing/blob/master/RealEntangled/TopologyRestriction.png)

Initially I wanted to execute code which entangle all 5 qbits but finally
I executed only circuit entangling only 2 qbits.

## Imperfect realization.

Qbits behaves slightly different from abstract model. In particular it can spontaneously jump from 0 to 1 and vice verse.
Because of this for the circuit on quantum computer there are 3 possible way of execution.

1. Simulator with ideal conditions. In this case all qbits in simulation are interpreted as abstract qbits.

2. Simulator with realistic conditions. It is still a simulation, but behavior of qbits is simulated taking into account imperfections of the realization of the quantum computer.

3. Real experiment. 

## Entanglement of 2 qbits.

I considered the simplest code creating entangled states.

![](https://github.com/sergey-tikhomirov/Quantum-Computing/blob/master/RealEntangled/Entangled.png)

This code should create the state in which Q0 = Q2 and are 0 or 1 with probability 1/2. This is confirmed by simulator with ideal conditions.

![](https://github.com/sergey-tikhomirov/Quantum-Computing/blob/master/RealEntangled/EntangledRes1.png)

The simulator with realistic conditions gives slightly different result.

![](https://github.com/sergey-tikhomirov/Quantum-Computing/blob/master/RealEntangled/EntangledRes2.png)

Note that states (Q0, Q2) = (0, 1) and (Q0, Q2) = (1, 0) appear with small but nonzero probability.

Finally the execution on real processor gives (this result was obtained not by me, but by another user).

![](https://github.com/sergey-tikhomirov/Quantum-Computing/blob/master/RealEntangled/Cached.png)

## Entanglement of 2 qbits with additional not.

I considered the same code as in the previous example but additionally added not operator for the second variable.

![](https://github.com/sergey-tikhomirov/Quantum-Computing/blob/master/RealEntangled/EntangledNot.png)

I expected that not operator will change the value of both Q0, Q2, since I expected they are entangled. But in fact I got
Q0 = !Q2. This behavior was shown by all three experiments. 

Simulator with ideal conditions.

![](https://github.com/sergey-tikhomirov/Quantum-Computing/blob/master/RealEntangled/EntangledNotRes1.png)

Simulator with realistic conditions.

![](https://github.com/sergey-tikhomirov/Quantum-Computing/blob/master/RealEntangled/EntangledNotRes2.png)

Execution on real processor (made by me).

![](https://github.com/sergey-tikhomirov/Quantum-Computing/blob/master/RealEntangled/EntangledNotResReal.png)

So, my understanding of the entangled notion should be revisited.
