# GSoC 2015

This project is being done as part of GSoC 2015 by [Naveen Madhire](https://github.com/naveenmadhire)

This is a sketch of the Road Map.

Milestones:
- ~~Identify functions that are priority for re-generating spotlight models - **[Warm up/Bonding]**~~

- Find/Fix a wikipedia dump parser (...Jsonpedia, Cloud9, Bliki..) - **[Weeks: 1, 2, 3]**
Week 1 - 25th May to 29th May
Modified the JSONpedia code to output paragraphs and links in the output file. This would be useful downstream for calculating token counts.

Week 2 - 1st June to 5th June
Implement JSONPedia code in Spark to convert the Wikipedia dump into a JSON format with one article per line.


- Re-rewrite Priority functions - **[Weeks: 4, 5, 6]** :
    - Entity Counts
    - Surface Form Counts
    - Pair Counts
    - Token Counts
- Resolve DBPedia Identifiers (i.e: Resolve Redirects) - **[Weeks: 7]**
- Re-rewrite additional non-priority functions - **[Weeks: 8]**
- Update Scripts to generate Spotlight Models (Quickstarter, Dbpedia-Spotlight/bin) - **[Weeks: 9]**
- SF discount(Better Automatisation [Optional]) **[Weeks: 10, 11]**
- Generate new models for supported Languages - **[Weeks: 12]**

----------

## Weeks

- 1-week - May 25th-29th
- 2-week - June 1st-5th
- 3-week - June 8th-12th
- 4-week - June 15th-19th
- 5-week - June 22nd-26th
- 6-week - June 29-July 3rd
- 7-week - July 6th-10th
- 8-week - July 13th-17th
- 9-week - July 20th-24th
- 10-week - July 27th-31th
- 11-week - August 3rd-7th
- 12-week - August 10th-14th
- 13-week - August 17th-21st 
- August 22nd - submit code
- September 25th - Soft deadline

