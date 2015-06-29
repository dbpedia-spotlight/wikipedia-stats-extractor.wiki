### Re-modelling PigNlproc Project
This project is the whole rewrite of [PigNlproc](https://github.com/dbpedia-spotlight/pignlproc). PigNlproc parses the wikipedia dump and creates uri counts, surface form counts, token counts which would then be used in DBPedia -spotlight for creating models. Hence this project is useful in terms of different language models created.

**GSOC Plan**

This project has two main important moduels
1. Parsing the raw WikiPedia dump.
2. Creating the respective counts out of WikiPedia text.

After thorough analysis of different wiki parsers like JWPL,Jsonpedia,JsonWikipedia,Cloud9,wtf_wikipedia. [Jsonwikipedia](https://github.com/diegoceccarelli/json-wikipedia) seemed to be a good fit for parsing the each wikiarticle from raw wikipedia dump into JSON. The obtained JSON with the help of Apache Spark framework can be used for calculating the counts.

_JSON-WikiPedia Changes_

I made below changes to json-wikipedia to be suitable for use in extraction of links, paragraph text and other details to be useful for calculating the counts downstream
* Added the Start and End span of the links identified in the wiki text during parsing
* Removed the logic for parsing External links
* Added a new ParagrapghLinks element in the Json output which will have the Paragraph text and all the links(with start and end spans) associated with the paragraph
* Added logic to output clean wiki article text.
* Added logic for parsing the [Redirects](https://github.com/naveenmadhire/json-wikipedia-dbspotlight/blob/master/src/main/java/it/cnr/isti/hpc/wikipedia/parser/Locale.java#L66)
* Removed unwanted and unused fields from the JSON Output.
* Added the logic to remove the Templates [TEMPLATE] elements from the paragraph text and article text.
* Added the logic to remove reference tags from the article text <ref> </ref>. The logic is [here](https://github.com/naveenmadhire/json-wikipedia-dbspotlight/blob/master/src/main/java/org/dbpedia/spotlight/mediawiki/ModularParser.java#L934)
* Added additional language modifiers which were identified during testing.[Logic](https://github.com/naveenmadhire/json-wikipedia-dbspotlight/blob/master/src/main/java/org/dbpedia/spotlight/mediawiki/MediaWikiParserFactory.java#l204)
* Test case for Link extraction.[Here](https://github.com/naveenmadhire/json-wikipedia-dbspotlight/blob/master/src/test/java/org/dbpedia/spotlight/parsertest/WikiParserTest.java)


_Various Counts Changes_

Implementing URI Counts was 
