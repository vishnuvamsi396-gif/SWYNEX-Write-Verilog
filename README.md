# SWYNEX Task 2: Write Verilog

## Design
`output_y = (~reset) & enable & input_a & input_b`
All ports are one bit. Reset is active high and dominates the output. There is no clock or state.

## Data and files
The supplied data has 16 synthetic binary vectors. The expected output is one bit; no physical units are specified.
`controller.v` is the synthesizable module; `tb.v` is the self-checking testbench. `inputs/` contains the supplied data, dictionary and validation template. Results are in `validation-results.csv` and `simulation.log`.

## Run
From the project root with Icarus Verilog:
```
iverilog -g2012 -o /tmp/swynex_task2_tb controller.v tb.v
vvp /tmp/swynex_task2_tb
```

## Validation
Icarus Verilog passed all 16 supplied vectors and three synthetic checks. X and Z propagate X when the other terms are active; active reset forces zero even with a missing input.
The testbench rejects malformed or nonbinary rows among the first 16, but does not check extra rows. X and Z checks are simulation diagnostics, not a hardware validation circuit. Testing does not cover timing or physical implementation.
