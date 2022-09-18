Example D_flipflop
Here the DUT trigger at the negative edge clock and test triggered at the positive edge clock.  
The test(Tb) drive the random values 'd' to the DUT. the DUT sample the value and  drive the 'q' to the Tb  

**1st duty cycle @(negedge dut & posedge test) **  
The 1-duty cycle is 10ns.
Initially the D_flipflop value are indeterministic state i.e d=1'dx and q=1'dx for DUT and TB  

output:

![image](https://user-images.githubusercontent.com/110412474/190886641-84dcb413-06da-4a4d-b07b-ef8150e37967.png)

`DUT side [0]=d_tb_drive:x q_dut_sample:x`  
 `test side [3]=d_tb_drive:x q_dut_sample:x`  

Here at negative edge the DUT is triggered 
default input #1step and output #0
input #1step: denotes the negative time delay from the edge of the clock(negative edge). when all the input are ready and steady for the sample. the sampling the signal is done before the edge of clock.
output #0 :  At the negative edge (DUT) at #0 it drive the sampled value i.e output skew.

![@5ns paint](https://user-images.githubusercontent.com/110412474/190887852-dc27b953-8346-4b87-b6a2-20b78ed0ce54.jpg)


DUT side [5]=d_tb_drive:0 q_dut_sample:0

**2nd duty cycle @(posedge clk & negedge clk)**

at the positive edge the test is triggered  
wave form @posedge clock  

![image](https://user-images.githubusercontent.com/110412474/190888014-4bbe0ae1-2133-48c0-a4f6-cce58c4519f3.png)

display statement output: test side[13]=d_tb_drive:0 q_dut_sample:0