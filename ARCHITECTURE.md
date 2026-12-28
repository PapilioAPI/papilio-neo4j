# Papilio Neo4j architecture

Model nodes and relationships, review schema changes and run graph operations with synchronous or asynchronous clients.

## Usage boundary

Choose the sync or aio namespace consistently for models, relationships and queries. Define properties before opening a graph connection.

## Package boundary

The repository builds `papilio_neo4j` from the directory of the same name at the repository root. Start at [the public API](papilio_neo4j/__init__.py).

The package groups its public code under `aio`, `dishka.py`, `geo.py`, `prop.py`, `sync`.

This package has no runtime dependency on another Papilio project.

## Import migration

This project owns the `neo4j` functionality extracted from `papilio-graph`. Import it through `papilio_neo4j`. [See usage](docs/README.md).
