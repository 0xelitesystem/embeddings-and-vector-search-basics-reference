# Similarity and cosine

To find items similar to a query, you measure the distance or angle between their vectors, and the most common measure is cosine similarity, which compares the direction two vectors point regardless of their length. A cosine similarity near 1 means very similar, near 0 means unrelated, and near -1 means opposite. Search becomes: embed the query, then find stored vectors with the highest similarity.

## Cosine similarity

Cosine similarity measures the angle between two vectors. Two vectors pointing in nearly the same direction have a cosine close to 1, regardless of how long they are; vectors at a right angle score 0; vectors pointing oppositely score -1. Because it looks at direction rather than magnitude, cosine similarity is well suited to text embeddings, where the meaningful information is in the direction the vector points. This is why it is the default similarity measure for most semantic search.

## Other distance measures

Cosine is not the only option. Euclidean distance measures the straight-line distance between two points and is sometimes used, especially when vectors are normalized to the same length, in which case it ranks results the same way as cosine. Dot product combines direction and magnitude and is common when the embedding model was trained with it in mind. The right measure depends on how your embedding model was trained; using the measure the model expects gives the most faithful similarity.

## Nearest neighbors

The search operation is "find the k nearest neighbors": given the query vector, return the k stored vectors most similar to it. For a small collection you can compare against every vector directly, which is exact but slow at scale. The result is a ranked list of the closest items, which you then use as your search results or as context to feed a language model. Almost all vector search reduces to this nearest-neighbor lookup over your stored embeddings.

## Approximate search

Comparing a query against millions of vectors exactly is too slow for interactive use, so vector databases use approximate nearest neighbor (ANN) algorithms. These trade a tiny amount of accuracy for enormous speed, finding almost all of the true nearest neighbors far faster than an exhaustive scan. Techniques like graph-based indexes power this. The practical takeaway: at scale your search is approximate, which is almost always fine, because the small chance of missing a borderline result is worth the speed that makes the system usable.
