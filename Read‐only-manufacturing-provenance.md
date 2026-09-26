
## Read-only manufacturing provenance

`CONFIG_CUSTOMER_INFO` defaults on for nRF52. Startup emits a concise diagnostic;
the console `info` command includes one `customer info:` summary line (status,
format and identity). Use `customer` for the full manufacturing
report; `info` retains the current firmware/board information. nRF54 builds
exclude the reader, parser, and command. Set `CONFIG_CUSTOMER_INFO=n` to omit
the feature and its command/help entry.

The generic reader snapshots CUSTOMER words 16..31 at `0x100010C0` (64 bytes
into CUSTOMER). This is a record-location convention, **not a claim that the
space is unused on every device**. Normally words 0..15 are not inspected;
SK boards can opt into the board-owned legacy reader described below. Some older
Nordic DFU implementations assign device information to word 0. There is no
arbitrary record scanning, UICR write/erase, NVS copy, or provisioning command.
Confirm ownership before any separate manufacturing tool uses this location.
Debug/factory erase operations can destroy UICR records.

### SNCI version 1 record

This is a new generic format, not the SK-specific `SKT0` format.
All multibyte integers are little-endian; offsets below are relative to the
64-byte record, not the beginning of CUSTOMER. Do not serialize a C struct.

| Offset | Size | Field |
| --- | --- | --- |
| 0 | 4 | ASCII magic `SNCI` |
| 4 | 2 | Schema version, `1` |
| 6 | 2 | Record length, `64` |
| 8 | 8 | Manufacturer namespace, 1–7 characters plus NUL/zero padding |
| 16 | 2 | Product ID in that manufacturer's namespace; zero is valid |
| 18 | 2 | Hardware revision; zero is valid |
| 20 | 16 | Batch identifier, 1–15 characters plus NUL/zero padding |
| 36 | 4 | Decimal `YYYYMMDD`; zero means not recorded |
| 40 | 4 | Factory application version components; all `FF` means not recorded |
| 44 | 16 | Producer-supplied SHA-256 prefix; all `FF` means not recorded |
| 60 | 4 | CRC-32/ISO-HDLC of bytes 0..59 |

Both identifiers permit uppercase ASCII letters, digits, and single internal
hyphens; empty, unterminated, leading/trailing/doubled-hyphen identifiers and
nonzero padding are rejected. A nonzero date must be a valid Gregorian date
in years 1000..9999. Manufacturer namespaces are producer-agreed short labels,
not a centrally registered identifier or a manufacturer-authentication scheme.
Unknown namespaces and product IDs remain valid diagnostic data.

CRC uses reflected polynomial `0xEDB88320`, initial value `0xFFFFFFFF`, final
XOR `0xFFFFFFFF`, and is stored little-endian. The standard `123456789` check
value is `0xCBF43926`. The SHA-256 prefix is opaque producer metadata: it is not
recomputed against the running firmware. Neither field authenticates origin.
Factory version is never replaced with the currently running firmware version.

The report distinguishes `absent` (the inspected record span or spans are all
`FF`), `unrecognized` (unknown magic), `unsupported` (unknown recognized schema),
`invalid` (bad length, CRC or format-specific fields), and `valid`.
Unknown schema/magic does not establish CRC validity. Nonvalid records do not
publish decoded manufacturing fields or reuse an earlier successful report.

### Optional SNCI identity comparison

SNCI identity is independent of record validity. By default it is `not_checked`;
no physical identity is inferred from a firmware board target or USB ID.
To compare an explicitly assigned SNCI identity, configure all of:

```ini
CONFIG_CUSTOMER_INFO_CHECK_IDENTITY=y
CONFIG_CUSTOMER_INFO_EXPECTED_MANUFACTURER="ACME-7"
CONFIG_CUSTOMER_INFO_EXPECTED_PRODUCT_ID=4660
CONFIG_CUSTOMER_INFO_EXPECTED_HARDWARE_REVISION=0
```

A blank namespace or either numeric expectation left at `-1` disables
comparison. Explicit zero values compare normally, not as wildcards. A valid
record then reports `match` or `mismatch`; neither mismatch nor any invalid
record changes boot, calibration, pairing or OTA behavior.

### Board-owned SKT0 compatibility

The SK P00/P10 board packages enable `CONFIG_CUSTOMER_INFO_SKT0` in their
existing UF2 defconfigs. Its independent Kconfig and legacy identity options
live in [`boards/kemopati/sk_common/Kconfig.customer_info`](boards/kemopati/sk_common/Kconfig.customer_info),
loaded by each selected SK board's `Kconfig`; there is no duplicate declaration
in the application Kconfig.

| Board | `CUSTOMER_INFO_SKT0_PRODUCT_ID` | `CUSTOMER_INFO_SKT0_HARDWARE_REVISION` |
| --- | --- | --- |
| SK P00 | 1 | 0 |
| SK P10 | 1 | 10 |

Each SK `board.c` implements `customer_info_read_board_variant()`: it snapshots
CUSTOMER words 0..15 at `0x10001080` and applies the board's numeric identity
expectations. Both boards share the pure decoder in
[`boards/kemopati/sk_common/customer_info_skt0.c`](boards/kemopati/sk_common/customer_info_skt0.c).
The application owns only SNCI parsing, the compatibility call and unified
reporting; it does not contain the SKT0 register reader or field validator.
Non-SK boards do not compile the shared SK decoder or provide that hook.

Selection is deterministic:

1. Inspect slot B (the generic SNCI location) first. Any non-erased B is
   authoritative, including corrupt, unrecognized or unsupported records.
2. Only if B is entirely `FF` and compatibility is enabled, call the board
   reader for SKT0 in slot A. Both slots erased means `absent`.
3. Never mask a bad B record with an apparently valid A record. This is legacy
   format selection, not redundant-slot recovery or record migration.

`customer` explicitly reports the format and physical source. SKT0 retains its
original product/hardware IDs, generation, region, batch, date, four-byte
factory version and 16-byte hash prefix. It does not acquire a synthetic
manufacturer namespace. Schema and generation must both be 1; the date is
mandatory and Gregorian-valid; region is two uppercase ASCII letters, not an
ISO-country whitelist; the two reserved bytes must be `FF`. Batch syntax and
CRC follow the original format. Unlike SNCI, all-`FF` version/hash bytes are
opaque recorded values, not missing-field sentinels.

Legacy identity comparison is independent of SNCI's optional namespace-based
comparison. Both configured legacy IDs must be nonnegative; `-1` leaves it
`not_checked`, and zero is a real value. A mismatch remains diagnostic only.
Set `CONFIG_CUSTOMER_INFO_SKT0=n` to disable legacy reads. Setting the master
`CONFIG_CUSTOMER_INFO=n` also excludes the reader/decoder; board preference and
identity values may remain configured but are inert.

Host coverage (`make -C tests/host/customer_info check` from this repository)
compiles the production parser and reader with temporary CRC/MMIO adapters.
It is not proof of physical-device contents or ownership of CUSTOMER storage.