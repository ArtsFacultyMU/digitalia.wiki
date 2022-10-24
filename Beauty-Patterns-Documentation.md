Contact email: digitalia@phil.muni.cz  

Updated: 23 Sep 2022 

Prepared by Josef Schwarz and Jan Adler 

# Introducing  

Basic information about the Beauty Patterns (BP) platform is available on the database website in the [About section](http://www.beauty-patterns.org/en/about). 

# Technical implementation 

The general database model is described in a [separate document](https://github.com/ArtsFacultyMU/digitalia/wiki/Digitalia-MUNI-ARTS-%E2%80%93-z%C3%A1kladn%C3%AD-technick%C3%A1-dokumentace). 

Individual records in BP are stored as Drupal Nodes and grouped by type into Content Types. The database contains the following Content type: Tkanina 

Files (images in JPG, PNG, PSD and TIF formats) are stored as Media entities in the repository. Media entities are subsequently attached to individual Nodes. 

URIs of the individual objects: https://www.beauty-patterns.org/en/node/[id] 

**Indexing and searching**

Basic information about browsing and searching options can be found in the [Help section](http://www.beauty-patterns.org/en/help) of the database website. 

The platform contains indexes: 

Fabric index (indexes all records of type Tkanina). 

# Database contents 

The content of the BP is described on the database pages in the [Help section](http://www.beauty-patterns.org/en/help). 

**Terms of use**

The Beauty Patterns platform contains works made available under a [Creative Commons Attribution 4.0 International (CC BY 4.0) license](https://creativecommons.org/licenses/by/4.0/deed). All documents are freely available and may be used in accordance with the license. 

**Metadata**

BP stores metadata in Drupal Fields. Each record type has a defined list of corresponding Fields. When exporting metadata in the Dublin Core (DC) schema, these Fields are mapped to DC schema elements. 

The complete BP metadata schema is in a [separate file](https://github.com/ArtsFacultyMU/digitalia/wiki/Beauty-Patterns---list-of-metadata). 

Some of the fields contain values from controlled vocabularies (Vocabularies). List of Vocabularies in the database: 

- Base colour 

- Rights 

- Pattern subject 

- Floral patterns 

- Style period 

- Base technique 

- Pattern type 

- Warp type  

- Object type 

- Textile type 

- Cultural context