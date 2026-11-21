# 0.2.5

- No archive folder (NUU Flint Task 1362). `folders:` has no `Mesh/Archive/` entry. The type file has no `Archive` row. An archived artifact stays in its folder with the status `archived`. The flat section `Mesh/Sections/(Section) Archive/` holds the old archive files, and no skill moves a new file there.

# 0.2.4

- The dependency on the Flint shard accepts any version (`"@nuucognition/flint": ""`), so the shard works with Flint 0.3.x and with Flint 0.4.0 (NUU Flint Task 1129).

# 0.1.0

- Initial shard scaffold
