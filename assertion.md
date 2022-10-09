# Disable iff
In some design conditions, we don’t want to proceed with the check if some condition is true. this can be achieved by using **disable iff**. Disable iff disables the property if the expression it is checking is active. This is normally used for reset checking and if reset is active, then property is disabled.  
Below property(p) checks that, if reset is disable and the signal “a” & "b" is high on given posedge of the clock the property is asserted, During this entire sequence, if reset is detected high at any point, the checker will stop. property is deasserted.  

# ended 
The keyword "ended" is attached to the sequence name, while using more than one sequence in the program, the ending point of the sequences can be used as a synchronization point 

Below in the code snippet property checks that, sequence seq_1 and seq_2 match at the same clock cycle because used the '|->' overlap implication operator. the end point of the sequences does the synchronization.