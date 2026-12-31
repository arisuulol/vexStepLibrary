# Using this library from code

Everything goes through `index.csv`. Do not guess file names. A few names exist in two folders, so load by `file`.

## Columns

| column | meaning |
|---|---|
| `name`, `category`, `file` | part name, folder, path relative to this folder |
| `kind` | `part` or `assembly` (an assembly is one STEP file with several solids) |
| `role` | `part` = use this. `sub-part` = a piece of another part, prefer the `part` row. `field` = game field, not a robot part. |
| `size_x_mm`, `size_y_mm`, `size_z_mm` | overall size, measured from the STEP file |
| `min_xyz_mm`, `max_xyz_mm` | corners of the box in the part's own coordinates, so you know where its origin is |
| `solids`, `volume_mm3` | number of solids, total volume |
| `clean_surfaces` | `no` = the original model has small surface errors. The part is fine to place, but cutting or joining it may fail. Empty = not tested. |
| `mass_g`, `mass_basis` | `inventor` = from the original library. `estimated` = volume x 2.68 g/cm3 (aluminum) or 7.85 g/cm3 (steel). Empty = no usable material, so the mass is unknown. |
| `material` | empty when the original has none |

## Names

- Numbers in structure names are hole counts, on VEX's 0.5 in (12.7 mm) grid: `Alu C 1x2x1x35` is a 1x2x1 aluminum C-channel, 35 holes long.
- Some cut channels and angles are 2.2 mm longer than holes x 12.7 mm, because the cut leaves material past the last hole. Use the size columns, not the name, for exact lengths.
- Shaft, standoff, screw and spacer lengths are in inches. Screw lengths leave out the head, which adds about 2.2 mm.
- `HS` = high strength, `LS` = low strength, `6P` / `9P` = chain pitch, `12T` = tooth count.
- Gears, sprockets and wheels ending in `Circle` or `Square` include that shaft insert.

## Load and place a part

Many files are stored in inches. STEP readers convert this for you: the example below gives millimetres.
Parts do not share an origin or a direction, so read `min_xyz_mm` and `max_xyz_mm` before placing one.

```python
import csv
from build123d import import_step, Pos

LIB = "vexStepLibrary"  # path to this folder
rows = list(csv.DictReader(open(f"{LIB}/index.csv", encoding="utf-8")))
row = next(r for r in rows if r["name"] == "Alu C 1x2x1x35" and r["role"] == "part")
channel = Pos(0, 0, 0) * import_step(f"{LIB}/{row['file']}")
```

## Limits

- Hole positions are not in the index. Read them from the geometry or work them out from the 12.7 mm grid.
- `Chain Generator 6P` and `Chain Generator 9P` are fixed example loops of chain. They do not resize.
- `field/High Stakes/VEX High Stakes Full Field.step` is 115 MB and stored with Git LFS. Load it only if you need the whole field.
