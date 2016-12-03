## Overview
Chris Jones is a theater critic who has written for the Chicago Tribune for several decades. Our primary data set was a corpus of roughly 8000 of his articles. We also augmented our dataset with lists of Actors, Directors, Shows, and Theaters from several external sources.

## Data Sources
* Chris Jones' Articles - Accessed with ProQuest via Northwestern University Library
* Theater List - [Chicago Plays Member List](http://www.chicagoplays.com/member-list.html)
* Show List - [Broadway World](http://www.broadwayworld.com/chicago/regionalshows.cfm?ModPagespeed=off)
* Actors, Directors, etc - [Chicago Theatre History Project](http://www.chicagotheatrehistoryproject.org/database.php)

### Chris Jones' Articles
We were able to access roughly 8000 articles written by Chris Jones throughout his career within ProQuest. Their tool allowed us to save the articles in text format and included the full text of the article, as well as some metadata such as source links, subjects/tags, dates, original photo credits, author(s), etc. An original article was of the format (links and text fields truncated here):

    Document 6 of 1000
    
    Flaw-filled tale about newspaper story needs rewrite
    
    Author: Jones, Chris
    
    http://turing.library.northwestern.edu/logi[...]
    
    Abstract: Weber is an actor for whom I have great respect, but [...]
    
    Links: http://hopper.library.northwest[...]
    
    Full text:   'American Myth' *1/2
    For a play supposedly concerned with the veracity of a man, there sure [...]
    - - -
    When: Through April 6
    Where: Greenhouse Theater Center Studio
    Running time: 2 hours, 15 minutes
    Tickets: $29-$39 at 773-404-7336 or americanbluestheater.com
    ----------
    cjones5@tribune.com
    Twitter @ChrisJonesTrib
    theaterchat.chicagotribune.com
    Credit: By Chris Jones, Tribune critic
    Illustration Caption: Photo: Cheryl Graeff, from left, Mick Weber and Terry [...]
    
    Subject: Theater -- American Myth
    
    Title: Flaw-filled tale about newspaper story needs rewrite
    
    Publication title: Chicago Tribune
    
    Pages: 4.4
    
    Publication year: 2014
    
    Publication date: Mar 17, 2014
    
    Year: 2014
    
    Section: Arts + Entertainment
    
    Publisher: Tribune Publishing Company LLC
    
    Place of publication: Chicago, Ill.
    
    Country of publication: United States
    
    Publication subject: General Interest Periodicals--United States
    
    ISSN: 10856706
    
    Source type: Newspapers
    
    Language of publication: English
    
    Document type: Theater Review
    
    ProQuest document ID: 1507772623
    
    Document URL: http://turing.library.northw[...]
    
    Copyright: (Copyright 2014 by the Chicago Tribune)
    
    Last updated: 2014-06-06
    
    Database: National Newspapers Premier,Chicago Tribune


We saved these articles in groups of roughly 1000 at a time into `txt` files, and wrote a [script to separate the documents](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/data/clean_data.py). We then wrote [another script](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/more_parsing.py) to parse the fields in the separated text documents into python dictionaries, and eventually JSON to upload to Elasticsearch.

After extracting the Full Text of each of these articles, we passed them through the [Google NLP API](https://cloud.google.com/natural-language/) for Grammatical/Part-of-Speech annotation, Named Entity Recognition, and Sentiment Analysis. As we also use this API to annotate queries at runtime, we wrote a [lightweight python wrapper](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/google_nlp_api.py) for convenience. After combining these results with the original text and metadata for each article, we [organized our data objects](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/AnnotatedArticleUpload.py) to take advantage of Elasticsearch's nested query capabilities, and uploaded to an Elasticsearch instance running on AWS. See [Elasticsearch](https://github.com/kapil1garg/eecs338-chris-jones/wiki/Elasticsearch) for more details.

### Theaters, Shows, People, etc.
Each of these smaller datasets were [found online publicly](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/data/get_data.py) (at the links listed at the top of this page) or by [using the `WORK OF ART` entity-type](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/data/ElasticEntityExtractor.py) identified by running our article text through the Google NLP API. For simplicity, these are simply stored as `txt` files in the `data` directory of this repository. At larger scale, this would likely not be fast enough, but the data sets are small enough that this is not a bottleneck.

## Next Steps
Going forward, we would like to integrate additional data sources to augment our show/theater/people databases and improve our query annotation. We would also like to include Chris' newer articles and perhaps other things he's written, such as his [Twitter feed](https://twitter.com/chrisjonestrib?lang=en).