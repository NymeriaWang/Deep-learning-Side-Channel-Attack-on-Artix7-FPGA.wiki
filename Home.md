# Deep Learning Side Channel Attack on Artix-7 FPGA implementation of AES

Software implementations of AES are relatively easy to break by using side-channel analysis because instructions are computed sequentially. In hardware implementations, computations are performed in parallel. Therefore, Deep-learning Side-channel AttackS (DL-SCAs) for hardware implementations is inherently more difficult, especially in advanced technologies. The latest result on Xilinx Artix7 FPGA implementation can be found here :https://eprint.iacr.org/2020/373.pdf , which uses 260 traces to break it. 

In software implementations of AES, leakage is time-dependent and samples are less noisy since instructions are carried out one by one. This makes deep-learning models easier to learn features from traces. On the other hand, hardware implementations of AES execute instructions in parallel. Therefore, traces captured from hardware implementations overlap features of all subkeys, which makes side-channel analysis inherently more difficult, especially in advanced technology. For example, the 8-bit microcontroller executes 16 SBox computations sequentially. To recover each key byte, an attacker can build a specialized model on the specific part of the trace. However, FPGAs execute all 16 SBox computations in parallel and a model built for only one subkey needs to handle the overlap caused by other 15 SBox computations. This makes the single-model attack less efficient.

In side-channel attack, an attack point is a selected intermediate state which can be used to describe the power consumption. Unlike software implementations of AES, the switching activity is known to be the dominant fraction of the total power consumed by a CMOS device. This is why a common attack point for hardware implementations is the XORed value between the input and output of the last round. The following picture shows how I made the label for the training set.


![FPGA attack point](https://github.com/NymeriaWang/Deep-learning-Side-Channel-Attack-on-Artix7-FPGA/blob/main/pic/FPGA_attack_point.png)

