# SWYNEX-Document-timing-and-results
Digital Controller Timing & Simulation


1. Overview & Workflow

Behavioral timing simulation and validation of a synchronous digital controller in Python (Google Colab).
1. Data Prep: Preserved practice-data (3).csv (T01–T16) untouched as original_practice_data.csv with case_id kept as text.
2. Simulation: Evaluated synchronous logic across T01–T16 plus two synthetic edge cases (T17 missing input, T18 invalid input) into working_simulation_output.csv.
3. Waveforms & Validation: Plotted waveform_timing_diagram.png and logged results in validation-template.csv.

2. Timing Assumptions & Logic

• Clock: 100 MHz (10 ns period, 50% duty cycle) | Propagation Delay (\(t_{pd}\)): 2 ns
• Controller Rule:
	• reset == 1 → output = 0 (highest priority)
	• reset == 0 & enable == 1 → output = input_a AND input_b
	• reset == 0 & enable == 0 → output = 0
	• Empty or non-binary inputs raise ERR_MISSING_INPUT or ERR_CONSTRAINT_VIOLATION (no silent replacement).

3. Waveform & Validation Summary

• T08 (70–80 ns): reset=0, enable=1, input_a=1, input_b=1 drives observed_output HIGH at 72 ns (2 ns delay).
• T16 (150–160 ns): reset=1 overrides enable=1, keeping observed_output at 0.

Test ID	Scenario	Expected	Observed	Status	Evidence
T01
	Normal active (T08)	1	1	PASS	High pulse at t = 72–82 ns
T02
	Missing input (T17)	ERR_MISSING_INPUT	ERR_MISSING_INPUT	PASS	Flagged at t = 160–170 ns
T03
	Constraint violation (T18)	ERR_CONSTRAINT_VIOLATION	ERR_CONSTRAINT_VIOLATION	PASS	Flagged at t = 170–180 ns


