# Welcome to the DocumentDB Wiki!

> * **Documentation:** <a href="https://github.com/documentdb/docs/" target="_blank">https://github.com/documentdb/docs/</a>
> * **Website:** <a href="https://documentdb.io" target="_blank">https://documentdb.io</a>
> * **Discord:** <a href="https://discord.gg/vH7bYu524D" target="_blank">https://discord.gg/vH7bYu524D</a>

## Introduction

`DocumentDB` offers a native implementation of document-oriented NoSQL database, enabling seamless CRUD operations on BSON data types within a PostgreSQL framework. Beyond basic operations, DocumentDB empowers you to execute complex workloads, including full-text searches, geospatial queries, and vector embeddings on your dataset, delivering robust functionality and flexibility for diverse data management needs.

## Components

The project comprises two primary components, which work together to support document operations:

- **pg_documentdb_core**: PostgreSQL extension introducing BSON datatype support and operations for native Postgres.
- **pg_documentdb**: The public API surface for DocumentDB providing CRUD functionality on documents in the store.

Learn more by visiting the [Components](Components) page.

## Get Started

### Pre-requisites

- Ensure [Docker](https://docs.docker.com/engine/install/) is installed on your system.
- For contributing to either of the extensions:
  - VSCode with extensions:
    - C/C++ (From Microsoft)
    - Remote Development

### Building DocumentDB with Docker

1. Pull the DocumentDB Image
    ```bash
    docker pull ghcr.io/microsoft/documentdb/documentdb-local:latest
    ```
2. Run the Image as a container:
    ```bash
    docker run -v $(pwd):/home/documentdb/code -it documentdb /bin/bash 
    cd code
    ```
3. Build & Deploy the binaries:
    ```bash
    make 
    sudo make install
    ```
4. Run `start_oss_server.sh` to initialize the DocumentDB server and manage dependencies:
    ```bash
    ./scripts/start_oss_server.sh
    ```
6. Connect to `psql` shell:
    ```bash
    psql -p 9712 -h localhost -d postgres
    ```

## Functions

For detailed information on the available functions, please refer to the [Functions](Functions) page.
