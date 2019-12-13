### ECREATE

| Bytes | Value                     | Comment   |
|-------|---------------------------|-----------|
| 8     | 0x0045544145524345        | "ECREATE" |
| 4     | SECS.SSAFRAMESIZE         |           |
| 8     | SECS.SIZE                 |           |
| 44    | 0                         | Reserved  |

### EADD
| Bytes | Value                     | Comment   |
|-------|---------------------------|-----------|
| 8     | 0x0000000044444145        | "EADD"    |
| 8     | TMP_ENCLAVEOFFSET         |           |
| 48    | SCRATCH_SECINFO[375:0]    |           |