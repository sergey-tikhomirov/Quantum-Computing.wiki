IBM announced public access to a quantum computer with 5 q-bits.

To use it one has to register on [http://www.research.ibm.com/quantum/](http://www.research.ibm.com/quantum/)

After this you will have an access to the simulator.
By some more complicated rules, which I did not understand yet, 
one would be able to execute the code on a real quantum computer.
Real computer as announced will have some restrictions comparing to the simulator.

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

## Simple entanglement

The code in graphical environment 
![](https://github.com/sergey-tikhomirov/Quantum-Computing/blob/master/Entangled/Code.png)

and text form 

![](https://github.com/sergey-tikhomirov/Quantum-Computing/blob/master/Entangled/Code%20text.png)

This code consists of three steps

1. Application of Hadamar gate as in the previous example.

2. Application of CNot gate (+ on the diagram), which reverse the Q1 qbit if Q0 is 1. 

3. Measuring the values of this qbits. The idle (yellow) gate was doing nothing and can be omitted. Simple mathematical exercise tells that if Q0 is 0 then Q1 is 0 as well and if Q0 is 1 then Q1 is 1. So in both cases Q0 = Q1. 

The result provided by the simulator matches to the theoretical considerations.

![](https://github.com/sergey-tikhomirov/Quantum-Computing/blob/master/Entangled/Result.png)

## Entanglement of all 5 qbits

The code implementing entanglement of all qbits is an extension of the previous example 

![](https://github.com/sergey-tikhomirov/Quantum-Computing/blob/master/5Entangled/Code.png)

The result should create a state Q0 = Q1 = Q2 = Q3 = Q4. This is confirmed by experiment, but result is too long to upload it here.

