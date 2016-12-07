## Overview
This page covers our approach to taking, analyzing, and ultimately responding to a User's query.

## Query Annotation
Before we can determine how to respond to a User's query, we must first determine what it is that they are asking. To accomplish this, we analyze and annotate their query. To help with that, we wrote the [QueryAnalyzer and AnnotatedQuery Classes](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/QueryAnalyzer.py). There are three main features of this module.

1. Retrieve the annotations from the [Google NLP API](https://cloud.google.com/natural-language/)
2. Identify and accumulate the matches from our Custom _Domain Specific_ Dictionaries
3. Replace Nouns, Genres, People, etc. to determine closest Question Framework

We will discuss each of these in more detail below:

#### Retrieve Google Annotations
There are three main components of the Google NLP API responses: Grammatical/Part-of-Speech Annotation, Named Entity Extraction, and Sentiment Analysis.

> {
>   'tokens': [
>     {'text': {'content': 'What', 'beginOffset': 0}, 'dependencyEdge': {'headTokenIndex': 3, 'label': 'DOBJ'}, 'partOfSpeech': {'case': 'CASE_UNKNOWN', 'reciprocity': 'RECIPROCITY_UNKNOWN', 'mood': 'MOOD_UNKNOWN', 'form': 'FORM_UNKNOWN', 'gender': 'GENDER_UNKNOWN', 'number': 'SINGULAR', 'person': 'THIRD', 'tag': 'PRON', 'tense': 'TENSE_UNKNOWN', 'aspect': 'ASPECT_UNKNOWN', 'proper': 'PROPER_UNKNOWN', 'voice': 'VOICE_UNKNOWN'}, 'lemma': 'What'}, 
>     {'text': {'content': 'do', 'beginOffset': 5}, 'dependencyEdge': {'headTokenIndex': 3, 'label': 'AUX'}, 'partOfSpeech': {'case': 'CASE_UNKNOWN', 'reciprocity': 'RECIPROCITY_UNKNOWN', 'mood': 'INDICATIVE', 'form': 'FORM_UNKNOWN', 'gender': 'GENDER_UNKNOWN', 'number': 'NUMBER_UNKNOWN', 'person': 'PERSON_UNKNOWN', 'tag': 'VERB', 'tense': 'PRESENT', 'aspect': 'ASPECT_UNKNOWN', 'proper': 'PROPER_UNKNOWN', 'voice': 'VOICE_UNKNOWN'}, 'lemma': 'do'}, 
>     {'text': {'content': 'yo', 'beginOffset': 8}, 'dependencyEdge': {'headTokenIndex': 3, 'label': 'NSUBJ'}, 'partOfSpeech': {'case': 'NOMINATIVE', 'reciprocity': 'RECIPROCITY_UNKNOWN', 'mood': 'MOOD_UNKNOWN', 'form': 'FORM_UNKNOWN', 'gender': 'GENDER_UNKNOWN', 'number': 'NUMBER_UNKNOWN', 'person': 'SECOND', 'tag': 'PRON', 'tense': 'TENSE_UNKNOWN', 'aspect': 'ASPECT_UNKNOWN', 'proper': 'PROPER_UNKNOWN', 'voice': 'VOICE_UNKNOWN'}, 'lemma': 'yo'}, 
>     {'text': {'content': 'think', 'beginOffset': 12}, 'dependencyEdge': {'headTokenIndex': 3, 'label': 'ROOT'}, 'partOfSpeech': {'case': 'CASE_UNKNOWN', 'reciprocity': 'RECIPROCITY_UNKNOWN', 'mood': 'MOOD_UNKNOWN', 'form': 'FORM_UNKNOWN', 'gender': 'GENDER_UNKNOWN', 'number': 'NUMBER_UNKNOWN', 'person': 'PERSON_UNKNOWN', 'tag': 'VERB', 'tense': 'TENSE_UNKNOWN', 'aspect': 'ASPECT_UNKNOWN', 'proper': 'PROPER_UNKNOWN', 'voice': 'VOICE_UNKNOWN'}, 'lemma': 'think'}, 
>     {'text': {'content': 'of', 'beginOffset': 18}, 'dependencyEdge': {'headTokenIndex': 3, 'label': 'PREP'}, 'partOfSpeech': {'case': 'CASE_UNKNOWN', 'reciprocity': 'RECIPROCITY_UNKNOWN', 'mood': 'MOOD_UNKNOWN', 'form': 'FORM_UNKNOWN', 'gender': 'GENDER_UNKNOWN', 'number': 'NUMBER_UNKNOWN', 'person': 'PERSON_UNKNOWN', 'tag': 'ADP', 'tense': 'TENSE_UNKNOWN', 'aspect': 'ASPECT_UNKNOWN', 'proper': 'PROPER_UNKNOWN', 'voice': 'VOICE_UNKNOWN'}, 'lemma': 'of'}, 
>     {'text': {'content': 'Amy', 'beginOffset': 21}, 'dependencyEdge': {'headTokenIndex': 6, 'label': 'NN'}, 'partOfSpeech': {'case': 'CASE_UNKNOWN', 'reciprocity': 'RECIPROCITY_UNKNOWN', 'mood': 'MOOD_UNKNOWN', 'form': 'FORM_UNKNOWN', 'gender': 'GENDER_UNKNOWN', 'number': 'SINGULAR', 'person': 'PERSON_UNKNOWN', 'tag': 'NOUN', 'tense': 'TENSE_UNKNOWN', 'aspect': 'ASPECT_UNKNOWN', 'proper': 'PROPER', 'voice': 'VOICE_UNKNOWN'}, 'lemma': 'Amy'}, 
>     {'text': {'content': 'Poehler', 'beginOffset': 25}, 'dependencyEdge': {'headTokenIndex': 4, 'label': 'POBJ'}, 'partOfSpeech': {'case': 'CASE_UNKNOWN', 'reciprocity': 'RECIPROCITY_UNKNOWN', 'mood': 'MOOD_UNKNOWN', 'form': 'FORM_UNKNOWN', 'gender': 'GENDER_UNKNOWN', 'number': 'SINGULAR', 'person': 'PERSON_UNKNOWN', 'tag': 'NOUN', 'tense': 'TENSE_UNKNOWN', 'aspect': 'ASPECT_UNKNOWN', 'proper': 'PROPER', 'voice': 'VOICE_UNKNOWN'}, 'lemma': 'Poehler'}, 
>     {'text': {'content': '?', 'beginOffset': 32}, 'dependencyEdge': {'headTokenIndex': 3, 'label': 'P'}, 'partOfSpeech': {'case': 'CASE_UNKNOWN', 'reciprocity': 'RECIPROCITY_UNKNOWN', 'mood': 'MOOD_UNKNOWN', 'form': 'FORM_UNKNOWN', 'gender': 'GENDER_UNKNOWN', 'number': 'NUMBER_UNKNOWN', 'person': 'PERSON_UNKNOWN', 'tag': 'PUNCT', 'tense': 'TENSE_UNKNOWN', 'aspect': 'ASPECT_UNKNOWN', 'proper': 'PROPER_UNKNOWN', 'voice': 'VOICE_UNKNOWN'}, 'lemma': '?'}
>   ], 
>   'entities': [{'salience': 1, 'mentions': [{'text': {'content': 'Amy Poehler', 'beginOffset': 21}, 'type': 'PROPER'}], 'type': 'PERSON', 'name': 'Amy Poehler', 'metadata': {'mid': '/m/03q45x', 'wikipedia_url': 'http://en.wikipedia.org/wiki/Amy_Poehler'}}], 
>   'documentSentiment': {'polarity': -1, 'magnitude': 0.4, 'score': -0.4}, 
>   'language': 'en', 
>   'sentences': [{'text': {'content': 'What do you think of Amy Poehler?', 'beginOffset': 0}, 'sentiment': {'polarity': -1, 'magnitude': 0.4, 'score': -0.4}}]
> }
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
