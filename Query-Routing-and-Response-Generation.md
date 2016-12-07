## Overview
This page covers our approach to taking, analyzing, and ultimately responding to a User's query.

## Query Annotation
Before we can determine how to respond to a User's query, we must first determine what it is that they are asking. To accomplish this, we analyze and annotate their query. To help with that, we wrote the [QueryAnalyzer and AnnotatedQuery Classes](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/QueryAnalyzer.py). There are three main features of this module.

1. Retrieve the annotations from the [Google NLP API](https://cloud.google.com/natural-language/)
2. Identify and accumulate the matches from our Custom _Domain Specific_ Dictionaries
3. Replace Nouns, Genres, People, etc. to determine closest Question Framework

We will discuss each of these in more detail below:

#### Retrieve Google Annotations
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
