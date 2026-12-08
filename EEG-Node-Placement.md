# EEG Cap Node Placement

## 1. Standard Layout (21-Channel, 10-20 System)

View from above the head. Nose is at the top; the subject's left is on the left.

<p align="center">
  <img width="450" alt="eeg-21ch-layout-dark" src="https://github.com/user-attachments/assets/bf5a5664-66fd-429b-9f4e-8c0eac62c52e" />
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

**Total:** 19 recording electrodes + GND + REF = 21 ports

**Naming convention:** Odd numbers = left hemisphere, even numbers = right hemisphere, "z" = midline (zero).

---

## 2. Headset Cable Maps

Each gray electrode cable is numbered. These maps show which cable number sits in each port.
If a cable comes out, put it back in the **same port** using this map.

### Headset 1

<p align="center">
  <img width="450" alt="headset1-cable-map" src="https://github.com/user-attachments/assets/2973a75c-9586-447d-9c47-6a0714115d27" />
</p>


| Region      | Port | Cable # | Port | Cable # | Port | Cable # |
|-------------|------|---------|------|---------|------|---------|
| Pre-frontal | Fp1  | 16      | —    | —       | Fp2  | 20      |
| Ground      | —    | —       | **GND** | **5** | —    | —       |
| Frontal     | F7   | 6       | Fz   | *N/C*   | F8   | 19      |
| Frontal     | F3   | 11      | —    | —       | F4   | 14      |
| Central     | T3   | 18      | Cz   | *N/C*   | T4   | 13      |
| Central     | C3   | 3       | —    | —       | C4   | 7       |
| Reference   | —    | —       | **REF** | *TBD* | —    | —       |
| Parietal    | P3   | 4       | Pz   | 8       | P4   | 21      |
| Temporal    | T5   | 9       | —    | —       | T6   | 17      |
| Occipital   | O1   | 15      | —    | —       | O2   | 2       |

**Columns:** Left hemisphere · Midline · Right hemisphere
**N/C** = not connected (port left empty)

**In use:** 17 electrode cables + GND + REF · **Empty ports:** Fz, Cz
**Unassigned cables:** 1, 10, 12

### Headset 2

*Coming soon.*