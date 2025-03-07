DocumentDB supports advanced vector search capabilities, allowing you to perform high-speed similarity searches across complex datasets. This feature is particularly useful for applications such as searching for similar text, finding related images, making recommendations, or detecting anomalies.

# What is a Vector Store?

A vector store is a database designed to store and manage vector embeddings, which are mathematical representations of data in a high-dimensional space. In this space, each dimension corresponds to a feature of the data, and tens of thousands of dimensions might be used to represent sophisticated data. A vector's position in this space represents its characteristics. Words, phrases, or entire documents, and images, audio, and other types of data can all be vectorized.

## How Does a Vector Store Work?

In a vector store, vector search algorithms are used to index and query embeddings. Some well-known vector search algorithms include Hierarchical Navigable Small World (HNSW), Inverted File (IVF), and DiskANN. Vector search measures the distance between the data vectors and your query vector. The data vectors that are closest to your query vector are the ones that are found to be most similar semantically.

# Performing Vector Similarity Search

DocumentDB provides robust vector search capabilities, allowing you to perform high-speed similarity searches across complex datasets. To perform vector search in DocumentDB, you first need to create a vector index. DocumentDB currently supports three types of vector indexes:

- **DiskANN (Recommended)**: Ideal for large-scale datasets, leveraging SSDs for efficient memory usage while maintaining high recall in approximate nearest-neighbor (ANN) searches.
- **HNSW**: Suited for moderate-sized datasets needing high recall, with a graph-based structure that balances accuracy and resource efficiency.
- **IVF**: Uses clustering to optimize search speed in expansive datasets, focusing searches within targeted clusters to accelerate performance.

## Creating a Vector Index

To create a vector index, use the following template:

```javascript
{
    "createIndexes": "<collection_name>",
    "indexes": [
        {
            "name": "<index_name>",
            "key": {
                "<path_to_property>": "cosmosSearch"
            },
            "cosmosSearchOptions": {
                "kind": "<vector_index_type>",
                "dimensions": <integer_value>,
                "similarity": "<similarity_metric>"
            }
        }
    ]
}
```

## Performing a Vector Search

To perform a vector search, use the `$search` aggregation pipeline stage and query with the `cosmosSearch` operator.

```javascript
{
    "$search": {
        "cosmosSearch": {
            "path": "<path_to_property>",
            "query": "<query_vector>",
            "k": <num_results_to_return>
        }
    }
}
```

# Examples

Here is an example of how to create a DiskANN vector index and perform a vector search:

## Create a DiskANN Vector Index

```javascript
db.runCommand({
    "createIndexes": "exampleCollection",
    "indexes": [
        {
            "name": "DiskANNVectorIndex",
            "key": {
                "contentVector": "cosmosSearch"
            },
            "cosmosSearchOptions": {
                "kind": "vector-diskann",
                "dimensions": 3,
                "similarity": "COS"
            }
        }
    ]
});
```

## Perform a Vector Search

```javascript
const queryVector = [0.52, 0.28, 0.12];
db.exampleCollection.aggregate([
    {
        "$search": {
            "cosmosSearch": {
                "path": "contentVector",
                "query": queryVector,
                "k": 5
            }
        }
    }
]);
```

This example demonstrates how to set up a DiskANN vector index and perform a similarity search using the specified query vector.
