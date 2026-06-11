# Vector databases

A vector database stores embeddings and finds the nearest ones to a query vector quickly, even across millions of items. It exists because ordinary databases are built to match exact values, not to rank by similarity in a high-dimensional space. Beyond fast nearest-neighbor search, a vector database typically also stores metadata alongside each vector and lets you filter on it.

## What it does

The core job of a vector database is to take a query vector and return the most similar stored vectors fast. It builds specialized indexes for approximate nearest neighbor search so that lookups stay quick as the collection grows. This is something a traditional relational database does poorly, because similarity search is not the same as matching a column to a value. The vector database is purpose-built for the "find nearby vectors" operation that embeddings depend on.

## Metadata and filtering

Each vector is usually stored with metadata: the original text, a source identifier, a date, tags, and so on. This matters because you often want to search by similarity and constrain by attributes at the same time, for example finding the most relevant documents only from a particular user or within a date range. The ability to combine semantic similarity with metadata filters is a major practical feature, turning raw nearest-neighbor search into something useful for real applications.

## When you actually need one

You do not always need a dedicated vector database. For a few thousand vectors, you can store them in memory or a regular database and compute similarity directly; it will be fast enough. A dedicated vector database earns its place when you have large collections, need low-latency search at scale, or want managed indexing, filtering, and persistence. Many general-purpose databases have also added vector search extensions, so adopting vectors does not always mean adopting a whole new system.

## Keeping it in sync

A vector store is only as good as the data in it, and keeping it current is real work. When source documents change, the corresponding embeddings must be regenerated and updated, and deletions must be propagated. If you change embedding models, every vector must be recomputed, because vectors from different models are not comparable. Planning for updates, re-embedding, and consistency between your source of truth and the vector store is part of running vector search in production, not an afterthought.
