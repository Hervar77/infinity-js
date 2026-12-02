# infinity.vectordb

Provides high-performance vector database functionality for semantic search, similarity matching, and AI/ML applications. The vector database uses Hierarchical Navigable Small World (HNSW) graphs for fast approximate nearest neighbor search with optional IVF (Inverted File Index) clustering for large-scale datasets.

Module: `infinity.vectordb`

!!! tip "Performance"
    For optimal vector search performance:

    - **Start with M=16, efConstruction=200** (balanced accuracy/speed)
    - **Batch vector additions** in groups of 1000-10000
    - **Monitor memory usage** (~4.5 KB per vector at 384 dims, M=16)
    - **Consider dimension reduction** for 2× speedup with minimal accuracy loss

    See [Vector Database Benchmarks](../performance/benchmarks.md#vector-database-benchmarks) for detailed performance metrics and [Performance Best Practices](../performance/index.md#vector-database) for optimization guidelines.

<div class="doc-toc" markdown="1">

<div class="doc-toc-heading">Enumerations:</div>

- [deleteStrategy](#infinity.vectordb.deleteStrategy_enum)

<div class="doc-toc-heading">Interfaces:</div>

- [vectorArray](#infinity.vectordb.vectorArray_interface)
- [resultArray](#infinity.vectordb.resultArray_interface)

<div class="doc-toc-heading">Functions:</div>

- [open](#infinity.vectordb.open_function)
- [close](#infinity.vectordb.close_function)
- [purge](#infinity.vectordb.purge_function)
- [flush](#infinity.vectordb.flush_function)
- [clear](#infinity.vectordb.clear_function)
- [add](#infinity.vectordb.add_function)
- [remove](#infinity.vectordb.remove_function)
- [search](#infinity.vectordb.search_function)

</div>

---

<div class="doc-heading">Enumerations</div>

---

## deleteStrategy {: #infinity.vectordb.deleteStrategy_enum .doc-enum}

Specifies the strategy to use when the maximum number of items is reached and a new item needs to be added.

Values:

- **firstId**: `0`
  Delete the item with the lowest ID (FIFO - First In, First Out)

- **randomId**: `1`
  Delete a random item from the database

---

<div class="doc-heading">Interfaces</div>

---

## vectorArray {: #infinity.vectordb.vectorArray_interface .doc-interface}

Extends: `Array<number>`

An array of numbers representing a vector. The length must match the dimensions specified when opening the database.

Example:
```typescript
let embedding: infinity.vectordb.vectorArray = [0.1, 0.5, 0.3, 0.8];
```

---

## resultArray {: #infinity.vectordb.resultArray_interface .doc-interface}

Extends: `Array<{id: number, similarity: number}>`

An array of search results, where each result contains an ID and a similarity score (0.0 to 1.0).

Properties of each result object:

- **id**: `number`
  The ID of the matched vector

- **similarity**: `number`
  The cosine similarity score (0.0 = completely different, 1.0 = identical)

Example:
```typescript
let results: infinity.vectordb.resultArray = [
    { id: 42, similarity: 0.95 },
    { id: 128, similarity: 0.87 }
];
```

---

<div class="doc-heading">Functions</div>

---

## open() {: #infinity.vectordb.open_function .doc-function}

Opens or creates a vector database with the specified configuration. The database persists on disk and can be reopened later.

Signature:
```
open(namespace: string, dimensions: number, maxItems: number,
     parallelSearchThreads: number, compactThreshold: number,
     normalize: boolean, deleteStrategy: infinity.vectordb.deleteStrategy,
     ivfEnabled: boolean, ivfNumClusters: number, ivfNProbe: number): void
```

Parameters:

- **namespace**: `string`
  The unique identifier for this vector database. Data is persisted in a file based on this namespace.

- **dimensions**: `number`
  The dimensionality of vectors (e.g., 384 for many embedding models, 1536 for OpenAI's ada-002). All vectors must have exactly this many elements.

- **maxItems**: `number`
  Maximum number of vectors to store. When this limit is reached, the `deleteStrategy` determines which item to remove.

- **parallelSearchThreads**: `number`
  Number of threads to use for parallel search operations (typically 1-4). More threads = faster searches but higher CPU usage.

- **compactThreshold**: `number`
  Threshold for automatic database compaction (0.0-1.0). When the ratio of deleted items reaches this value, the database is automatically compacted. Use 0.0 to disable auto-compaction.

- **normalize**: `boolean`
  If `true`, all vectors are normalized to unit length. This is required for cosine similarity and is recommended for most applications.

- **deleteStrategy**: `infinity.vectordb.deleteStrategy`
  Strategy to use when maximum capacity is reached: `firstId` (FIFO) or `randomId`.

- **ivfEnabled**: `boolean`
  Enable Inverted File Index (IVF) for faster searches on large datasets. Recommended for databases with more than 10,000 vectors.

- **ivfNumClusters**: `number`
  Number of clusters for IVF indexing. Typically sqrt(maxItems). Only used when `ivfEnabled` is `true`.

- **ivfNProbe**: `number`
  Number of clusters to search during query. Higher values = more accurate but slower. Typically 1-10% of `ivfNumClusters`. Only used when `ivfEnabled` is `true`.

Example:

```typescript
infinity.loadModule('infinity.vectordb');

// Open a vector database for 384-dimensional embeddings (e.g., all-MiniLM-L6-v2)
infinity.vectordb.open(
    'product_embeddings',    // namespace
    384,                      // dimensions
    100000,                   // max items
    2,                        // parallel search threads
    0.3,                      // compact when 30% deleted
    true,                     // normalize vectors
    infinity.vectordb.deleteStrategy.firstId,  // FIFO deletion
    true,                     // enable IVF
    100,                      // 100 clusters
    5                         // search 5 clusters
);
```

---

## close() {: #infinity.vectordb.close_function .doc-function}

Closes a vector database and flushes all pending changes to disk.

Signature:
```
close(namespace: string): void
```

Parameters:

- **namespace**: `string`
  The namespace of the database to close.

Example:

```typescript
infinity.vectordb.close('product_embeddings');
```

---

## purge() {: #infinity.vectordb.purge_function .doc-function}

Permanently deletes all data for the specified namespace, including the database file on disk.

Signature:
```
purge(namespace: string): void
```

Parameters:

- **namespace**: `string`
  The namespace of the database to purge.

Example:

```typescript
infinity.vectordb.purge('product_embeddings');
```

---

## flush() {: #infinity.vectordb.flush_function .doc-function}

Writes all pending changes to disk without closing the database.

Signature:
```
flush(namespace: string): void
```

Parameters:

- **namespace**: `string`
  The namespace of the database to flush.

Example:

```typescript
infinity.vectordb.flush('product_embeddings');
```

---

## clear() {: #infinity.vectordb.clear_function .doc-function}

Removes all vectors from the database but keeps the database open and configured.

Signature:
```
clear(namespace: string): void
```

Parameters:

- **namespace**: `string`
  The namespace of the database to clear.

Example:

```typescript
infinity.vectordb.clear('product_embeddings');
```

---

## add() {: #infinity.vectordb.add_function .doc-function}

Adds or updates a vector in the database. If a vector with the same ID already exists, it will be replaced.

Signature:
```
add(namespace: string, id: number, vector: vectorArray): void
```

Parameters:

- **namespace**: `string`
  The namespace of the database.

- **id**: `number`
  A unique identifier for this vector. Use your own ID system (e.g., product ID, document ID).

- **vector**: `vectorArray`
  The vector to add. Must have exactly the number of dimensions specified when opening the database.

Example:

```typescript
// Add a product embedding
let productId = 1001;
let embedding = [0.12, 0.45, 0.78, ...]; // 384 dimensions

infinity.vectordb.add('product_embeddings', productId, embedding);
```

---

## remove() {: #infinity.vectordb.remove_function .doc-function}

Removes a vector from the database by its ID.

Signature:
```
remove(namespace: string, id: number): void
```

Parameters:

- **namespace**: `string`
  The namespace of the database.

- **id**: `number`
  The ID of the vector to remove.

Example:

```typescript
infinity.vectordb.remove('product_embeddings', 1001);
```

---

## search() {: #infinity.vectordb.search_function .doc-function}

Searches for vectors similar to the query vector and returns the nearest neighbors.

Signature:
```
search(namespace: string, vector: vectorArray, threshold: number,
       maxResults?: number): infinity.vectordb.resultArray
```

Parameters:

- **namespace**: `string`
  The namespace of the database to search.

- **vector**: `vectorArray`
  The query vector to search for. Must have the same number of dimensions as the database.

- **threshold**: `number`
  Minimum similarity score (0.0-1.0). Only results with similarity >= this threshold are returned.

- **maxResults**: `number` (optional)
  Maximum number of results to return. If not specified, all results above the threshold are returned.

Return type: `resultArray`

Returns an array of matches sorted by similarity (highest first), where each match contains an `id` and a `similarity` score.

Example:

```typescript
// Search for similar products
let queryEmbedding = [0.15, 0.43, 0.81, ...]; // 384 dimensions

let results = infinity.vectordb.search(
    'product_embeddings',
    queryEmbedding,
    0.7,    // 70% similarity threshold
    10      // return top 10 matches
);

// Process results
for (let match of results) {
    console.log('Product ID: ' + match.id + ', Similarity: ' + (match.similarity * 100).toFixed(1) + '%');
}
```

---

## Use Cases

### Semantic Search

```typescript
infinity.loadModule('infinity.vectordb');

// Open database for document embeddings
infinity.vectordb.open('documents', 384, 50000, 2, 0.3, true,
    infinity.vectordb.deleteStrategy.firstId, true, 70, 7);

// Add documents (assuming you have embeddings from a model)
function addDocument(docId: number, embedding: number[]) {
    infinity.vectordb.add('documents', docId, embedding);
}

// Search for similar documents
function searchDocuments(queryEmbedding: number[], minSimilarity: number) {
    return infinity.vectordb.search('documents', queryEmbedding, minSimilarity, 20);
}
```

### Product Recommendations

```typescript
// Add product embeddings based on descriptions, images, or usage patterns
infinity.vectordb.open('products', 512, 100000, 4, 0.2, true,
    infinity.vectordb.deleteStrategy.randomId, true, 100, 10);

// When a user views a product, find similar ones
function getSimilarProducts(productId: number, productEmbedding: number[]) {
    let results = infinity.vectordb.search('products', productEmbedding, 0.6, 10);

    // Filter out the current product
    return results.filter(r => r.id !== productId);
}
```

### Face Recognition

```typescript
// Store face embeddings for recognition
infinity.vectordb.open('faces', 128, 10000, 2, 0.3, true,
    infinity.vectordb.deleteStrategy.firstId, false, 0, 0);

function matchFace(faceEmbedding: number[], threshold: number = 0.85) {
    let matches = infinity.vectordb.search('faces', faceEmbedding, threshold, 1);
    return matches.length > 0 ? matches[0] : null;
}
```

---

## Performance Tips

1. **Choose appropriate dimensions**: Use pre-trained embedding models (384, 512, 768, 1536 are common).

2. **Enable IVF for large datasets**: For databases with >10,000 vectors, enable IVF indexing to significantly speed up searches.

3. **Tune parallel search threads**: Start with 2-4 threads. More threads help with concurrent searches but increase CPU usage.

4. **Set realistic thresholds**: Similarity thresholds of 0.7-0.85 work well for most semantic search applications.

5. **Normalize vectors**: Enable normalization for cosine similarity, which is the most common similarity metric.

6. **Compact regularly**: Set a compactThreshold (0.2-0.4) to automatically reclaim space from deleted items.

7. **Batch operations**: Add multiple vectors before searching to build the index more efficiently.

---

## Integration with AI/ML Models

The vector database works seamlessly with embedding models:

```typescript
infinity.loadModule('infinity.http');
infinity.loadModule('infinity.vectordb');

// Setup vector DB
infinity.vectordb.open('embeddings', 384, 100000, 2, 0.3, true,
    infinity.vectordb.deleteStrategy.firstId, true, 100, 5);

// Example: Get embeddings from an API (like OpenAI, Cohere, or local model)
let client = new infinity.http.client();

function getEmbedding(text: string): number[] {
    // Call your embedding API
    client.contentType = 'application/json';
    let response = client.post('https://api.example.com/embeddings',
        JSON.stringify({ text: text }));

    let data = JSON.parse(response);
    return data.embedding;
}

// Add documents with embeddings
function indexDocument(docId: number, text: string) {
    let embedding = getEmbedding(text);
    infinity.vectordb.add('embeddings', docId, embedding);
}

// Semantic search
function semanticSearch(query: string, limit: number) {
    let queryEmbedding = getEmbedding(query);
    return infinity.vectordb.search('embeddings', queryEmbedding, 0.7, limit);
}

client.free();
```
