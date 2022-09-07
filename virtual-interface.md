# Virtual Interface
* The virtual interface is a variable that represent the interface instance.
* The virtual interface is used to create a interface instance in the class because the interface is a static component and the system verilog test bench is a dynamic component. we cannot directly declare the interface in the class by using the variable **virtual** we can declare the interface instance in the class

   `synatax: virtual interface_name instance_name;`

interface_name: name of the interface  
instance_name: name of the interface instance can be called in the class with variables Ex: vif.variable;  
* The virtual interface must be initialized in the class pointing to actual interface.
    Declaration of virtual interface in the class
    `Example: Virtual intf vif;  

* Accessing of uninitialized virtual interface result in fatal error.

* The virtual interface can be passed as argument to the task and function methods.    

* The virtual interface can be a property of class and which is  initialized by using the function argument i.e it can call the actual interface in the particular class and create the instance of interface in that class

     `Example: function new(virtual intf vif);`  

* The virtual interface can be passed as argument to the function methods
Calling the actual interface 'intf'  to declare the virtual interface in the class using the procedure or in function argument by using  new() construct. 

*  The interface variables can be accessed by  virtual interface handles inside the class function and task methods as **virtual_instance_name.variable**;  

`Example : vif.a`  

 vif is a virtual_instance_name;  
 a is the variable/property of class  

* The signal virtual interface variable represent the different interface instance in different time through out the simulation time


        syntax: interface <interface_name>();  
               <port_list>;  
                ..........  
                endmodule  
           To connect static(interface module) to   
           to dynamic(class) we use virtual interface  
            class clase_name;
             virtual <interface_name> <interface_instance>;
             .......
           properties;
             .....
           function()
            .....
          endfunction    
            task();
             ......
             endtask
             endclass

Example1: Multiplication of two number

 
