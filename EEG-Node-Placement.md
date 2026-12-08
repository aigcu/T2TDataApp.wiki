## EEG Cap Node Placement (21-Channel, 10-20 Standard Layout)

View from above the head. Nose is at the top; the subject's left is on the left.

```
                        FRONT (Nose)
                             ^
                            / \
             ( Fp1 )---------+----------( Fp2 )
                             |
                          [ GND ]
                             |
       ( F7 )     ( F3 )   ( Fz )   ( F4 )     ( F8 )
                             |
 ((T3))---( C3 )-----------( Cz )-----------( C4 )---((T4))
(L ear)                      |                       (R ear)
                          [ REF ]
                             |
       ( T5 )     ( P3 )   ( Pz )   ( P4 )     ( T6 )
                             |
                ( O1 )-------+--------( O2 )

                        BACK (Inion)
```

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