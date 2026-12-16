# Project rules

- The design requirements, sign-off conditions and change constraints are in `docs/LDO_SPEC.md`. Read it before judging any result or proposing any change, and cite the requirement or constraint ID you rely on.
- A stability result is only valid as the full sign-off sweep defined in the spec. Report it as a table with one row per condition, each with its measured phase margin and output voltage, and state the worst case.
- Before recommending a design change, try it in simulation at the failing conditions on a copy of the exported netlist, and report the measured result next to the estimate. Never recommend a change on hand calculation alone.
- Find fixes by experiment, not by derivation. Once the failing conditions are characterised, pick candidate changes from a short qualitative argument and send them to trial simulation straight away. Do not work out component values or pole and zero positions analytically first.
- Do not edit a schematic until the engineer has approved the change.
- After any schematic change, re-export the netlist and rerun the full sign-off sweep before reporting the change as done.
- State as a result only what a simulation in this session shows. Label hand estimates as estimates.
