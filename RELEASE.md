# 0.2.5

- No archive folder (NUU Flint Task 1362). `folders:` has no `Mesh/Archive/` entry. The type file has no `Archive` row. An archived artifact stays in its folder with the status `archived`. The flat section `Mesh/Sections/(Section) Archive/` holds the old archive files, and no skill moves a new file there.
- The shard installs no dashboard (NUU Flint Task 1375). `install:` has no entry for `Mesh/(Dashboard) Learn.md`, and the payload `install/inst-lrn-dashboard.md` is deleted. An install of this version deletes an installed `(Dashboard) Learn.md` that has no change. A changed copy stays, and the lock record stops listing it. No init, skill, workflow, template, or knowledge file names the dashboard now.

# 0.2.4

- The dependency on the Flint shard accepts any version (`"@nuucognition/flint": ""`), so the shard works with Flint 0.3.x and with Flint 0.4.0 (NUU Flint Task 1129).

# 0.1.0

- Initial shard scaffold
