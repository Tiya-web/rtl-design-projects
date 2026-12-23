# Verilog Cheat Sheet

My one-page reference for Verilog syntax and rules. The "My notes" lines are in my own words.

## 1. Module structure

```verilog
module and_gate (
    input  wire a,
    input  wire b,
    output wire y
);
    assign y = a & b;
endmodule
```

My notes: AND both 

## 2. wire vs reg

- `wire`: driven by `assign` or by a module output. It holds no value of its own.
- `reg`: assigned inside an `always` block. It does not always mean a flip-flop.

My notes:

## 3. Number formats

```verilog
4'b1010   // 4-bit binary
8'hFF     // 8-bit hex
8'd255    // 8-bit decimal
```

Format: `<width>'<base><value>`

My notes:

## 4. Operators

| Type | Operators |
|------|-----------|
| Bitwise | `&` `\|` `^` `~` |
| Logical | `&&` `\|\|` `!` |
| Reduction | `&a` `\|a` `^a` (combine all bits of `a` into 1 bit) |
| Comparison | `==` `!=` `<` `>` `<=` `>=` |
| Shift | `<<` `>>` |
| Concatenation | `{a, b}` |
| Replication | `{4{a}}` |
| Conditional | `sel ? a : b` |

My notes:

## 5. assign vs always

```verilog
// Combinational logic with assign
assign y = sel ? a : b;

// Combinational logic with always
always @(*) begin
    if (sel) y = a;
    else     y = b;
end

// Sequential logic (a flip-flop)
always @(posedge clk) begin
    q <= d;
end
```

My notes:

## 6. Blocking (=) vs nonblocking (<=)

- Combinational `always @(*)` blocks use `=`.
- Sequential `always @(posedge clk)` blocks use `<=`.
- Never mix them in the same block.

My notes:

## 7. if/else and case

```verilog
always @(*) begin
    case (op)
        2'b00:   y = a + b;
        2'b01:   y = a - b;
        2'b10:   y = a & b;
        default: y = 0;
    endcase
end
```

Always include `else` and `default` in combinational blocks, or you get an unwanted latch.

My notes:

## 8. Resets

```verilog
// Synchronous reset: only checked on the clock edge
always @(posedge clk) begin
    if (rst) q <= 0;
    else     q <= d;
end

// Asynchronous reset: takes effect immediately
always @(posedge clk or posedge rst) begin
    if (rst) q <= 0;
    else     q <= d;
end
```

My notes:

## 9. Instantiating a module

```verilog
and_gate u1 (
    .a(sig1),
    .b(sig2),
    .y(out)
);
```

My notes:

## 10. Basic testbench

```verilog
module tb;
    reg a, b;
    wire y;

    and_gate dut (.a(a), .b(b), .y(y));

    initial begin
        $dumpfile("dump.vcd");
        $dumpvars(0, tb);
        a = 0; b = 0; #10;
        a = 1; b = 0; #10;
        a = 1; b = 1; #10;
        $display("y = %b", y);
        $finish;
    end
endmodule
```

My notes:

## Common mistakes to watch for

- Forgetting `default` or `else`, which creates a latch
- Using `=` in a clocked block
- A missing signal in a sensitivity list (use `@(*)` instead)
- Width mismatches, like adding two 4-bit numbers into a 4-bit result and losing the carry
