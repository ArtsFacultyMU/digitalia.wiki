Contact e-mail: digitalia@phil.muni.cz  

Updated: 19/09/2022 

Prepared by Josef Schwarz and Alžbeta Strakošová 

## Introduction  

Basic information is available on the database website in the [About](https://digilib.phil.muni.cz/en/about) section. 

## Technical implementation 

The general database model is described in a [separate document](https://github.com/ArtsFacultyMU/digitalia/wiki/Digitalia-MUNI-ARTS-%E2%80%93-basic-technical-documentation). 

Individual records in the DL FF MU are stored as Drupal Nodes and grouped by type into Content types. The database contains the following Content types: Serial, Volume, Issue, Article, Book series, Book, Chapter, Author, Author ID. 

Files (PDF documents, images, e-books, audio attachments) are stored as Media entities in the repository. Media entities are then attached to individual Nodes. 

URIs of individual objects: `https://digilib.phil.muni.cz/en/node/[id] `

## Indexing and searching 

Basic information about browsing and searching options can be found on the database pages in the [Help](https://digilib.phil.muni.cz/en/help) section. 

The platform includes indexes: 

* DK FF Content (indexes all records of type Serial, Volume, Issue, Article, Book series, Book and Chapter); 

* DK FF Media (indexes extracted texts from PDF); 

* DK FF Authors (indexes all records of Author and Author ID types). 

## Database content 

The content of the DL FF MU is described on the database pages in the [Help](https://digilib.phil.muni.cz/en/help) section. 

### Terms of use 

DL FF MU contains works of authorship made available mostly under the licences [Creative Commons Attribution-Share (CC BY-SA) ](https://creativecommons.org/licenses/by-sa/4.0/deed) and [Creative Commons Attribution-NonCommercial-NoDerivatives (CC BY-NC-ND)](https://creativecommons.org/licenses/by-nc-nd/4.0/deed), or under an unspecified license. Most of the documents are freely available and can be handled in accordance with their respective licenses. 

### Files included 

DL FF MU contains: 

* full text documents in PDF format; 

* covers of books and journal issues in PNG format; 

* full texts of documents in MOBI and EPUB formats; 

* audio attachments in ZIP format. 

### Metadata 

DL FF MU stores metadata in Drupal Fields. Individual record types have a defined list of corresponding Fields. When exporting metadata in the Dublin Core (DC) schema, these Fields are mapped to elements of the DC schema. 

The complete metadata schema of the DL FF MU is in a [separate file](https://github.com/ArtsFacultyMU/digitalia/wiki/List-of-metadata). 

Some of the fields contain values from controlled vocabularies (Vocabularies). List of Vocabularies in the database: 

* DK FF: Category 

* DK FF: Department 

* DK FF: Department MU 

* DK FF: Document types 

* DK FF: Domain 

* DK FF: Keywords 

* DK FF: Monography section 

* DK FF: PDF Origin 

* DK FF: Rights 

* DK FF: Rights access 

* DK FF: Section 

* DK FF: Serial section 

* DK FF: Status 

* DK FF: Subject keywords 

* DK FF: Subject PHNK 

* DK FF: Topic 

* DK FF: Language