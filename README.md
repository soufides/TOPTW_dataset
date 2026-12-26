# Solomon-derived TOPTW benchmark instances

These 112 model-ready benchmark inputs accompany Table 3 of *Genetic Algorithm and Beam Search Approaches for Multi-Day Tour Planning with Time Windows: Optimizing Meal Deviation and Waiting Time*. The inputs were prepared from the Solomon-derived source files used in the experiments.

## Find an instance

Open [TOPTW-instance-mapping.xlsx](TOPTW-instance-mapping.xlsx) and filter the **Table 3 ID** or **Original .dat file** column. The workbook lists the original filename, the Solomon source ID, the repository path, and the counts of days, hotel nodes, points of interest (POIs), and restaurants. Repository paths are relative to the repository root.

| Folder | Instances | Table 3 IDs |
| --- | ---: | --- |
| [data/solomon/small/](small/) | 27 | `S_c101_1` through `S_r102_27` |
| [data/solomon/medium/](medium/) | 27 | `M_r102_28` through `M_rc103_54` |
| [data/solomon/large/2_days/](large/2_days/) | 29 | `L_c101_55` through `L_rc108_83` |
| [data/solomon/large/3_days/](large/3_days/) | 29 | `L_c101_84` through `L_rc108_112` |
| [data/solomon/source/](source/) | 29 source files | Solomon-derived inputs used to prepare the benchmark files |

## Naming conventions

Table 3 IDs use `<size>_<Solomon source>_<row number>`. The size prefix is `S` for small, `M` for medium, and `L` for large. The source ID includes the `c`, `r`, or `rc` family. The final number runs from 1 to 112 across Table 3.

The original files keep the names used in the experiments. In the small and medium groups, the final digit gives the number of hotel nodes, and the prefixes `31` and `32` distinguish the three-day configurations. The `31` configuration has 10 POIs and 7 restaurants. The `32` configuration has 12 POIs and 9 restaurants. Large filenames start with `2_` or `3_` for two-day or three-day instances.

| Table 3 ID | Original file |
| --- | --- |
| `S_c101_1` | `C1014.dat` |
| `S_c101_2` | `C1015.dat` |
| `S_r102_27` | `31-R1024.dat` |
| `M_r102_28` | `31-R1025.dat` |
| `L_rc108_83` | `2_rc108.dat` |
| `L_rc108_112` | `3_rc108.dat` |

## Verification against the data files

The workbook matches each Table 3 entry to a unique file using its size group, Solomon source ID, and the sizes of sets `K` (days), `H` (hotel nodes), `P` (POIs), and `R` (restaurants).

**Day-count discrepancy.** Table 3 lists three days for `L_rc108_83`. The corresponding archived file, `2_rc108.dat`, defines two days in `K`. The three-day file, `3_rc108.dat`, corresponds to `L_rc108_112`. Both values appear in the workbook so the difference remains visible.
