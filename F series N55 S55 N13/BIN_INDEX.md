# F series N55 / S55 / N13 - bin index

Every file ID in this folder has three files:

- `<ID>.xdf` - the TunerPro definition.
- `<ID>_original.bin` - 4 MiB full-flash image (Bosch MEVD17.2.x DME).
- `<ID>_MapSwitchBase.bin` - the same image with one contiguous ~44 KB block of
  the calibration area rewritten (see [MapSwitchBase](#mapswitchbase)).

All values below were read directly from the `_original.bin` files. Columns
marked *inferred* are interpretations of the label string, not values stored
in the file.

## File ID format

`<SWFL 8 hex digits><version 3 bytes>`, e.g. `00001A84 1D 28 01` = SWFL
`00001A84`, version `029.040.001` (each version byte read as decimal).

## Identifiers stored in the bin

| Item | Location | Format |
|---|---|---|
| Bootloader (SWFL + version) | `0x3FFD8F`, 7 bytes | `ID(4) ver(3)` |
| Software (SWFL + version) | `0x3FFD01`, 7 bytes | `ID(4) ver(3)`, equals the file ID |
| Calibration (ID + version) | `0x1FFD01`, 7 bytes | `ID(4) ver(3)` |
| Label string | ASCII, search for `#MEVD17` | `#<DME>#<C-sample>#DST#<variant label>#<cal ID string>#<build>` |

The same software version can ship with different calibration IDs, so
matching the SWFL alone does not identify a variant; compare the calibration
ID too.

## Index

| File ID | Engine | Chassis (*inferred*) | Gearbox (*inferred*) | Region (*inferred*) | DME | Software | Bootloader | Calibration | Label / build |
|---|---|---|---|---|---|---|---|---|---|
| `00000D07596401` | N55 B30 | F010 | AG (auto) | ULEV2 (US), MSA2 | MEVD17.2 | `00000D07` 089.100.001 | `000007D0` 003.029.001 | `00000F7B` 089.100.006 | `75B98G6B` / `98GVIEX5` |
| `00000E2B3B0A01` | N13 B16 | F020 | HG/AG | EU5 | MEVD17.2.5 | `00000E2B` 059.010.001 | `00000E2A` 003.049.001 | `00000FE0` 059.010.007 | `9ZX99T0B` / `00000FE0_059_010_007` |
| `00000FEF81A001` | N55 B30 | F030 | HG/AG | ULEV2 (US), MSA2 | MEVD17.2.6 | `00000FEF` 129.160.001 | `00000FEE` 003.089.001 | `00000FF3` 129.160.007 | `75P9EJ0B` / `9EJHMEX6` |
| `00001A841D1401` | **S55 B30** | F080 (M3/M4) | **HG (6MT)** | **US** | MEVD17.2.G | `00001A84` 029.020.001 | `00001A83` 010.059.002 | `0000260C` 029.020.242 | `6MC9ECCB` / `506_S55_BG2_US_242` |
| `00001A841D2801` | **S55 B30** | F080 (M3/M4) | **HG (6MT)** | **US** | MEVD17.2.G | `00001A84` 029.040.001 | `00001A83` 010.059.002 | `0000260C` 029.040.254 | `6MC9ED0B` / `510_S55_BG2_US_254` |
| `00001C41279601` | N55 B30 | F030 | HG/AG | ULEV2 (US), MSA2 | MEVD17.2.6 (header) / .S (variant) | `00001C41` 039.150.001 | `00001C19` 003.049.001 | `00001D79` 039.150.001 | `75S9EI0B` / `9EITAEX0` |
| `000021571D8202` | N55 O0 B30 | F030 | HS | ULEV2 (US), MSA2 | MEVD17.2.G | `00002157` 029.130.002 | `000019DC` 001.069.001 | `00002518` 029.130.009 | `75Q9EF0B` / `9EFUEEX8` |
| `000021571DAA01` | N55 B30 | F030 | HG/AG | ULEV2 (US), MSA2 | MEVD17.2.G | `00002157` 029.170.001 | `000019DC` 001.069.001 | `000020DF` 029.170.003 | `75Q9J00B` / `9J0JMEX2` |
| `000021571DBE01` | N55 B30 | F025 (Allrad) | AG | EU6, MSA2 | MEVD17.2.G | `00002157` 029.190.001 | `000019DC` 001.079.002 | `000021E1` 029.190.001 | `75Q9K10B` / `9K1JGBX0` |
| `00002DF2132801` | N55 T0 B30 | F087 (M2) | **DKG** | EU6 | MEVD17.2.G | `00002DF2` 019.040.001 | `000019DC` 001.069.001 | `00002DFA` 019.040.035 | `75Z9G0AB` / `506_N55_F087_EU6_DKG_035` |
| `00005BA8134601` | **S55 B30** | F080 (M3/M4) | **HG (6MT)** | **US** | MEVD17.2.G | `00005BA8` 019.070.001 | `00005BA6` 011.019.001 | `00005ABE` 019.070.037 | `6MC9EEBB` / `530_S55_US_37_` |
| `00005BA8135001` | **S55 B30** | F080 (M3/M4) | **HG (6MT)** | **US** | MEVD17.2.G | `00005BA8` 019.080.001 | `00005BA6` 011.019.002 | `00005ABE` 019.080.042 | `6MC9EEEB` / `509_S55_US_42_` |
| `00005BA8135A01` | **S55 B30** | F080 (M3/M4) | **HG (6MT)** | **US** | MEVD17.2.G | `00005BA8` 019.090.001 | `00005BA6` 011.019.002 | `00005ABE` 019.090.044 | `6MC2EEGB` / `490_S55_US_44_` |

Notes:

- All bins except `00000D07596401` contain the Bosch number `1037528872`;
  `00000D07596401` contains `1037507190` and `00002DF2132801` contains
  `1033433222`.
- The S55 bins in this folder are all labeled `HG-US`. There is no EU6 S55
  file and no DKG S55 file in this folder.
- Chassis, gearbox and region are read from the label string
  (`...-F080-HG-US`, `...-F087-DKG-EU6`, ...). Abbreviations that are not
  obvious (`HS`, `HGAG`, `PVL`, `BHDP`, `CVO`, `SWT`, `M0`, `O0`, `T0`, `LL`,
  `RL`, `BG2`) are left uninterpreted or marked as inferred.

## S55 code and calibration differences

Compared in 64 KiB blocks:

- Software `00001A84` 029.040.001 exists with more than one calibration (for
  example `0000260C` in `00001A841D2801`). Another image with the same software
  but a different calibration (a DKG EU6 S55, calibration `0000260B`) differs
  from `00001A841D2801` only in block 1 (`0x10000`) and blocks 24-29 and 31
  (`0x180000-0x1FFFFF`, calibration); executable code is identical. That image
  is not part of this folder.
- Different software version: `00001A841D1401` (029.020.001) vs
  `00001A841D2801` (029.040.001) differ in code (blocks 2-21, 23, 34-55) as
  well as calibration.
- `00005BA8` 019.070 vs 019.080 differ by a small amount (~37 KB, including
  code in blocks 2 and 34). 019.090 differs substantially from both.
- `00001A84` and `00005BA8` are different code bases.

## MapSwitchBase

For every ID the `_MapSwitchBase.bin` differs from `_original.bin` by about
42,000 bytes within one contiguous ~44 KB window inside the calibration area
(starting between `0x1CC93C` and `0x1DF0CC` depending on the file) and nowhere
else. The name suggests a base prepared for map switching; the purpose of the
rewritten block has not been confirmed.
