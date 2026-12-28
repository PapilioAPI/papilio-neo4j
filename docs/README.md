# Papilio Neo4j guide

Model nodes and relationships, review schema changes and run graph operations with synchronous or asynchronous clients.

```python
from papilio_neo4j import sync

class Book(sync.Node):
    title = sync.prop.Str(required=True)

book = Book(title="The Odyssey")
assert book.title == "The Odyssey"
```

## Guides

- [Import edges in batches](neo4j-batch.md)
- [Optional Dishka connection providers](neo4j-dishka.md)
- [Neo4j properties](neo4j-properties.md)
- [Paths, projections, and streaming](neo4j-queries.md)
- [Review the schema before deployment](neo4j-schema.md)
- [Transaction decorators](neo4j-transactions.md)
- [Neo4j](neo4j.md)

## Optional dependencies

- `dishka` — `neomodel>=7,<8`, `dishka>=1.10,<2`
- `spatial` — `neomodel[shapely]>=7,<8`
