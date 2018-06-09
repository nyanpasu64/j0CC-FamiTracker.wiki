## driver.s

```asm
APU_OFFSET  = 0
MMC5_OFFSET = CH_COUNT_2A03 + APU_OFFSET
...
S5B_OFFSET  = CH_COUNT_FDS  + FDS_OFFSET
```

Idea:
```asm
S5B_OFFSET  = FDS_OFFSET + CH_COUNT_FDS
```

## 5B noise (duty cycles)
`var_ch_DutyDefault[]` is a NCHAN-byte array.
`var_ch_DutyCurrent[]` is a NCHAN-byte array.

TODO