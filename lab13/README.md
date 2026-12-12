Lab 13: Information Retrieval for RAG
About the lab

This lab is about information retrieval: finding the documents in a collection that are most relevant to a user's query. Retrieval is the first step of RAG (Retrieval-Augmented Generation). The documents it finds are passed to a language model as context, so the model can answer using that information.

What we did
Built a small collection of NLP course notes.
Converted the notes and the queries into numerical vectors with TF-IDF.
Scored every document against the query with cosine similarity and returned the top-k results.
Wrote a reusable search() function, then improved it to skip results with a score of zero.
Added a new document and rebuilt the TF-IDF vectors so the new document could be found.
What we learned
TF-IDF is a form of sparse retrieval. It is simple and fast, but it only matches exact words. For example, it treats "document" and "documents" as different words.
Dense retrieval uses embeddings, so it can match documents that have similar meanings but use different words.
The top-ranked result is not always a good match, so check its score as well as its rank.
When documents are added to the collection, the TF-IDF vectors must be rebuilt.
