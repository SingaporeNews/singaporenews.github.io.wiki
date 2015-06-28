## Revamp of The Singapore News Story for ArtScience Museum exhibition

**Data source**

The content of the visualization will be upgraded to 50-word abstracts of all available articles from the Straits Times, from 1845-2009. Previously, only headlines from Page 1 in the years 1955-2009 were considered. As before, the abstracts will be sourced from [digitized archives of the National Library Board](http://eresources.nlb.gov.sg/newspapers/Microfilm/Reel.aspx?title=f81a4017-bb01-4faf-8b69-ae4cd08ffb17).

**Data structuring**

The raw data contains rows in the format **Date-Page Info-Abstract**. Dates with non-existent data are marked by '909090' or '808080'. Two principal data structures are required for the eventual visualization: a json structure containing year:topword:frequency:abstract for the treemap (see **Visualization** below), and a term-by-year matrix for the frequency chart. To obtain these structures, we start by extracting a csv containing year-word-tag-frequency.

**Data tagging and cleaning**

A central challenge to creating the visualization is to obtain a meaningful set of words. This means excluding so-called 'stopwords' common in the English language, but also removing words that are routine in journalistic writing (e.g. 'correspondent', 'said', 'yesterday') and are not pertinent to communicating the story at hand. In addition, the raw abstracts contain a lot of unrecognizable or mistranslated words due to imperfect OCR-based digitization. 

It may be possible to remove such dross using Part-of-Speech (PoS) tagging, retaining only words recognizably tagged as nouns and verbs, for example. An analysis looking at the distribution of tags across the years can determine how prevalent uninformative tags are. This [script](https://github.com/SingaporeNews/singaporenews.github.io/blob/master/program/Abstract_wordcount_tagcount.py) extracts unique words and their associated tag and frequency for each year. 

Alternatively, one may tag the words by page, collecting frequency information at this level for each word. The justification 







**Visualization**


