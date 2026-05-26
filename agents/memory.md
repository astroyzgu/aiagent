# 项目记忆 (Project memory)

任务发布器与子代理的跨轮次备忘。**只追加**新条目；除非用户要求整理，否则不删除历史记录。

## 使用方式

- **读取**：每轮拟定计划或派发任务之前。
- **写入**：确认新事实、用户决策、子代理结论或失败教训之后。
- 每条尽量简短、可复用；一条要点一个 bullet。

---

## 条目 (Entries)

<!-- 新条目写在下方。格式：

### YYYY-MM-DD — 简短标题

- 事实或决策
- 相关路径或列名

-->

### 2026-05-24 — tasks.md run complete

- Read-only data root: `/Users/deepastro/soft/justpipe/data/desi/spectro/data`
- Nights: `20210610` (166 EXPID dirs, files present), `20220610` (201 EXPID dirs, **no files**)
- Layout: `spectro/data/NIGHT/EXPID/`; common prefixes: `request`, `guide`, `pm`, `coordinates`, `fiberassign`, `centroids`, `checksum`
- Sample FITS `coordinates-*.fits`: HDU `COORDS`, headers `NIGHT`, `EXPID`
- Deliverables: `plans/plan_of_datamodel_*.md`, `test1/sql_ingest/out/metadata.db`
- Ingest test: 47 file rows from 5 exposures; web test: stub pass without system `sphinx-build`

### 2026-05-24 — iteration 2 (notebook + concrete docs)

- SQL API: `test1/sql_ingest/metadata_db.py` — `ingest_all`, `run_sql`, `run_sql_df`, `QUERY_*` constants, FTS5 `files_fts`
- Notebook: `test1/sql_ingest/metadata_index.ipynb` (ingest → queries → export CSV)
- Plans: `plans/plan_of_datamodel_sql2.md`, `plans/plan_of_datamodel_web2.md`
- Web: `test1/web_build/doc/spectro_data.rst` + `_static/file_inventory.csv` from DB
- v2 ingest test: 75 file rows, 10 exposures; incremental `mtime` skip supported

### 2026-05-24 — iteration 3 (simplified)

- API: `ingest`, `connect`, `query`, `export_csv` only (`metadata_db.py`); aliases `ingest_all` / `run_sql` kept
- Dropped: FTS, `exposures` table, `QUERY_*` constants, `meta_json`, migrations
- Plans: canonical `plan_of_datamodel_sql3.md`, `plan_of_datamodel_web3.md`; v0–v2 archived
- Notebook: 4 cells

### 2026-05-24 — main/ primary work dir

- Code moved to `main/sql_ingest/`, `main/web_build/` (clean port from test1)
- SQL test (2×): `python3 main/sql_ingest/test_ingest.py` → 47 file rows, 5 expids/night cap
- Web test (2×): `bash main/web_build/test_build.sh` → stub ok (no system `sphinx-build`)
- CSV: `main/web_build/doc/_static/file_inventory.csv` from `export_csv`
- Plans `*3.md` paths updated to `main/`

### 2026-05-24 — sql_ingest 注释

- `main/sql_ingest/`：`metadata_db.py`、notebook 四步流程与可选脚本头注释已补充（中英简要）
