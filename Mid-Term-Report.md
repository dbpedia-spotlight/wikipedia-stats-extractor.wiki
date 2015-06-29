### Re-modelling PigNlproc Project
This project is the whole rewrite of [PigNlproc](https://github.com/dbpedia-spotlight/pignlproc). PigNlproc parses the wikipedia dump and creates uri counts, surface form counts, token counts which would then be used in DBPedia -spotlight for creating models. Hence this project is useful in terms of different language models created.

**GSOC Plan**

This project has two main important moduels
1. Parsing the raw WikiPedia dump.
2. Creating the respective counts out of WikiPedia text.

After thorough analysis of different wiki parsers like JWPL,Jsonpedia,JsonWikipedia,Cloud9,wtf_wikipedia. [Jsonwikipedia](https://github.com/diegoceccarelli/json-wikipedia) seemed to be a good fit for parsing the each wikiarticle from raw wikipedia dump into JSON. The obtained JSON with the help of Apache Spark framework can be used for calculating the counts.

I made below changes to json-wikipedia to be suitable for use in extraction of links, paragraph text and other details to be useful for calculating the counts downstream
* adsfasdf