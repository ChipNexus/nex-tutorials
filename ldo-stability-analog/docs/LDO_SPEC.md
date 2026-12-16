# LDO1V2 Design Specification

Revision C. Block owner: power management team.

## 1. Function

Low-dropout linear regulator, 1.8 V input, 1.2 V output, supplying the digital core domain. PMOS pass device, single-stage error amplifier, external output capacitor.

Design data: library `ldo_lib`, cell `ldo` (regulator), cell `ldo_tb` (testbench with supply, reference, load, output capacitor and loop probe `Prb`).

## 2. Electrical requirements

| ID | Parameter | Condition | Min | Typ | Max | Unit |
|---|---|---|---|---|---|---|
| E1 | Input voltage | | | 1.8 | | V |
| E2 | Output voltage | all sign-off conditions | 1.188 | 1.200 | 1.212 | V |
| E3 | Load current | | 0.1 | | 50 | mA |
| E4 | Loop phase margin | all sign-off conditions | 45 | | | deg |

## 3. Sign-off conditions

Every requirement marked "all sign-off conditions" must hold at each combination of:

- Process corner: NN, SS, FF
- Temperature: -40 C, 27 C, 125 C
- Load current: 100 uA, 1 mA, 10 mA, 50 mA

That is 36 conditions. A result at the typical corner only is not a sign-off.

## 4. Output capacitor

| Revision | Part | Capacitance | ESR |
|---|---|---|---|
| A, B | Tantalum, original BOM | 2 uF | 4 ohm |
| C | Low-ESR replacement (ECN-0417, original part end of life) | 2 uF | 0.9 ohm |

The replacement part is fixed by the board BOM. The testbench design variables are `cout` and `resr`; their values must match the current revision. Loop stability (E4) has not been re-verified since the change to revision C.

## 5. Design constraints for any change

The error amplifier is the block open to change: its device dimensions and its compensation. Any change must respect:

- C1. The output capacitor and its ESR are not design freedoms (section 4).
- C2. The pass device size and the feedback divider are frozen: they set dropout and E2.
- C3. Any added on-chip capacitance is limited to 20 pF in total.
- C4. A change must not add a DC current path or raise the bias current.
- C5. A fix is accepted only when all 36 sign-off conditions pass E2 and E4 with the fix in place.
- C6. A fix must leave guard band for layout parasitics: at least 50 deg phase margin at every sign-off condition.
