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
#### Determine Question Framework

## Query Router

## Response Generation

### Question Types

#### Favorites
#### Genres
#### Theaters
#### People
#### Shows
#### Locations
#### Sentiment
#### Wildcard/Default
