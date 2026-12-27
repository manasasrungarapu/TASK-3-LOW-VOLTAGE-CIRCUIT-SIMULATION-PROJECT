TASK-3-SIMULATED-TOLERANCE
SWYNEX-INTERNSHIP-LOW VOLAGE CIRCUIT SIMULATION 

In Task 3, I simulated how resistor tolerances affect a low-voltage DC circuit. I took five inputs—case ID, voltage, series resistance, load resistance, and tolerance percentage—and compared the nominal case with the minimum and maximum tolerance cases.
For each circuit, I calculated current, load voltage, power dissipation, total power, and efficiency using Python. I also checked all four corner combinations of minimum and maximum resistance to find the worst-case load voltage and power.
One neat thing I noticed is that even with a symmetric ±2% tolerance, the power change isn't symmetric—it goes up by 2.04% when resistance drops, and down by 1.96% when resistance increases.
Finally, I added input validation with four test cases—normal input, missing data, negative resistance, and 100% tolerance—so invalid rows are flagged instead of silently fixed. Everything runs in a single Python script with CSV outputs and a short README documenting assumptions and limitations.
1.I compared nominal vs. ±tolerance cases in a DC series circuit.
2.and Built a reproducible Python script (current, voltage, power, efficiency + 4-corner worst case).
3.A symmetric resistance tolerance gives an asymmetric power swing (P = V²/R).
4.I validated with 4 test cases (normal, missing input, negative resistance, 100% tolerance) and documented assumptions/limitations.
I tested the script against four cases so it never silently fills in missing data or crashes on bad inputs:
​T01 – Normal input: CASE-0001 matched my hand calculations to 4 decimal places (PASS).
​T02 – Missing input: A blank load_ohm was rejected with a clear error message instead of being replaced (PASS).
​T03 – Negative resistance: resistance_ohm = -100 was flagged as non-physical and rejected (PASS).
​T04 – Boundary case: tolerance_pct = 100 was rejected so minimum resistance can't hit 0 Ω and cause division by zero (PASS).
​Assumptions and Limitations:
The circuit is modeled as an ideal DC steady-state series resistive circuit.
​Real-world effects like temperature drift, power supply ripple, wire inductance/capacitance, and non-linear loads are not included.
​Since practice-data-synthetic.csv is synthetic, re-run the script with the actual practice-data.csv to get results for the original dataset.