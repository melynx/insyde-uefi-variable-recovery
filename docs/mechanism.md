# Failure mechanism

## Normal UEFI enumeration

Linux calls the firmware service `GetNextVariableName()` with an empty name to
start variable enumeration. The firmware must skip variables that do not have
`EFI_VARIABLE_RUNTIME_ACCESS` after `ExitBootServices()`. It must then return
the first variable that does have `EFI_VARIABLE_RUNTIME_ACCESS`.

`ExitBootServices()` ends the boot-service phase and starts the operating-
system runtime phase. After that point, firmware must hide boot-only variables
and keep walking until it finds a runtime variable.

## Broken Insyde enumeration

Here is where Insyde gets it wrong. `VariableRuntimeDxe` checks only the first
live record in the main variable store. If that record lacks
`EFI_VARIABLE_RUNTIME_ACCESS`, the code throws away the main-store search and
calls a fallback-store enumerator.

It should just try the next record. It does not.

This is why the result depends on the history of the variable store:

1. Factory Secure Boot keys occupy the first physical records. Those records
   have runtime access. Enumeration works.
2. Firmware deletes `PK`, `KEK`, `db`, and `dbx` to enter Setup Mode.
3. A boot-service-only record can become the first live record.
4. Runtime enumeration then abandons the main store.
5. Linux creates `efivarfs` entries only for the small fallback list.

Exact `GetVariable()` calls still find hidden variables. The main store remains
present and readable.

## Seeded enumeration

`GetNextVariableName()` also accepts the previous variable name and GUID. When
the caller starts from a known runtime variable inside the main store, the
driver enters its later record loop. That later loop correctly skips records
without runtime access.

The workaround does this:

1. Count the normal empty-name list.
2. Confirm the seed with exact `GetVariable()`.
3. Require the seed to have `EFI_VARIABLE_RUNTIME_ACCESS`.
4. Walk from that seed with `GetNextVariableName()`.
5. Require a larger list and a normal `EFI_NOT_FOUND` end.
6. In `expose=1` mode, create only missing in-memory `efivarfs` entries.

The module does not call `SetVariable()` during recovery.

## Missing attributes on the Lenovo LOQ 15IRX10

On the Lenovo LOQ 15IRX10 (83JE) with BIOS R3CN41WW, the
`VariableRuntimeDxe` handler for factory Secure Boot keys can leave the
`Attributes` output untouched when a zero-length `GetVariable()` probe
returns `EFI_BUFFER_TOO_SMALL`. [UEFI 2.8 §8.2.1](https://uefi.org/sites/default/files/resources/UEFI_Spec_2_8_final.pdf#page=303)
requires the attributes on that return path as well as on `EFI_SUCCESS`.

In a diagnostic run, `PKDefault` was the first rejection after 140 variables.
Its size probe reported 852 bytes and preserved the initial attributes value
with both `0x00000000` and `0xffffffff` as inputs. A read with an 852-byte
buffer returned `EFI_SUCCESS` and attributes `0x06` (boot-service and runtime
access). In the R3CN41WW driver, the factory-key handler takes the
buffer-too-small branch at image offset `0xb5ef` before it reaches the
attribute store at `0xb602`.

When the size probe returns `EFI_BUFFER_TOO_SMALL` with a zero attributes
mask, the module retries once for `PKDefault`, `KEKDefault`, `dbDefault`, or
`dbxDefault` under the UEFI global variable GUID. The retry allocates at most
32 KiB and requires `EFI_SUCCESS`. The original runtime-access check still
applies to the returned attributes, and the temporary data buffer is cleared
when freed.

On kernel `7.3.6-3-cachyos`, the corrected module with `expose=0` returned
`EFI_SUCCESS` and attributes `0x06` for each retry.

| Variable | Bytes returned |
| --- | ---: |
| `PKDefault` | 852 |
| `KEKDefault` | 3,066 |
| `dbDefault` | 8,705 |
| `dbxDefault` | 17,836 |

The empty-start walk returned 12 names. The walk seeded with `PlatformLang`
validated 144 variables. Both walks ended with `EFI_NOT_FOUND`.

## NVRAM parser limits

The NVRAM parser reads physical record order, but firmware can merge several
stores, volatile variables, or vendor-specific formats into one logical list.
The physical order is useful evidence, not proof.

The module treats the parser result as a candidate. It still checks the seed
with exact `GetVariable()` and a seeded firmware walk. If Linux cannot read a
live SPI device, use a known seed such as `PlatformLang` or run the UEFI probe.

The full Lenovo disassembly, instruction offsets, and source-level repair are
in [Lenovo QSCN33WW `VariableRuntimeDxe` analysis](lenovo-bios-analysis.md).
