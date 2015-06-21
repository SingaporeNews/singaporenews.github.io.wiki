## Revamp of The Singapore News Story for ArtScience Museum exhibition

**Data source**

The content of the visualization will be upgraded to 50-word abstracts of all available articles from the Straits Times, from 1845-2009. Previously, only headlines from Page 1 in the years 1955-2009 were considered. As before, the abstracts will be sourced from [digitized archives of the National Library Board](http://eresources.nlb.gov.sg/newspapers/Microfilm/Reel.aspx?title=f81a4017-bb01-4faf-8b69-ae4cd08ffb17).

**Data structuring**

The raw data contains rows in the format **Date-Page Info-Abstract**. Dates with non-existent data are marked by '909090' or '808080'. Two principal data structures are required for the eventual visualization: a json structure containing year:topword:frequency:abstract for the treemap (see **Visualization** below), and a term-by-year matrix for the frequency chart. To obtain these structures, we start by extracting a csv containing year-word-tag-frequency.

**Data summary and cleaning**

The raw abstracts contain a lot of unrecognizable or mistranslated words due to imperfect OCR-based digitization. It may be possible to remove such dross using Part-of-Speech (PoS) tagging, retaining only words recognizably tagged as nouns and verbs, for example. An analysis looking at the distribution of tags across the years can determine how widespread such errors of transmission are from year to year. This [script](https://github.com/SingaporeNews/singaporenews.github.io/blob/master/program/Abstract_wordcount_tagcount.py) extracts unique words and their associated tag and frequency for each year. 

In addition, articles may come from wire sources or reported domestically. Wire sources will be annotated in the Page column as 'REUTERS', 'AP','UPI' etc. It will be interesting to consider the different distribution of words between such sources, so separate csv files will be created.





**Visualization**

1. Frequency chart: Word by year matrix, populated by frequency

2. Treemap: Year, page, word, page, frequency table >> Year, page, top word, frequency json
