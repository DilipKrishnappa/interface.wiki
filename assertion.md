# Disable iff
In some design conditions, we don’t want to proceed with the check if some condition is true. this can be achieved by using **disable iff**. Disable iff disables the property if the expression it is checking is active. This is normally used for reset checking and if reset is active, then property is disabled.  
Below property(p) checks that, if reset is disable and the signal “a” & "b" is high on given posedge of the clock the property is asserted, During this entire sequence, if reset is detected high at any point, the checker will stop. property is deasserted.  
**Syntax:**  
 ` property p;`  
  `@(posedge clk)`  
  `disable iff (condition);`  
`endproperty`  

**Example:**  
   
    property p;  
    @(posedge clk)  
    disable iff (reset) (a&&b);  
    endproperty  
The above example we use reset as the checker. The disable iff is used only inside the property. if reset is deasserted i.e '0' then the property is enabled, the assertion output is obtained. if reset is asserted then the property is disabled, then the assertion output is not obtained/displayed

**code snippet**

       //Design module
       module andgate(  
        input A,  
        input B,  
       output Y,  
       input clk,  
       input rst);  
      assign Y = A&&B;  
      endmodule:andgate  

   //testbench

  
     `module AND_Gate;
   reg A;
reg B;
reg clk;
wire Y;
reg rst;

//Design instantiation
andgate inst(.A(A), .B(B), .Y(Y), .clk(clk), .rst(rst));

  always #5 clk = ~clk;
  initial
  begin
  clk<=1;
  A<=0;
  B<=0;
  rst <=0;//assertion is enabled

  #10
  A<=0;
  B<=1;

  #10
  A<=1;
  B<=0;

  // rst<=1; //assertion is disabled





# ended 
The keyword "ended" is attached to the sequence name, while using more than one sequence in the program, the ending point of the sequences can be used as a synchronization point 

Below in the code snippet property checks that, sequence seq_1 and seq_2 match at the same clock cycle because used the '|->' overlap implication operator. the end point of the sequences does the synchronization.