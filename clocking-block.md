Example D_flipflop
Here the DUT trigger at the negative edge clock and test triggered at the positive edge clock.  
The test(Tb) drive the random values 'd' to the DUT. the DUT sample the value and  drive the 'q' to the Tb  

**1st clock cycle @#0**  
Initially the D_flipflop value are indeterministic state i.e d=1'dx and q=1'dx for DUT and TB  

output:

![image](https://user-images.githubusercontent.com/110412474/190886641-84dcb413-06da-4a4d-b07b-ef8150e37967.png)

`DUT side [0]=d_tb_drive:x q_dut_sample:x`  
 `test side [3]=d_tb_drive:x q_dut_sample:x`
