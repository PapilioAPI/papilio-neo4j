<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="540" alt="Papilio Neo4j">
  </picture>
  <h1>Papilio Neo4j</h1>
  <p dir="ltr">
    <a href="https://github.com/PapilioAPI/papilio-neo4j/blob/main/CHANGELOG.md"><img alt="Repository version 0.0.1" src="https://img.shields.io/badge/version-0.0.1-2458B8"></a>
    <a href="https://pypi.org/project/papilio-neo4j/"><img alt="PyPI" src="https://img.shields.io/pypi/v/papilio-neo4j?color=2458B8"></a>
    <a href="https://t.me/papilio_framework"><img alt="Papilio Telegram channel" src="https://img.shields.io/badge/Telegram-Papilio-26A5E4?logo=telegram&amp;logoColor=white"></a>
    <a href="https://pypi.org/project/papilio-neo4j/"><img alt="Python 3.11+" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&amp;logoColor=white"></a>
    <a href="https://github.com/PapilioAPI/papilio-neo4j/blob/main/LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-7C3AED"></a>
  </p>
  <p>
    <a href="https://github.com/PapilioAPI/papilio-neo4j/tree/main/docs">Documentation</a> ·
    <a href="https://github.com/PapilioAPI/papilio-neo4j/releases">Releases</a> ·
    <a href="https://github.com/PapilioAPI/papilio-neo4j/blob/main/CHANGELOG.md">Changelog</a> ·
    <a href="https://github.com/PapilioAPI/papilio-neo4j/blob/main/CONTRIBUTING.md">Contributing</a> ·
    <a href="https://github.com/PapilioAPI/papilio-neo4j/issues">Issues</a> ·
    <a href="https://github.com/PapilioAPI/papilio-neo4j/blob/main/README.fa.md">فارسی</a>
  </p>
</div>

Model nodes and relationships, review schema changes and run graph operations with synchronous or asynchronous clients.

Choose the sync or aio namespace consistently for models, relationships and queries. Define properties before opening a graph connection.

## Installation

```sh
python -m pip install papilio-neo4j
```

## Quickstart

Define a required node property and create an unsaved book. Persistence and relationship queries require a Neo4j connection.

```python
from papilio_neo4j import sync

class Book(sync.Node):
    title = sync.prop.Str(required=True)

book = Book(title="The Odyssey")
assert book.title == "The Odyssey"
```

## Optional features

`dishka`, `spatial`

```sh
python -m pip install "papilio-neo4j[dishka]"
```

## Guides

- [Import edges in batches](https://github.com/PapilioAPI/papilio-neo4j/blob/main/docs/neo4j-batch.md)
- [Optional Dishka connection providers](https://github.com/PapilioAPI/papilio-neo4j/blob/main/docs/neo4j-dishka.md)
- [Neo4j properties](https://github.com/PapilioAPI/papilio-neo4j/blob/main/docs/neo4j-properties.md)
- [Paths, projections, and streaming](https://github.com/PapilioAPI/papilio-neo4j/blob/main/docs/neo4j-queries.md)
- [Review the schema before deployment](https://github.com/PapilioAPI/papilio-neo4j/blob/main/docs/neo4j-schema.md)

## Related packages

[`papilio-qdrant`](https://github.com/PapilioAPI/papilio-qdrant) · [`papilio-sql`](https://github.com/PapilioAPI/papilio-sql) · [All Papilio packages](https://github.com/PapilioAPI/papilio#explore-the-ecosystem)

## License

This project is distributed under the [MIT License](https://github.com/PapilioAPI/papilio-neo4j/blob/main/LICENSE).

---

[Architecture](https://github.com/PapilioAPI/papilio-neo4j/blob/main/ARCHITECTURE.md) · [Contributing](https://github.com/PapilioAPI/papilio-neo4j/blob/main/CONTRIBUTING.md) · [Security](https://github.com/PapilioAPI/papilio-neo4j/blob/main/SECURITY.md)
