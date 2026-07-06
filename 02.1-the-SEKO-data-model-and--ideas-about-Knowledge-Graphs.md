If an ontology would work on a base for a music knowledge graph, many more relationships should be added than just the hierarchy or organology of the instruments.
> _Someone must have solved this puzzle of information already, but I will spell this out so that it would not haunt me in my head all the time..._

## Top concepts and hierarchy
One of the following  grouping would seem to form the top concepts for the ontology. 

In the current Seko ontology at finto.fi the hierarchy view is not available at the top while viewing inside, you will discover it:  topConcept: **esittäjä** http://urn.fi/urn:nbn:fi:au:seko:01225 - **performer**
- This is actually the same top concept as in LCMPT! As far as I see LCMPT has two top concepts.  Their narrower concepts differ a little from Seko.
    - LCMPT topConcepts **[ensemble](http://id.loc.gov/authorities/performanceMediums/mp2013015252)** (mixed media is under here), **performer** ("mixed media" is under here, too, as well as "instrument")
    - concepts under "ensemble" [audience](http://id.loc.gov/authorities/performanceMediums/mp2013015033), [continuo](http://id.loc.gov/authorities/performanceMediums/mp2013015173), [instrumental ensemble](http://id.loc.gov/authorities/performanceMediums/mp2013015812)
[mixed media](http://id.loc.gov/authorities/performanceMediums/mp2013015478), [pin peat](http://id.loc.gov/authorities/performanceMediums/mp2014015025), 
[vocal ensemble](http://id.loc.gov/authorities/performanceMediums/mp2013015789)
    - concepts under "performer" (an unspecified participant in a musical work):  [actor](http://id.loc.gov/authorities/performanceMediums/mp2013015004), [audience](http://id.loc.gov/authorities/performanceMediums/mp2013015033), [celebrant](http://id.loc.gov/authorities/performanceMediums/mp2013015117), [conductor](http://id.loc.gov/authorities/performanceMediums/mp2013015171), [dancer](http://id.loc.gov/authorities/performanceMediums/mp2013015202), [instrument](http://id.loc.gov/authorities/performanceMediums/mp2013015354), [mime](http://id.loc.gov/authorities/performanceMediums/mp2013015475), [mixed media](http://id.loc.gov/authorities/performanceMediums/mp2013015478), [signer](http://id.loc.gov/authorities/performanceMediums/mp2013015643), [voice](http://id.loc.gov/authorities/performanceMediums/mp2013015791)

In Seko the **instruments** are at the third level: _esittäjä_ > _ääni_ > **_soitin_** [seko:00953](http://urn.fi/urn:nbn:fi:au:seko:00953) (maybe an error?).  The top level groups for instruments are: 
- [automaattisoitin](https://finto.fi/seko/fi/page/00063) - mechanical instruments, - [kalvosoitin](https://finto.fi/seko/fi/page/00458) - membranophones,  [kielisoitin](https://finto.fi/seko/fi/page/00500) - strings, [kosketinsoitin](https://finto.fi/seko/fi/page/00543) - keyboards, [lyömäsoitin](https://finto.fi/seko/fi/page/00627) - percussions, [puhallinsoitin](https://finto.fi/seko/fi/page/00801) - winds, [sähkösoitin](https://finto.fi/seko/fi/page/01021) - electronic

Some instruments have not been put into any of the above instrument groups and they are shown at this top level (error?):  [berjosta](https://finto.fi/seko/fi/page/00134), [continuo](https://finto.fi/seko/fi/page/00240),  [lelusoitin](https://finto.fi/seko/fi/page/00590), [munniharppu](https://finto.fi/seko/fi/page/00685), [neulaviulu](https://finto.fi/seko/fi/page/00699), [pūslé](https://finto.fi/seko/fi/page/00810), [saha (soitin)](https://finto.fi/seko/fi/page/00877), [sireeni (soitin)](https://finto.fi/seko/fi/page/00939), [suhistuspuu](https://finto.fi/seko/fi/page/00991)

## Concept minimum content
For any concept the **minimum** set of properties is:
- rdfs:type
- skos:prefLabel
- dct:identifier
- skos:broader (or skos:topConeptOf)
- skos:exactMatch 

### Groupings for medium of performance - top concepts and hierarcy
- basic types: instruments,  voices,  ensembles
- types: woodwinds, brass, string, percussion, keyboard, voice, electronic, etc.
- classification - for groups of instruments,
    - e.g. [Hornbostel & Sachs](https://vocabulary.mimo-international.com/HornbostelAndSachs/en/) - provided by Mimo
    - or  music types (eg. wikidata : [Music by culture](https://en.wikipedia.org/wiki/Category:Music_by_culture)[Music by culture](https://en.wikipedia.org/wiki/Category:Music_by_culture) or [Music by genre](https://en.wikipedia.org/wiki/Category:Music_by_genre)[Music by genre](https://en.wikipedia.org/wiki/Category:Music_by_genre) or [Music by ethnicity](https://en.wikipedia.org/wiki/Category:Music_by_ethnicity)[Music by  ethnicity](https://en.wikipedia.org/wiki/Category:Music_by_ethnicity) )


## Mappings
To create interoperability, each conept should be mapped to at least one other international vocabulary which provides PIDs for its concepts by using
a skos:mappingRelation property (one of skos:closeMatch, skos:exactMatch, skos:broadMatch, skos:narrowMatch and skos:relatedMatch).

The mapped international "standard" instrument vocabularies would be according to the current plans:
- Wikidata - musical instruments
    - SPARQL Wikidata - https://w.wiki/6Cn8
- LCMPT Library of Congress Medium of Performance Thesaurus
    - https://id.loc.gov/authorities/performanceMediums.html
- MIMO Thesaurus of musical instrument names 
    - http://www.mimo-db.eu/InstrumentsKeywords#
    - https://vocabulary.mimo-international.com/InstrumentsKeywords/en/ 
- Possibly later
   - Getty AAT
   - Any other major instrument vocabularies, used by large museums and archives or services, such as Europeana. **Make a suggestion**


## Additional relationships
Several of these properties would need an external vocabulary to have more controlled entries.
- Pitch and tuning of the instrument
    - e.g. [bf:musicKey](https://id.loc.gov/ontologies/bibframe.html#p_musicKey)
- Wikipedia page of the instrument (Wikidata) 
    - ``skos:related``
- common names of the instrument 
    - ``schema:name``
- type of playing, e.g. solo or in an ensemble
    - ``bf:ensemble`` (bf:Ensemble which inculde components), ``bf:ensembleType``(range: rdfs:Literal), ``bf:ensembleSize`` (range:bf:EnsembleSize)
- links to other instruments often played with in an ensemble
     - ``skos:related``
- Geospatial information - original location of the instrument if possible (YSO-places)
    - ``dct:spatial``; [schema:spatialCoverage](https://schema.org/spatialCoverage)
- Images of the instrument (Wikidata or Wikimedia commons)
    - [schema:image](https://schema.org/image) (range: schema:ImageObject|URL); ; [schema:photo](https://schema.org/photo)
- Sound of the instrument (Wikimedia commons, major open access recordings)
    - ``dct:relation`` - or a new specified property
- Cultural connection - types of music where the instrument is used - (From Wikidata)
    - [schema:genre](https://schema.org/genre)
- Material from which the instrument is made (wood, plant, tissue, metal, plastic etc.)
    - ``schema:material``
- major features of the instrument if not available from the classification.
    - e.g. fretted vs. non-fretted string instruments.
    - [schema:disambiguatingDescription](https://schema.org/disambiguatingDescription)
- Manufacturer of the instrument
    - ``schema:manufacturer``
- Name of artists or profession playing the instrument (Wikidata) 
    - ``schema:agent`` (range: schema:Person)
- Users of the instrument - identified players or performers with the instrument (Wikipedia)
   - ``schema:performer`` (domain: Event)

## Other sources for relationships
As the ontology would be used primarily in library contect (for the moment)  there are no relationships to  musical works or notation as the relationship would be saved in the opposite direction.
- links to descriptive documentation to help in metadata entry
See also the Wikipedia template for musical instruments: https://en.wikipedia.org/wiki/Wikipedia:WikiProject_Musical_Instruments/Templates

Add possibly more vocabularies:
- MARC [Status codes](http://id.loc.gov/vocabulary/mstatus) - Codes and term sources to indicate the status of a resource
- MARC [Relators](http://id.loc.gov/vocabulary/relators) - e.g. actor, artist, coductor, dancer, musician, singer, speaker, vocalist, voice actor 

***
> Personal comments to the current Seko
> - Differing from LCMPT - I would add the perfoming professions under a "solo" performer.
>     - johtaja (director), messupappi (priest), miimikko (mime), näyttelijä (actor), tanssija (dancer), viittoja (signer)
> - moniviestin - this would not fall under any category as it may mix all of them...
> - ääni (voice)  seems a bit strange as a broader concept for "instrument"...
>
> We might consider of having **three top concepts** for Seko: 
>  1. esittäjä  (performer) -- under this I would put: ensemble & solo
>  2. ääni (voice) - under this I would put human voice, animal voice, natural sound, unnatural sound
>  3. soitin (instrument)

