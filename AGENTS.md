# quiver-mutation-barriers

The notes, code, stored results and draft paper on how high a mutation path between two quivers of small height must climb. [README.md](README.md) states the result and [GUIDE.md](GUIDE.md) is the full reference.

## Layout

GUIDE.md's "Repository layout" table says what each path holds. The root holds four folders, and `.github/check_root.py` keeps it to them and the files it lists:

| Folder | Holds |
| --- | --- |
| `src/` | The code: the core that tasks compute with (`qmb`), the scheduler (`taskbatch`), its runner (`runners`) and the bookkeeping (`bookkeeping`) |
| `tests/` | Tests of that code |
| `data/` | What the repository publishes: batch files, records, claims, the example batch |
| `research/` | The research trail: the numbered notes, the scripts behind them, the checking code, the paper |

Each new file goes in one of these places:

| New file | Place |
| --- | --- |
| A note | `research/docs/NN-<slug>.md`, numbered after the last one, with its row in `research/docs/README.md` |
| A script behind a note | `research/experiments/` |
| Checking code | `research/verify/`, apart from the code it checks |
| A batch file | `data/batches/`; one for readers' own quivers goes in `data/examples/` |
| A record | `data/records/`, written by `make record` from a finished run |
| A claim | `data/claims/claims.toml`; `make tables` rewrites the generated tables |
| Core, scheduler or bookkeeping code | its package under `src/`, with a test in `tests/` |

A new root entry needs the owner's agreement and its reason beside it in `.github/check_root.py`.
