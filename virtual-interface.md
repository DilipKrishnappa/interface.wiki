# Virtual Interface
* The virtual interface is a variable that represent the interface instance.
* The virtual interface is used to create a interface instance in the class because the interface is a static component and the system verilog test bench is a dynamic component. we cannot directly declare the interface in the class by using the variable **virtual** we can declare the interface instance in the class

   `synatax: virtual interface_name instance_name;`

interface_name: name of the interface
instance_name: name of the interface instance can be called in the class with variables Ex: vif.variable;
* The virtual interface must be declared before using it in the program. 
    Declaration of virtual interface in the class
    `Example: Virtual intf vif;
* Accessing of uninitialized virtual interface result in fatal error
* 