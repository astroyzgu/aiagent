# Project structure and permissions

## Writable (agents may create/modify)

```
ai_build_desidatamodel/
├── agents/          # Dispatcher config, plan, memory, tasks
├── plans/           # Documentation and SQL plans
├── main/            # Primary work dir (sql_ingest, web_build)
└── test1/           # Legacy prototype; see test1/README.md
```

## Read-only

| Path | Purpose |
|------|---------|
| `/Users/deepastro/soft/justpipe/data/desi/spectro/data` | DESI raw spectro data (`NIGHT/EXPID/`) |

## Layout

```
ai_build_desidatamodel/
├── agents/
│   ├── agent.md, agent.en.md, tasks.md, plan.md, memory.md
│   ├── STRUCTURE.md, TODO.md
│   └── *_METHOD.md, GENERAL_RULE.md
├── plans/
│   ├── plan_of_datamodel_sql3.md   # canonical SQL plan
│   ├── plan_of_datamodel_web3.md   # canonical web plan
│   └── plan_of_datamodel_*.md      # earlier iterations
├── main/
│   ├── sql_ingest/
│   │   ├── metadata_db.py       # ingest, connect, query, export_csv
│   │   ├── metadata_index.ipynb # 4 cells
│   │   ├── ingest_sample.py     # CLI
│   │   ├── test_ingest.py
│   │   └── out/metadata.db
│   └── web_build/
│       ├── doc/
│       │   ├── index.rst, spectro_data.rst, conf.py
│       │   └── _static/file_inventory.csv
│       ├── test_build.sh
│       └── build/html/
└── test1/                       # legacy; redirect README → main/
```
