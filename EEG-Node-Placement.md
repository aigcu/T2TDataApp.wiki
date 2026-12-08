## EEG Cap Node Placement (21-Channel, 10-20 Standard Layout)

View from above the head. Nose is at the top; the subject's left is on the left.

![EEG 21-channel node placement](<img width="600" height="720" alt="eeg-21ch-layout" src="https://github.com/user-attachments/assets/59218b77-d07e-44ce-a0f4-f9da4aa276ed" />)

### Electrode Reference Table

| Region         | Left (odd) | Midline (z) | Right (even) |
|----------------|------------|-------------|--------------|
| Pre-frontal    | Fp1        | —           | Fp2          |
| Frontal        | F7, F3     | Fz          | F4, F8       |
| Central        | C3         | Cz          | C4           |
| Temporal       | T3, T5     | —           | T4, T6       |
| Parietal       | P3         | Pz          | P4           |
| Occipital      | O1         | —           | O2           |
| **Ground**     | —          | **GND** (between Fp line and Fz) | — |
| **Reference**  | —          | **REF** (between Cz and Pz)      | — |

**Total:** 19 recording electrodes + GND + REF = 21 channels

**Naming convention:** Odd numbers = left hemisphere, even numbers = right hemisphere, "z" = midline (zero).