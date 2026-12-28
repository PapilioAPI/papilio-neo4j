<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="540" alt="Papilio Neo4j">
  </picture>
  <h1>Papilio Neo4j</h1>
</div>

[فارسی](README.fa.md) · [Guides](docs/README.md) · [Architecture](ARCHITECTURE.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [MIT](LICENSE)

Model nodes and relationships, review schema changes and run graph operations with synchronous or asynchronous clients.

Choose the sync or aio namespace consistently for models, relationships and queries. Define properties before opening a graph connection.

## Install from source

Development build • Python >=3.11. Run in a virtual environment from the repository root.

```sh
python -m pip install .
```

## Example

```python
from papilio_neo4j import sync

class Book(sync.Node):
    title = sync.prop.Str(required=True)

book = Book(title="The Odyssey")
assert book.title == "The Odyssey"
```

## Optional features

`dishka`, `spatial`

Example installation

```sh
python -m pip install ".[dishka]"
```

[Usage and configuration](docs/README.md) · [GitHub Issues](https://github.com/PapilioAPI/papilio-neo4j/issues)
