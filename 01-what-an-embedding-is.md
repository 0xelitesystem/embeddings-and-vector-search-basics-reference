# What an embedding is

An embedding is a fixed-length list of numbers, a vector, that represents the meaning of some input such as a sentence, document, or image. A model produces it so that inputs with similar meaning get vectors that are close together in the numeric space, and inputs with different meaning get vectors that are far apart. The numbers themselves are not human-readable; their value is in the relative positions.

## Meaning as coordinates

Think of an embedding as coordinates in a space with many dimensions, often hundreds or thousands. Each input becomes a point in that space, and the model places points so that semantic similarity becomes geometric closeness. "Dog" and "puppy" land near each other; "dog" and "tax form" land far apart. No single dimension means something you can name, but the overall position encodes meaning learned from huge amounts of data. This is the key idea: meaning is represented as location.

## Where embeddings come from

Embeddings are produced by a trained model that has learned, from large datasets, how to map inputs to these vectors. You send your text to an embedding model and get back a vector of a fixed size determined by that model. The same model must be used for everything you intend to compare, because vectors from different models live in different, incompatible spaces. The quality of your search depends heavily on the embedding model's training and how well its notion of similarity matches your task.

## Not just text

Although text embeddings are the most common, the same idea applies to images, audio, code, and other data: a model maps each item to a vector positioned by similarity. Some models are multimodal, embedding text and images into a shared space so you can search images with a text query. The unifying concept across all of these is the same: turn an item into a vector whose position captures its meaning, so that comparison becomes a matter of measuring distance between vectors.

## What it enables

Because similar items sit close together, embeddings let you do meaning-based operations that exact matching cannot. You can find documents related to a query even when they share no keywords, cluster similar items, detect duplicates that are worded differently, or recommend related content. The vector is the bridge: once meaning is a position in space, "find similar" becomes "find nearby," which computers can do efficiently. That shift from matching words to matching meaning is the whole point of embeddings.
