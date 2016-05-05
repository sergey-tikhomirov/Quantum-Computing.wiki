IBM announced public access to a quantum computer with 5 q-bits.

To use it one has to register on [http://www.research.ibm.com/quantum/](http://www.research.ibm.com/quantum/)

After this you will have an access to the simulator.
By some more complicated rules, which I did not understand yet, 
one would be able to execute the code on a real computer.
Note that real computer will have some restrictions comparing to a real simulator.

Examples of my code for the simulator.
* Superposition
* Entangled states
* Full entangled 5 qbits

## Simple superposition

The code in graphical environment 
![](https://github.com/sergey-tikhomirov/Quantum-Computing/blob/master/Superposition/Code.png)

or in text form (IBM provides only graphical editor)

![](https://github.com/sergey-tikhomirov/Quantum-Computing/blob/master/Superposition/Code%20text.png)

This code consists of two steps

1. Application of Hadamar gate. In this particular case it would create a qbit in the state corresponding to probability 1/2 of 0 and probability 1/2 of 1. Or in more complicated language its state is (|0> +|1>)/sqrt(2).

2. Measuring the value of this qbit. The result of the measurement is indefinite and it is 0 with probability 1/2 and it is 1 with probability 1/2.

The result provided by the simulator is 

![](https://github.com/sergey-tikhomirov/Quantum-Computing/blob/master/Superposition/Result.png)



