# person — 2026-12-02_144527

Persons of Sperlonga (sheet, persons found in the texts, artwork authors) -> E21 and timeline.

## Results

- Timeline [Person]: 4 persons mentioned; 0 linked to the sheet (config: 0, exact: 0, self: 0); 4 not in the sheet, with their id from the id registry; 0 with candidates to review
- Places [Person]: 9 places of the timeline with their E53 URI
- Texts [Person]: 4 persons
- Persons [Person]: 6 persons (1 from several sources; read artwork: 2, sheet: 1, text: 4)
- Person ids [Person]: 6 names in person_uris.yaml (used by other datasets)
- Enrichment [Person]: linked gnd: 4, wikidata: 4; 5 values filled
- Places [Person]: 5 birth / death places with their E53 URI
- RDF [Person] e21_persons.rdf: 241 triples
- RDF [Person] e21_timeline.rdf: 355 triples

## Files

- 3_rdf/Person/e21_persons.rdf
- 3_rdf/Person/e21_timeline.rdf

## To review

- 6 GND/Wikidata candidates: confirm them in /home/matteo/Repo/lynx_dataset/registries/person_authorities.yaml — 2_persons/Person/persons_authority_candidates.csv
- 2 values that differ from the GND/Wikidata (kept) — 2_persons/Person/persons_enriched_conflicts.csv

## Warnings

- 2 birth / death places not in the latest places run (Horti Galataea di Sartorio, Monaco di Baviera): they keep their own IRI; run  lynx run places person  again
