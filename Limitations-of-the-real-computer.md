The language for the real IBM computer is a bit poorer then for ideal computer.

1. You can apply any single qbit quantum gates. 
   This is very good, but unfortunately does not allow to create entanglement.

2. The CNOT gate (the only one creating entanglement) can be applyied only on the pair of qbits (q2, qx).
   Only the second qbit varies.

It sounds as a very strong limitation but in fact it is not.

It happens that one can implement any CNOT operation as a composition of CNOT(qx, q2) and the H-gate.
For this it is enough to see that the following diagrams are equivalent

![](https://dal05.objectstorage.softlayer.net/v1/AUTH_f29b0ccd-e82d-410d-9398-69a8524725d0/images-classroom/cnot_reversetvhxy1y40307ldi.png)

This allows to implement CNOT(q2, qx).

And we can implement SWAP(qx, qy) by the following circuit

![](https://dal05.objectstorage.softlayer.net/v1/AUTH_f29b0ccd-e82d-410d-9398-69a8524725d0/images-classroom/swapedtm8jhiv1ckgldi.png)

This allows us to implement any code from ideal computer on real computer.
However the code is longer and this will create some problems.
See the next page.




