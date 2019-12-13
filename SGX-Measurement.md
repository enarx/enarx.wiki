### ECREATE

| Bytes | Value                     | Comment   |
|-------|---------------------------|-----------|
| 8     | 0x0045544145524345        | "ECREATE" |
| 4     | SECS.SSAFRAMESIZE         |           |
| 8     | SECS.SIZE                 |           |
| 44    | 0                         | Reserved  |

### EADD
The below table describes the contents of `TMPUPDATEFIELD`.

| Bytes | Value                     | Comment                           |
|-------|---------------------------|-----------------------------------|
| 8     | 0x0000000044444145        | "EADD"                            |
| 8     | TMP_ENCLAVEOFFSET         | Page addr - enclave base addr     |
| 48    | SCRATCH_SECINFO[375:0]    | Copied from source page SECINFO   |

A SHA256 hash is taken of the current `SECS.MRENCLAVE:TMPUPDATEFIELD`. The enclave's MRENCLAVE update counter is increased.