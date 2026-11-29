# Search list: run in this order and log every one

Filters for the main databases: 2010 to 2026, English, title/abstract/keywords.
For every search record: database, search #, date run, exact string, records found, records exported, file name.

## Core string (Scopus, Web of Science, EBSCOhost, ProQuest)
Scopus:
TITLE-ABS-KEY(("border crossing" OR "land border" OR "border post*" OR "one-stop border" OR "cross-border travel*" OR "port* of entry") AND (travel* OR passenger* OR migrant* OR trader* OR "border official*" OR "immigration officer*" OR driver*) AND ("information need*" OR "information seeking" OR "information source*" OR preparedness OR "pre-departure" OR "pre-arrival" OR awareness OR "document* requirement*")) AND PUBYEAR > 2009 AND LANGUAGE(english)

Web of Science: TS=( same words ) AND PY=(2010-2026) AND LA=English
EBSCOhost / ProQuest: same three blocks joined with AND, abstract field. If it rejects long strings, run Part 1 (information need*, seeking, source*) and Part 2 (preparedness, pre-departure, pre-arrival, awareness, document* requirement*) separately and count the union once.

## Google Scholar via Publish or Perish
G1  "border crossing" "information needs" travellers
G2  "land border" travellers preparedness
G3  "cross-border travel" "information sources" travellers
G4  "one-stop border post" information travellers

## Simple searches (AJOL, DOAJ, Lens.org, publisher sites, RePEc/IDEAS, SSRN)
S1  one-stop border post information
S2  border crossing "information needs"
S3  cross-border travellers preparedness
S4  cross-border traders information

## Malaba-specific (supplementary; report separately)
M1  Malaba OR Busia "border post" travellers OR passengers
M2  Uganda Kenya border "e-visa" OR "immigration" travellers processing
