# Overview
[Elasticsearch](https://www.elastic.co/products/elasticsearch) is a distributed, RESTful search engine. While it can be used to seach a large variety of data types, it is exceptional at searching through text data. 

# Motivation
When performing information retrieval, it is essential to find the most relevant instance of a specific query across all documents in a dataset. Concurrently, the algorithms used must be tolerant to slight differences in the query and dataset, such as word casing, suffixes, and misspellings. We chose Elasticsearch as our backend because it handles this for us, though the use of statistics, like tf-idf, for relevance weighting and fuzzy string matching for textual differences between query and document. 

# Setup
We use [Amazon AWS Elasticsearch](https://aws.amazon.com/elasticsearch-service/) as a host for our Elasticsearch instance. It provides a 1-click easy deployment of the service and automatically configures access parameters depending on what is selected. However, it is limited in customization of the Elasticsearch instance. For example, at the time of writing the highest Elasticsearch verison available was 2.3, and thus we were not able to use many new features implemented in Elasticsearch 5. If this poses an issue, we would recommend deploying an Elasticsearch instance onto [Amazon AWS Elastic Cloud Compute](https://aws.amazon.com/ec2/). **We recommend a minumum of 10 GB disk space due to allow for multiple instances of the database and for Elasticsearch indexing**. The following instructions will work for either deployment. We assume the reader has an understanding of how Elasticsearch works and its terminology.

We must first setup the index and mapping. Suppose that we desire a `flattened-articles` index and a `flattened-article` mapping where we store the remaining mappings. Furthermore, as described earlier, we need certain attributes to support nested querying. This can be created in elastic search by running the following `PUT` request to the Elasticsearch URL obtained from the server setup above:
```
PUT /flattened-articles
{
   "mappings":{
      "flattened-article":{
         "properties":{
            "entities":{
               "properties":{
                  "metadata":{
                     "type":"nested"
                  },
                  "name":{
                     "type":"nested"
                  },
                  "salience":{
                     "type":"nested"
                  },
                  "type":{
                     "type":"nested"
                  }
               }
            },
            "mentions":{
               "properties":{
                  "content":{
                     "type":"nested"
                  },
                  "entityName":{
                     "type":"nested"
                  },
                  "offset":{
                     "type":"nested"
                  }
               }
            },
            "sentences":{
               "properties":{
                  "content":{
                     "type":"nested"
                  },
                  "offset":{
                     "type":"nested"
                  }
               }
            },
            "tokens":{
               "properties":{
                  "content":{
                     "type":"nested"
                  },
                  "dependencyEdgeIndex":{
                     "type":"nested"
                  },
                  "dependencyEdgeLabel":{
                     "type":"nested"
                  },
                  "lemma":{
                     "type":"nested"
                  },
                  "offset":{
                     "type":"nested"
                  },
                  "partOfSpeech":{
                     "type":"nested"
                  }
               }
            }
         }
      }
   }
}
```

# Usage
Throughout our code, we use the small wrapper [elastic.py](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/elastic.py) to upload and query data. Before use, change the `ES_URL` variable to the URL of your Elasticsearch instance.

## Pushing Data to Elasticsearch
We push annotated data to Elasticsearch using the [AnnotatedArticleUpload.py](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/AnnotatedArticleUpload.py) script. The script will automatically read in all parsed and annotated data files, appropriately restructure them, and upload everything to Elasticsearch.

## Querying Elasticsearch
To query Elasticsearch using `elastic.py`, you must define a payload that can be parsed into JSON. This is most easily done as a simple python dictionary. Below is a very simple query to look for any instances of *Romeo and Juliet* in the *Full Text:* field:
```
payload = {
    'query': {
        'query_string': {
            'query': 'Romeo and Juliet'
            'fields': ['Full text:']
        }
    }
}

response = json.loads(elastic.search(elastic.ES_URL, '/flattened-articles/_search', payload))
```

We can write more sophisticated queries that search through a list in a mapping using nested queries. For example, the following query can be used to return all sentences that contain *Romeo and Juliet* within them:
```
payload = {
    'query': {
        'bool': {
            'must': [{
                'nested': {
                    'path': 'sentences',
                    'query': {
                        'bool': {
                            'must': [{
                                'match': {
                                    'sentences.content': 'Romeo and Juliet'
                                }
                            }]
                        }
                    },
                    'inner_hits': {}
                }
            }]
        }
    }
}
response = json.loads(elastic.search(elastic.ES_URL, '/flattened-articles/_search', payload))
```
Note that due to nesting, the found data points will be contained in the `inner_hits` attribute in the parsed JSON. For more examples of queries, please look through the files on our repository. 

# Next Steps
Elasticsearch is highly customizable and extendible when adding additional parameters to the queries. Further would involve leveraging these additional features for greater search accuracy. Additionally, we would explore the use of [plugins](https://www.elastic.co/guide/en/elasticsearch/plugins/5.0/index.html) that could allow us to write REST endpoints which handled queries not possible by the Elasticsearch Query DSL. With this, we could also move all query processing to the backend, improving performance. 