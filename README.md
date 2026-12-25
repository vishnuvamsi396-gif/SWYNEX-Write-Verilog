\# SWYNEX Task 2: Write Verilog



\## Specification

The controller is combinational: `output\_y = (\~reset) \& enable \& input\_a \& input\_b`. All ports are one bit. Reset is active high and dominates the output. With reset low, the output is high only when enable, input\_a and input\_b are all high. There is no clock, storage or state.



\## Data and files

The supplied CSV contains 16 synthetic binary vectors; the one-bit inputs are reset, enable, input\_a and input\_b. expected\_output is the expected bit. No physical units are specified.

`controller.v` implements the logic; `tb.v` tests it. `inputs/` contains the supplied data, dictionary and template.

Results are in `validation-results.csv` and `simulation.log`.



\## Reproduce

From the project root with Icarus Verilog installed:

```

iverilog -g2012 -o /tmp/swynex\_task2\_tb controller.v tb.v

vvp /tmp/swynex\_task2\_tb

```

\## Validation

The simulation passed all 16 supplied vectors and three synthetic checks. X and Z propagate X when the other terms are active; reset forces zero even with a missing input.

The testbench rejects malformed or nonbinary CSV rows. X and Z checks are simulation diagnostics, not a hardware input-validation circuit.

The testbench reads the first 16 rows in the supplied order; it does not check for extra rows. Results are simulation only, not timing or physical verification.



