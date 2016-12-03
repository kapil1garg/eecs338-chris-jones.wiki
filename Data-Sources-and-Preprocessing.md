## Overview
Chris Jones is a theater critic who has written for the Chicago Tribune for several decades. Our primary data set was a corpus of roughly 8000 of his articles. We also augmented our dataset with lists of Actors, Directors, Shows, and Theaters from several external sources.

## Data Sources
* Chris Jones' Articles - Accessed with ProQuest via Northwestern University Library
* Theater List - [Chicago Plays Member List](http://www.chicagoplays.com/member-list.html)
* Show List - [Broadway World](http://www.broadwayworld.com/chicago/regionalshows.cfm?ModPagespeed=off)
* Actors, Directors, etc - [Chicago Theatre History Project](http://www.chicagotheatrehistoryproject.org/database.php)

### Chris Jones' Articles
We were able to access roughly 8000 articles written by Chris Jones throughout his career within ProQuest. Their tool allowed us to save the articles in text format and included the full text of the article, as well as some metadata such as source links, subjects/tags, dates, original photo credits, author(s), etc. An original article was of the format:

> Document 6 of 1000
> 
> Flaw-filled tale about newspaper story needs rewrite
> 
> Author: Jones, Chris
> 
> http://turing.library.northwestern.edu/login?url=http://search.proquest.com/docview/1507772623?accountid=12861
> 
> Abstract: Weber is an actor for whom I have great respect, but he makes the choice here to turn his fellow into a dour and, frankly, odious man, without showing us any spark of what might have attracted all the loyal students from whom we keep hearing. Because this guy is constantly talking -- in another trite device, history lectures are interspersed with the rest of the scenes -- our lack of any empathetic feeling for the dude is, frankly, fatal.
> 
> Links: http://hopper.library.northwestern.edu/sfx?genre=article&amp;sid=ProQ:&amp;atitle=Flaw-filled+tale+about+newspaper+story+needs+rewrite&amp;title=Chicago+Tribune&amp;issn=10856706&amp;date=2014-03-17&amp;volume=&amp;issue=&amp;spage=4&amp;pid=Jones%2C+Chris
> 
> Full text:   'American Myth' *1/2
> For a play supposedly concerned with the veracity of a man, there sure is a lot that does not ring true in "American Myth," a real clunker and schematic snoozer of a spring show from \[...\]
> - - -
> When: Through April 6
> Where: Greenhouse Theater Center Studio
> Running time: 2 hours, 15 minutes
> Tickets: $29-$39 at 773-404-7336 or americanbluestheater.com
> ----------
> cjones5@tribune.com
> Twitter @ChrisJonesTrib
> theaterchat.chicagotribune.com
> Credit: By Chris Jones, Tribune critic
> Illustration Caption: Photo: Cheryl Graeff, from left, Mick Weber and Terry Hamilton in a production that is seriously underpaced. JOHNNY KNIGHT PHOTO
> 
> Subject: Theater -- American Myth
> 
> Title: Flaw-filled tale about newspaper story needs rewrite
> 
> Publication title: Chicago Tribune
> 
> Pages: 4.4
> 
> Publication year: 2014
> 
> Publication date: Mar 17, 2014
> 
> Year: 2014
> 
> Section: Arts + Entertainment
> 
> Publisher: Tribune Publishing Company LLC
> 
> Place of publication: Chicago, Ill.
> 
> Country of publication: United States
> 
> Publication subject: General Interest Periodicals--United States
> 
> ISSN: 10856706
> 
> Source type: Newspapers
> 
> Language of publication: English
> 
> Document type: Theater Review
> 
> ProQuest document ID: 1507772623
> 
> Document URL: http://turing.library.northwestern.edu/login?url=http://search.proquest.com/docview/1507772623?accountid=12861
> 
> Copyright: (Copyright 2014 by the Chicago Tribune)
> 
> Last updated: 2014-06-06
> 
> Database: National Newspapers Premier,Chicago Tribune


We saved these articles in groups of roughly 1000 at a time into `txt` files, and wrote a [script to separate the documents](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/data/clean_data.py). We then wrote [another script](https://github.com/kapil1garg/eecs338-chris-jones/blob/master/more_parsing.py) to parse the fields in the separated text documents into python dictionaries, and eventually JSON to upload to Elasticsearch.


