Contact email: digitalia@phil.muni.cz  

Updated: 13 Jun 2024

Prepared by Illyria Brejchová

# Introduction

Basic information about the [Herbaria manuscripta](https://herbaria.phil.muni.cz/) platform is available on the database website in the [About section](https://herbaria.phil.muni.cz/en/about). 

# Technical Implementation 

Herbaria manuscripta is realised using [Islandora Open-Source Digital Asset Management](https://www.islandora.ca/) and is part of the Digitalia MUNI ARTS infrastructure. It's basic technical documentation can be found in a [separate document](https://github.com/ArtsFacultyMU/digitalia/wiki/Digitalia-MUNI-ARTS-%E2%80%93-basic-technical-documentation). 

Individual records are stored as Drupal Nodes and grouped by type into Content Types. URIs of the individual objects: https://www.herbaria.phil.muni.cz/en/node/[id] and taxonomy terms: https://herbaria-devel.phil.muni.cz/en/taxonomy/term/[id].

[GitHub repository for configuration files](https://github.com/ArtsFacultyMU/digitalia-config-herbaria.phil.muni.cz)

[GitHub repository for platform-specific modifications](https://github.com/ArtsFacultyMU/digitalia-theme-herbaria.phil.muni.cz) to the [Digitalia theme](https://github.com/ArtsFacultyMU/digitalia-general-theme-muni_style)

# Database Contents 

An overview of the content of Herbaria can be found in the [Help section](http://www.beauty-patterns.org/en/help). 

**Metadata**

Herbaria stores metadata in Drupal Fields. Each record type has a defined list of corresponding Fields. When exporting metadata in the Dublin Core (DC) schema, these Fields are mapped to DC schema elements. 

|Content type|Label|Machine name|Field type|Note|
|---|---|---|---|---|
|Manuscript|Bibliography|field_reference|Entity reference||
||Dating|field_dating|Text (plain)||
||Dating Interval|field_dating_interval|Entity reference||
||Institution|field_institution|Entity reference||
||Known as|field_known_as|Text (plain)|common name of manuscript|
||Link|field_link|Link|link to digitalization|
||Note|field_note|Text (formatted, long)||
||Private note|field_private_note|Text (plain, long)||
||Provenance|field_provenance|Text (plain)||
||Scribe|field_scribe|Text (plain)||
|Institution|City|field_city|Entity reference||
||Country|field_country|Entity reference||
||Link|field_link|Link||
||Mother institution|field_member_of|Entity reference|for linking subinstitutions to mother institutions|
||Model|field_model|Entity reference||
|Text in Manuscript|Bibliography|field_reference|Entity reference||
||Explicit|field_explicit|Text (plain, long)||
||Foliation|field_foliation|Text (plain)||
||Incipit|field_incipit|Text (plain, long)||
||Language|field_text_language|Entity reference||
||Manuscript|field_manuscript|Entity reference||
||Note|field_note|Text (formatted, long)||
||Private note|field_private_note|Text (plain, long)||
||Type|field_type|Entity reference||
||Unified Title|field_work|Entity reference||
|Herbal entry|Effects|field_effects|Entity reference||
||Foliation|field_foliation|Text (plain)||
||Herbal|field_herbal|Entity reference||
||Modern identifications of the medicament|field_botanical_identification|Data Field||
||Note|field_note|Text (formatted, long)||
||Private note|field_private_note|Text (plain, long)||
||Order of entry|field_order_of_entry|Number (integer)||
||Transliteration of herbal entry|field_work|Text (formatted, long)||
||Unified medieval name|field_medieval_identification|Data Field||
|Unified Medieval Name of Medicament|Czech name identification|field_czech_name_identification|Data Field||
||German name identification|field_german_name_identification|Data Field||
||Latin name identification|field_latin_name_identification|Data Field||
||Note|field_note|Text (formatted, long)||
||Private note|field_private_note|Text (plain, long)||
|User|Link|field_link|Link||
||Expertise|field_expertise.|Text (plain)||
||User|field_user|Entity reference|Link to user account|
|Bibliographic citation|Citation|field_citation|Text (formatted, long)||

| Taxonomy term                       | Label                | Machine name             | Field type             | Note                  |
| ----------------------------------- | -------------------- | ------------------------ | ---------------------- | --------------------- |
| Certainty Scale                     |                      |                          |                        |                       |
| City                                | Authority Link       | field_authority_link     | Authority Link.        |                       |
| Country                             | Authority Sources    | field_authority_link     | Authority Link         |                       |
| Czech name                          | Bibliography         | field_reference          | Entity reference       |                       |
| Datation                            |                      |                          |                        |                       |
| Effects                             |                      |                          |                        |                       |
| Genre                               | Authority Sources    | field_authority_link     | Authority Link         |                       |
| German name                         | Bibliography         | field_reference          | Entity reference       |                       |
| Herbal entry type                   |                      |                          |                        |                       |
| Language                            | Authority Sources    | field_authority_link     | Authority Link         | of text in manuscript |
| Latin Name                          | Bibliography         | field_reference          | Entity reference       |                       |
| Modern identification of medicament | Bibliography         | field_reference          | Entity reference       |                       |
|                                     | Type                 | field_herbal_entry_type  | Entity reference       |                       |
|                                     | Links                | field_authority_link     | Authority Link         |                       |
|                                     | Effects              | field_effects            | Entity reference       |                       |
| Unified Title of Text               | Bibliography         | field_reference          | Entity reference       |                       |
|                                     | Note on bibliography | field_note_on_references | Text (formatted, long) |                       |

The Data Field field groups four fields:

- Reference to identified entity (Entity Reference)
- Certainty of identification (Entity Reference)
- User that identified the entity (Entity Reference)
- Note (Text (plain, long))

## Exporting data

**CSV**

[https://herbaria.phil.muni.cz/en/export/herbals.csv](https://herbaria.phil.muni.cz/en/export/herbals.csv)

[https://herbaria.phil.muni.cz/en/export/titles.csv](https://herbaria.phil.muni.cz/en/export/titles.csv)

[https://herbaria.phil.muni.cz/en/export/herbal_entries.csv](https://herbaria.phil.muni.cz/en/export/herbal_entries.csv)

[https://herbaria.phil.muni.cz/en/export/medicaments-modern.csv](https://herbaria.phil.muni.cz/en/export/medicaments-modern.csv)

[https://herbaria.phil.muni.cz/export/medieval-medicaments.csv](https://herbaria.phil.muni.cz/export/medieval-medicaments.csv)

**Dublin Core OAI-PMH**

OAI-PMH is the main way in which data from Herbaria manuscripta is contributed to aggregating platforms, such as [LINDAT/CLARIAH-CZ](https://lindat.mff.cuni.cz/). Since the data in Herbaria manuscripta is highly specialized and not all of it would make sense outside of this platform's context, only the central content type of the platform - that is the texts within manuscripts (the copies of herbals) - is shared via OAI-PMH. However, metadata from related content types (manuscripts, herbal entries) are also reflected in the Dublin Core records.

Endpoint: [https://herbaria.phil.muni.cz/oai/request?verb=ListRecords&metadataPrefix=oai_dc](https://herbaria.phil.muni.cz/oai/request?verb=ListRecords&metadataPrefix=oai_dc)

The mapping is realized using the Metatag module and tokens, the available Drupal tokens have been expanded by the [Digitalia Token module](https://github.com/ArtsFacultyMU/digitalia-module-digitalia_muni_token)

| Dublin Core Element  | Herbaria manuscripta field relative to 'Text in Manuscript' |
| -------------------- | ----------------------------------------------------------- |
| title                | [node:field_work] ([node:field_manuscript])                 |
| subject              | medieval medicine, herbs, [digitalia_muni:field_herbal:herbal_entry:title] |
| description          | This text is part of the manuscript [digitalia_muni:field_manuscript:manuscript:title], [node:field_foliation]. It starts with the incipit: "[node:field_incipit]" and ends with the explicit: "[node:field_explicit]". [node:field_note] |
| publisher            |        |
| date                 | [digitalia_muni:field_manuscript:manuscript:field_dating_interval] |
| type                 | [node:field_type] |
| format               | text
| language             | [node:text_language]                                        |
| identifier           | [node:url:absolute]                                         |
| relation             | [digitalia_muni:field_manuscript:manuscript:field_link:uri] |
| rights               |       |
| coverage             | Central Europe, Middle Ages                                 |

REST API - TO DO

## Indexing and searching

Basic information about browsing and searching options can be found in the [Help section](http://www.herbaria.phil.muni.cz/en/help) of the database website. 

The index for full text search on the platform contains the pages of all content types.

## Terms of use

TO DO