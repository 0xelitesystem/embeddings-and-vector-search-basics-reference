# Chunking and retrieval

Because embedding models work best on focused pieces of text, you split long documents into smaller chunks, embed each chunk, and store them. At query time you embed the query and retrieve the chunks most similar to it. How you chunk strongly affects retrieval quality, and retrieval is the step that feeds relevant context into a language model in retrieval-augmented generation.

## Why chunk

A single embedding represents one piece of text as one point in space, so embedding an entire long document blurs many topics into one vector that matches nothing well. Splitting the document into smaller chunks gives each topic its own vector, so a query can match the specific passage that answers it. Chunking also keeps retrieved pieces small enough to fit usefully into a language model's context. The goal is chunks that are each about one thing, so their embeddings are sharp rather than averaged-out.

## How to chunk

Common strategies split by a target size with some overlap between adjacent chunks, so a sentence that straddles a boundary is not lost. Better strategies respect structure: split on paragraphs, sections, or sentences so each chunk is a coherent unit rather than an arbitrary cut. Too-large chunks dilute relevance; too-small chunks lose context and fragment ideas. There is no single right size; it depends on your content and queries, and it is worth tuning because chunking quality often matters more than the choice of vector database.

## Retrieval

Retrieval is the query-time step: embed the user's query with the same model, search the vector store for the most similar chunks, and return the top results. These chunks are your answer, or in retrieval-augmented generation, the context you hand to a language model so it can answer grounded in your data rather than from memory alone. The quality of what you retrieve sets the ceiling on the quality of the final answer, because a model cannot use information that retrieval failed to surface.

## Improving results

Pure vector search is not always enough, and a few additions help. Hybrid search combines semantic similarity with traditional keyword matching, catching cases where exact terms matter that embeddings miss. Reranking takes the top retrieved chunks and reorders them with a more precise model before use. Metadata filters narrow the search to the right subset first. These techniques address the reality that nearest-neighbor similarity alone sometimes retrieves things that are related but not actually relevant, and they are how production retrieval is tuned.
