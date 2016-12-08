## Overview
This page covers our approach to taking, analyzing, and ultimately responding to a User's query.

## Query Annotation
Before we can determine how to respond to a User's query, we must first determine what it is that they are asking. To accomplish this, we analyze and annotate their query. To help with that, we wrote the [QueryAnalyzer and AnnotatedQuery Classes](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/QueryAnalyzer.py). There are three main features of this module.

1. Retrieve the annotations from the [Google NLP API](https://cloud.google.com/natural-language/)
2. Identify and accumulate the matches from our Custom _Domain Specific_ Dictionaries
3. Replace Nouns, Genres, People, etc. to determine closest Question Framework

We will discuss each of these in more detail below:

#### Retrieve Google Annotations
As mentioned in [Data Sources and Preprocessing](https://github.com/kapil1garg/eecs338-chris-jones/wiki/Data-Sources-and-Preprocessing), we wrote a [lightweight wrapper](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/google_nlp_api.py) around the Google NLP API which we use on every incoming User Query. There are three main components of the Google NLP API responses: Grammatical/Part-of-Speech Annotation, Named Entity Extraction, and Sentiment Analysis. Note the example below:

    >>> from google_nlp_api import GoogleNlp
    >>> g_client = GoogleNlp()
    >>> g_client.annotate_text('What do you think of Amy Poehler?')
    {
      'tokens': [
        {'text': {'content': 'What', 
                  'beginOffset': 0}, 
                  'dependencyEdge': {'headTokenIndex': 3, 'label': 'DOBJ'}, 
                  'partOfSpeech': {'case': 'CASE_UNKNOWN', 
                                   'reciprocity': 'RECIPROCITY_UNKNOWN', 
                                   'mood': 'MOOD_UNKNOWN', 
                                   'form': 'FORM_UNKNOWN', 
                                   'gender': 'GENDER_UNKNOWN', 
                                   'number': 'SINGULAR', 
                                   'person': 'THIRD', 
                                   'tag': 'PRON', 
                                   'tense': 'TENSE_UNKNOWN', 
                                   'aspect': 'ASPECT_UNKNOWN', 
                                   'proper': 'PROPER_UNKNOWN', 
                                   'voice': 'VOICE_UNKNOWN'}, 
                  'lemma': 'What'}, 
        ...
      ], 
      'entities': [
        {'salience': 1, 
         'mentions': [{'text': {'content': 'Amy Poehler', 'beginOffset': 21}, 'type': 'PROPER'}], 
         'type': 'PERSON', 
         'name': 'Amy Poehler', 
         'metadata': {'mid': '/m/03q45x', 'wikipedia_url': 'http://en.wikipedia.org/wiki/Amy_Poehler'}}], 
      'documentSentiment': {'polarity': -1, 'magnitude': 0.4, 'score': -0.4}, 
      'language': 'en', 
      'sentences': [
        {'text': {'content': 'What do you think of Amy Poehler?', 'beginOffset': 0}, 
                 'sentiment': {'polarity': -1, 'magnitude': 0.4, 'score': -0.4}}]
    }

As can be seen in the example above, we get an object back with annotation information for each User Query. In particular, note the `tag` field in the `partOfSpeech` objects that are provided for each text token. We use this field to determine the Nouns and Verbs and extract them as important keywords in the Query.

Google's API also does Named-Entity Extraction -- which can be found in the `entities` field -- however there are some caveats that note. Google's API can identify some People, Shows, and Theaters with entity types of `PERSON`, `WORK_OF_ART`, and `THEATER`, respectively. In many respects it is quite good -- however it does not catch everything, particularly small theaters, relatively unknown actors/directors, or shows with common-English-sounding names. For these cases we instead rely on several domain-specific dictionaries to do these entity matches. This will be discussed in more detail in the next section.

It is worth noting that our original approach was to rely heavily on sentence structure to determine the type of question that the User had provided. We had attempted to use the `dependencyEdge` `label`'s for this task. The idea was that by extracting the Noun-Subject and (Direct/Indirect) Objects, we would be able to eschew most other types of Entity Extraction and have a highly flexible framework for routing queries as it wasn't dependent on the quality of any dictionaries or Entity Extraction libraries. However, we found that while we were able to achieve some success with this approach, it was also quite difficult to add new question types without affecting work that had already been done, and, perhaps most importantly, in many cases it was simply impossible to distinguish between question types without knowing what type of entity a given subject or object actually was. For example, we ended up having separate implementations for Theater and Person queries, so we still needed to identify a person or theater to distinguish between simple queries. Consider the perhaps contrived example "What do you think of the Goodman?" versus "What do you think of John Goodman?". Here, entity extraction is vital.

#### Find Custom Theater-Specific Entities
Having established the importance of Entity-extraction in this process, we pursued a couple approaches. First, as described above, we tried to use the Google Entity Extraction that we got automatically when tagging the query with the API, but this was only moderately successful. Then, we set out to find additional, external dictionaries of Actors, Directors, Theaters, and Shows, so that we could more effectively identify these entities in the queries. The process of compiling these dictionaries is described in greater detail in [Data Sources and Preprocessing](https://github.com/kapil1garg/eecs338-chris-jones/wiki/Data-Sources-and-Preprocessing).

With these augmented dictionaries in hand, the process for identifying entities in the Query is rather simple: we iterate through each one and do a regular expression search in the query to find matches. If a match is found, then we append it to a list member in the class instance for later use in the query router. As an aside -- this technique is far from the most computationally efficient, however its _fast enough_ as our bottlenecks in performance so far have largely come later in Response Generation.

#### Determine Question Framework
With all the Nouns, Verbs, and Entities identified and extracted, the final step in query analysis is to determine the _Question Framework_. By this we mean determine the underlying skeleton of the question (with specific Entities removed/replaced) so that we can more effectively route to different query-handler functions. This step help us determine if the user asked a question about an actor more similar to "What was ACTOR's best performance?" or "Is ACTOR a good actor?".

We adopted a relatively simple approach for this part as well -- since all of the entities have already been identified and added to class data members by this point, we simply iterate through these lists, find the locations of each of the entities in the original query and replace with the entity type. Using the simple example from above:

* "What do you think of the Goodman?" becomes "What do you think of THEATER"
* "What do you think of John Goodman?" becomes "What do you think of PERSON"

Once this is done for Shows, Theaters, People, and Genres, we then do the same for any Nouns that have not already been replaced. This is then used later in the Query Router, discussed in more detail in the next section.

## Query Router


After the User Query is annotated, we need to actually route to the correct query-handler function. This is implemented in the [ChrisJones Class](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/chrisjones.py#L32) (in the `respond()` method).

After several iterations, we landed on a simple, modular implementation that emphasises extensibility. As there are a lot of moving parts in this project, we needed a query router that would easily support adding new question types (without interfering with existing ones). The process is:

1. Accept and Annotate User Query (see above)

2. Determine the User Query Question Group

  a. Check the special cases (e.g. Favorites, Sentiment)

  b. Check `AnnotatedQuery` for Genre matches

  c. Check `AnnotatedQuery` for Theater matches

  d. Check `AnnotatedQuery` for People matches

  e. Check `AnnotatedQuery` for Show matches

  f. Check `AnnotatedQuery` for Location matches

3. Determine the closest sub-type for the question

  a. Get the question framework (see above)

  b. Compare against sub-type frameworks within the most appropriate question group using Fuzzy Matching and select closest framework

  c. Call handler by using a Python Dictionary as a switch statement where the keys are the question frameworks and the values are the handler functions

4. If nothing has matched so far, fall back to a default query-handling function

We'll discuss the Query-Handling functions and Response Generation in the next section.

## Response Generation

In this section we will discuss our approaches to the query-handling functions as well as output formatting.

### Query Handler Techniques
#### Watson-esque Expected Answer Formulae
The first approach that we took to generating responses is inspired by an approach many know from IBM Watson. The general idea is to enumerate a series of _answer formulae_ that are sentences or sentence fragments that are similar to the type of response you would expect to receive after asking a question. Then, to do a search through the text corpus for sentences that match (or are otherwise close) to one or more of these formulae, and return the best matches. Consider this simple example:

*Question:* "Do you like Second City?"

*Answer Formulae*:
* "I like Second City"
* "I hate Second City"
* "Second City is my favorite comedy theater"

If we received the question "Do you like Second City?" from the user, we would then iterate through our list of answer formulae and search in the text corpus to find the best match to "I like Second City", "I hate Second City", or "Second City is my favorite comedy theater". We ran into a couple limitations with this approach given our scope and time restrictions. First, while we were never going to reach an exhaustive set of answer formulae for any question type, we still found reaching a _critical mass_ (so to speak) a slow and manual process. This became difficult to apply to a large number of question types and expand quickly. Secondly, we found that Chris Jones' writing style often interfered with this approach. Consider the possible answer from one of Chris Jones' articles about Second City

> For the last 18 months or so, the Second City mainstage has been in a Cubs-like slump, while the second-tier e.t.c. space (which had the benefit of performers like Keegan-Michael Key) was doing some of the long-established troupe's best work in years.

Here, his answer doesn't fit any one of our formulae and thus wouldn't be caught. However, it is exactly the kind of response that we would love to catch -- a sentence full of opinion that uses Chris' characteristic voice and simultaneously identifies weaknesses and heaps praise when he considers it due.

#### Simplified Watson-esque Approach (With Elasticsearch)

After running into the limitations described above, we found that we could achieve the same benefits of the Watson answer-formulae approach with a simpler implementation that also afforded us a more extensible framework. We translated these answer forumulae into dictionaries of words that expect would be in the sentences that we want returned. Clearly, this is very similar to the above approach, but since it works on a list of words rather than sentences/sentence fragements its easier to expand formulae in this format. For example, when working on a query about whether or not Chris Jones likes a particular actor, we read through a number of his articles to see how he tended to describe actors. With even a relatively small list in hand, we were then able to look up synonyms and expand our term list quickly. So, for the actor queries, we noted that he often describes actors as "strong", "dynamic", "up-and-coming", "disappointing", or "focused". Then we, looked up and included synoyms like "emerging", "excellent", "flat", and "intelligent" (see People Queries implementation notes below). We then passed these into an Elasticseach query requiring matches for the Subject (person, theater, etc.) and using the `should` clause to prefer sentences with as many of these words as possible.

We found that this allowed us to quickly add additional question handlers that were able to share a lot of the same code (allowing us to reuse query structures and subsequent response formatting functions).

We also found that, by and large, this was akin to (semi-)manually creating a small-scale sentiment analysis dictionary. By this we mean that many simple implementations of sentiment analysis involve curating a _sentiment lexicon_ which contains two or more dictionaries of positive, negative, and sometimes neutral words. Then, sentences' sentiments are computed by counting up the number of positive, negative, and neutral matches. Here, we weren't so interested in a positive/negative score, but nonetheless found that the words we were selecting were often high-polarity words that would likely be in sentiment lexicons. This led us to develop another approach for searching/selecting responses that relied directly on sentiment analysis, discussed in the next section.

Our final sets of query handlers rely primarily on this technique and the sentiment analysis technique described below.


#### Sentiment Analysis
Sentiment Analysis queries are those where a user asks, "Do you *x* about *y*?", where *x* is a feeling (like/dislike/love/hate) and *y* is a theater, actor, director, etc. Given that Chris often reviews multiple shows of the same play and that he references plays in reviews unrelated to the play, we must take care in selecting what sentiment value is correct. Thus, we first take a subset of the relevant documents related to the query and compute the average sentiment for them. This gives us a metric for what Chris "feels" about the query. To then retrieve a sentence that sums up his feeling, we use subjectivity as a metric at the sentence level, with the rationale being that the more subjective a sentence is, the more of his feelings are captured by it. 

The approach, in greater detail, is as follows:

1. Find all relevant documents related to the query (using the `Full text:` field) and retrieve their relevance scores (greater than 0). From these, compute the median relevance and retrieve all documents with a relevance score greater than or equal to that value (let's call this the *relevant document set*).  

2. Using the second set of documents, compute the average sentiment of the documents. Then, using Euclidean Distance, find the document closest in sentiment to this value in the *relevant document set* (let's call this the *target document*).

3. For each sentence in the *target document*, compute the sentence subjectivity. Subjectivity is computed using a Naïve Bayes bag-of-words model trained on a dataset of 5,000 examples each of subjective and objective sentences from the [NLTK](http://www.nltk.org/howto/sentiment.html). We then take the sentence with the maximum subjectivity and return it. 

This approach generally works well for shows and people, and lesser so for theaters. We believe this happens due to the greater impact of the show on the sentiment of a piece rather than the theater group itself. The performance is very much dependent on the number of articles related to the query, and the article style. For example, a query where the relevant documents is limited and the most relevant document is an announcement-like piece rather than a review, our approach cannot accurately determine Chris' feelings towards the query. 

### Providing Appropriate Context in Responses
If there was one primary challenge in this project it would likely have been the issue of context. Context is hugely important in determining what kind of question the User is asking; context is important in determining what to search for and which responses to select; and, finally, context is paramount when returning the resopnse to the User. This section focuses on the response formatting part of this issue.

Since this project takes the Information-retrieval approach, each of our responses are a string of text extracted from a corpus of documents written and published by Chris Jones over the last 30 years. When we are returning that information back to the user, we want to make sure that we give enough context about where the text came from that it makes sense to the user, but not so much context that its overwhelming or distracting to the user. 

Our first prototype version did entire document retrieval. However, this often led to more than 5 or 6 paragraphs getting returned to the user, which is not appropriate for this application. The next version returned single sentences. The rationale here was that this would be more consistent with the chatbot-style interaction that we're used to seeing, and would be rapidly digestible by a User. However, we often found many short sentences getting returned that were great matches to our queries, but didn't actually contain all the information we wanted -- it was frequently spread across two or three sentences. So, we started to add more contextual information back in to aid the user in their interpretation.

Our final version returned the full paragraph that contained the best-matching sentence, with that sentence indicated in bold, as well as the title of the source article, so that a user could quickly determine the subject of the article (or even look up the full text and read more if they were interested).

For example:

"What is the best show you have ever seen?"

> **I've seen pretty much ever show Cirque has ever produced.** And Daniele Finzi Pasca's superb "Corteo," the latest touring show, which has landed in Chicago this summer, is one of the very best of the tent shows. It might ery well be the best, although form any people, the first Cirque show they see is the one for which they feel the most ongoing affection. Still, even for jaded Cirque veterans, there's something special about this show.
> 
> _From: Joy and awe 'Corteo' an exuberant, infectious masterpiece_


### Implementation Notes on Question Types
All of these query-handlers were implemented with flexibility in mind. Each one will pass the identified person, show, genre, noun, etc. from the `AnnotatedQuery` object through into the query to ensure that the matches are specific to that User Question without requiring that we manually write sub-cases for hundreds or thousands of variations.

#### [Favorites](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/default_query.py#L234)

We implement the 'favorites' query-handler using the Watson-esque approach described above. Here, we started with the seed dictionary "favorite" and "best", and then augmented it with several terms we found through reading relevant articles in the corpus. We added terms like "outstanding", "killer", and "greatest" which we found directly in his writing. Then, we augmented this dictionary with synonyms to help find richer matches.

Right now, we cover these questions types:

* 'do you have a favorite actor'
* 'do you have a favorite director'
* 'do you have a favorite actress'
* 'do you have a favorite playwright'
* 'do you have a favorite show'
* 'do you have a favorite theater'
* 'do you have a favorite theatre'
* 'who is your favorite actor'
* 'who is your favorite director'
* 'who is your favorite actress'
* 'who is your favorite playwright'
* 'what is your favorite show'
* 'what is your favorite theater'
* 'what is your favorite theatre'
                    
Notice that this same query is able to cover shows, theaters, and people. This is becuase we pass through the NOUN (in this case actor, director, show, etc.) to the query in the `must` clause to make sure that the matches are relevant, and the score them by the presence of the words in the dictionary mentioned above.

#### [Theaters](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/theater_query.py)

We support three primary types of Theater Queries:

* What was your favorite show at THEATER?
* How has THEATER changed over time?
* I want to go to THEATER, do you think it is good?

The primary approach of these queries is to find relevant documents using the whole User Query (using the tf-idf approach) and then filter the results by searching for the sentence(s) where the Theater name is contained (or which contain strings like "at THEATER"). Going forward, we think that these types of queries will benefit the most from richer context-handling (see Next Steps #4)

#### [People](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/default_query.py#L111)

We support three types of People queries:

1. What was PERSON's best performance

2. Do you think PERSON is a good NOUN

3. What do you think of PERSON

All three of these are implemented using the _Watson-esque_ technique described above. Each has small variations such as including an additional Noun in (2) or varying dictionaries. We also found that using the Sentiment Analysis handler for (3) to be very effective, and use that handler instead when the question is asked as "do you like/love/dislike/etc. PERSON?".

#### [Shows](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/show_query.py)
We support two types of show queries: 

1. What did you think of *show*?

2. What did you think of *performer* in *show*? 

With the first, we find all documents containing the *show* in `Full Text:`, pick the one with the highest sentiment, and return a sentence that contains *show* in it. For the second, we find all documents that contain *show* in `Full Text:` and 
*performer* in a sentence. The sentence containing the *performer* is returned.

The approach for (1) is a bit more naïve than what sentiment queries do and the sentiment queries can typically answer this question better. For (2), however, we usually have good performance since the documents are filtered down by two parameters. This usually means that we get only his reviews where he talks specifically about the performers and their performances. 

#### [Locations](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/default_query.py#L268)

At the time of writing, we only support two types of Location queries (and use the default query for the rest). These two are:

* What embodies the essence of Chicago Theater?

* How is Chicago different from New York?

We identified early on that there are certain types of questions -- those that involve more critical thought or comparison -- that are difficult to capture with sentiment analysis or adjective matching. After discussing this in one of early demos we were given the suggestion that we collect good or otherwise reasonable responses for these kinds of questions as we come accross them in the dataset and add them to special-case handlers. So, as a way of demonstrating the router's flexibility to handle this approach, we found and saved specific responses for these two questions and defer to another query-handler (default, in this case) for other Locations that don't fit one of these two types.


#### [Sentiment](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/es_sentiment_selection.py)
*See [Sentiment Analysis](https://github.com/kapil1garg/eecs338-chris-jones/wiki/Query-Routing-and-Response-Generation#sentiment-analysis) above.*

#### [Genres](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/chrisjones.py#L78)

Since questions about Genres tend to be naturally suited to aggregation -- since there are a lot of shows over many years that fit into that same genre -- we used a combination of techniques for genres. We try to catch all of the User Questions about liking/hating/etc. genres and handling those with the Sentiment Analysis handler. For the other types, we actually found that the default query tended to yield good results.

#### [Wildcard/Default](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/default_query.py#L9)

This is a catchall type of query that we use for either factoid questions, or when the query router doesn't find a good match. This is actually a very simple implementation. We use the `query_string` clause to rank documents based on the entire user query (using the default tf-idf scoring), and then we extract the sentence from the highest ranking document that matches the Noun in the User Query. We then pass this through the response formatter and return to the user.

This approach works surprisingly well in some cases, and usually doesn't fail too badly. By this we mean that while the Sentiment Analysis queries often result in either great responses or essentially junk, this default or fallback query almost always returns a match (as long as the query is within the Theater or entertainment domain), it just may not be a specific as one of the other types of queries described above.


## Next Steps
1. Reincorporate sentence structure (Objects, Subjects, etc.) to make richer query router
2. Expand our datasets to make Entity Matching better, as discussed in Data Sources and Preprocessing
3. Look into alternatives to the FuzzyMatcher step in the Query Router that may be more robust
4. Improve support for Context-Rich User Queries (e.g. improve support when a user includes a date/time/etc.)
5. Integrated automated term-expansion to expand our handler-function dictionaries
6. Expand response formatting to include components from multiple documents

  a. e.g. in response to a query "what do you think of ACTOR?" we might find one paragraph where Chris liked the actor, another where he didn't, and then stitch them together to give a richer answer
