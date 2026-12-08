## EEG Cap Node Placement (21-Channel, 10-20 Standard Layout)

View from above the head. Nose is at the top; the subject's left is on the left.

<p align="center">
 <img width="1200" height="1440" alt="eeg-21ch-layout-dark" src="https://github.com/user-attachments/assets/bf5a5664-66fd-429b-9f4e-8c0eac62c52e" />
</p>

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