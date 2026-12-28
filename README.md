<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="540" alt="Papilio Neo4j">
  </picture>
  <h1>Papilio Neo4j</h1>
  <p>Graph models, properties and queries for Neo4j.</p>

[فارسی](README.fa.md) · [Verification plan](tests/README.md) · [MIT](LICENSE)

</div>

## Development status

This private scaffold provides an importable package for Python 3.11+.
The feature API is still in design.

[Existing implementation](https://github.com/PapilioAPI/papilio-graph/tree/main/src/papilio_graph/neo4j)

## Local installation

Run these commands from the repository root in a virtual environment.

```sh
python -m pip install .
python -c "import papilio_neo4j"
```

A successful import exits silently.
