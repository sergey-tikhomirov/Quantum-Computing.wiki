# Quantum computers for beginners

_Assume that you have a rabbit.    
Let somebody gives you one more rabbit.    
So now if you count your rabbits, you have exactly 2 rabbits:  
1 + 1 = 2.  
This is the arithmetic._  

Now lets us pass to [quantum computers](https://en.wikipedia.org/wiki/Quantum_computing).

## Single quantum bit

The basics of quantum computers are quantum bits or qbits.

Normal bit have two states 0 or 1 (no or yes).  
The state of quantum bit is more involved:
it is in state 0 with probability p and state 1 with probability q.
I will write this state as  

**p|0>,**  
**q|1>**.

For example if it is with probability 75% in the state 0 and with probability 25% in the state 1 then I write

**0.75|0>,**  
**0.25|1>**.

To describe a state of a qbit we need to provide pair of two numbers (p, q), whose sum is equal to 1.

Those strange states are called [quantum superposition](https://en.wikipedia.org/wiki/Quantum_superposition) and is one of the miracles of quantum mechanics. The most famous superposition state is [Schrodinger's cat](https://en.wikipedia.org/wiki/Schr%C3%B6dinger%27s_cat).

## Multiple qbits
In the description of a single qBit I almost cite Canadian Prime Minister Justin Trudeau
https://www.youtube.com/watch?v=4ZBLSjF56S8

Single qBit is indeed more complex object than a normal bit. But people were able to create more complex states earlier as well: we can consider level of magnetization, level of electric current etc... This will lead us to [analog computers](https://en.wikipedia.org/wiki/Analog_computer), which lost their competition to digital computers because of lack of precision.

The same is applicable to quantum computers, they have not very high precision as well.
However we are still excited about them because of their scaling properties, described below.

Consider 3 qbit system. Totally we have 8 different states **|000>, |001>, |010>, |011>, |100>, |101>, |110>, |111>** and to describe the state of 3qbits we need 8 different numbers  

**a0|000>    
a1|001>    
a2|010>    
a3|011>    
a4|100>    
a5|101>    
a6|110>    
a7|111>**.  

To describe each single qbit we need 2 numbers, but for 3 qbits we need 8 numbers. Note that 8 > 2+2+2. Joint state of 3 qbits is more reach than individual state of 3 qbits.

On 3 qbits this difference is mild. But if we consider 10 qbits. There will be 2^10 = 1024 possible states and we will need 1024 numbers to describe the state. This is still achievable by normal computers. But if we have 1000 qbits, then the current state of the system will be described by 2^1000 numbers.

When you do some operation with quantum bits you in fact make operation on those numbers. So potentially you simultaneously do 2^1000 operations. Quantum computers are difficult, but advantage of doing so many operations in a single time is a good stimulus to work on them.

This is why I am excited about quantum computers. 

## Entangled states

If you are curious enough you should suggest that I had a bug in the previous subsection.
Indeed, let us come back to the 3 qbit example.  
The state of the first qbit is described by numbers (p0, q0).
The second -- (p1, q1).
The third -- (p2, q2).

Then probability to be in the state |000> should be p0*p1*p2 and so  

**a0 = p0 p1 p2**.  

Applying similar calculations we can get a1 = p0*p1*q2, etc..., a7 =q0*q1*q2.
And so we described 8 numbers (a0, ... a7) by 6 numbers (p0, q0, p1, q1, p2, q2) and lost exponential scaling.

This consideration assumes that random variables described by (p0, q0), (p1, q1), (p2, q2) are independent.
In general this is not correct and we can make quantum particles dependent. This state is called
[entangled state](https://en.wikipedia.org/wiki/Quantum_entanglement). It is one of the miracles and magic of quantum mechanics. Entanglement is the origin of [quantum teleportation](https://en.wikipedia.org/wiki/Quantum_teleportation) and in completely counter intuitive.

As an example of entangled state we can consider state of 3 qbits

**0.5|000>  
0.5|111>**  

It has a name [GHZ-state](https://en.wikipedia.org/wiki/Greenberger%E2%80%93Horne%E2%80%93Zeilinger_state) and is a source for several paradoxes. It cannot be obtained by product of states of individual qbits. Despite of it mathematical simplicity it was (according to wikipedia) for the first time observed only in 1998.

The problem of entangled states is that they are very unstable and can unpredictably change under very small interaction with the environment. The same problem is applicable to superposition and this is a reason, why it is so difficult to construct a real quantum computer.

## Measurement

The problem of quantum mechanics is that even that the state of a single qbit is described by 2 numbers there is no way to get/read/measure those numbers. It has origin in the basic laws of quantum mechanics and [Heisenberg uncertainty principle](https://en.wikipedia.org/wiki/Uncertainty_principle). The only thing which you can do is to _measure_ the state of a single qbit. 
If it was described by (p, q) then  
* with probability p it will change it state to 0, and you get 0 as the result of measurement  
* with probability q it will change it state to 1, and you get 1 as the result of measurement.

This is quite difficult operation, which is necessarily not deterministic. 
Because of this all your quantum algorithms have to follow completely different logic.

In fact I do not know good analog of quantum operations in the normal world and do not know how to give intuitive explanation of what is going on.

## What's next

Mathematical description of quantum computers is even more involved. In the next text we will  
* see that probabilities, describing the state are in fact complex numbers,
* use tensor products to describe scaling laws of quantum computers,
* and see which type of operations we are allowed to do with those states.
