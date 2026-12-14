[**◈ C1CAD4**](https://github.com/c1cad4)　/　`AGENTS`　/　`PYTHON`

# CybAgents

**Define what an agent may read or write.**

`memory.remember` and `memory.recall` are separate permissions. The advisor uses recall to assemble a limited context and closes the SQLite connection before calling the model adapter.

**Test locally** · Python 3.12+

```sh
python3 -m unittest discover -s tests -v
```

---

[Source](cybagents/) · [Tests](tests/) · [CybCore API](https://github.com/c1cad4/CybCore) · [License](LICENSE)
