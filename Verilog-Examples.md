### Module
```
module <name>(
    <ports/generics>
);
    <constant-parameters>
    <registers/wires>
    <instances>
    <processes>
    <assignents>
endmodule
```

### Ports
```
input <name1>,                // Input
input [x:y] <name2>, <name3>, // Multiple array "x downto y" inputs
inout <name4>,                // Simultaneus in- and output
output <name4>                // Output
```

### Registers / Wires
```
reg <name1>, <name2>; // Registers (Save Data at end of clock cycle)
wire [x:y] <name3>;   // Wire "from x downto y" (Transmits data almost instantly)
```

### Parameters
```
parameter <name>;           // Generic (in port definition)
parameter <name> = <value>; // Constant
```

### Instantionation
```
<module> #(
    <parameter-ass1>,
    <parameter-ass2>
) <instance> (
    <port-ass1>,
    <port-ass2>
);
```

### Assignments
```
.<port>(<connection/value>)
.<parameter(<connection/value>)
```