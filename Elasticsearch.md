# Overview
[Elasticsearch](https://www.elastic.co/products/elasticsearch) is a distributed, RESTful search engine. While it can be used to seach a large variety of data types, it is exceptional at searching through text data. 

# Motivation
When performing information retrieval, it is essential to find the most relevant instance of a specific query across all documents in a dataset. Concurrently, the algorithms used must be tolerant to slight differences in the query and dataset, such as word casing, suffixes, and misspellings. We chose Elasticsearch as our backend because it handles this for us, though the use of statistics, like tf-idf, for relevance weighting and fuzzy string matching for textual differences between query and document. 

# Setup

# Usage