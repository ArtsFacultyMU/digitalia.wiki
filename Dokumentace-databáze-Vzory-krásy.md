Kontaktní email: <digitalia@phil.muni.cz>

Aktualizováno: 23. 9. 2022

Zpracovali Josef Schwarz a Jan Adler

# Představení  

Základní informace o platformě Vzory krásy (VK) jsou dostupné na stránkách databáze v sekci [O projektu](http://www.beauty-patterns.org/cs/about). 

# Technická implementace 

Obecný model databáze je popsán v [samostatném dokumentu](https://github.com/ArtsFacultyMU/digitalia/wiki/Digitalia-MUNI-ARTS-%E2%80%93-z%C3%A1kladn%C3%AD-technick%C3%A1-dokumentace). 

Jednotlivé záznamy jsou ve VK uloženy jako Drupal Nodes a seskupeny podle typu do Content types. Databáze obsahuje tyto Content type: Tkanina. 

Soubory (obrázky ve formátech JPG, PNG, PSD a TIF) jsou v repozitáři uložené jako Media entity. Media jsou následně připojená k jednotlivým Nodes. 

URI jednotlivých objektů:  [https://www.beauty-patterns.org/cs/node/[id](https://beauty-patterns.org/cs/node/%5bid)] 

**Indexace a vyhledávání**

Základní informace o možnostech prohlížení a vyhledávání se nacházejí na stránkách databáze v sekci [Nápověda](http://www.beauty-patterns.org/cs/help). 

Platforma obsahuje indexy: 

Fabric index (indexuje všechny záznamy typu Tkanina). 

# Obsah databáze 

Obsah VK je popsán na stránkách databáze v sekci [Nápověda](http://www.beauty-patterns.org/cs/help). 

**Podmínky použití**

Platforma Vzory krásy obsahuje díla zpřístupněná pod licencí [Creative Commons Uveďte původ 4.0 Mezinárodní (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.cs). Všechny dokumenty jsou volně přístupné a je možné s nimi nakládat v souladu s danou licencí. 

**Metadata**

VK ukládá metadata v Drupal Fields. Jednotlivé typy záznamů mají nadefinovaný seznam příslušných Fields. Při exportu metadat v schématu Dublin Core (DC) se tyto Fields namapují na prvky schématu DC. 

Kompletní metadatové schéma VK  se nachází v [samostatném souboru](https://github.com/ArtsFacultyMU/digitalia/wiki/Vzory-krásy---seznam-metadat). 

Některé z polí obsahují hodnoty z řízených slovníků (Vocabularies). Seznam Vocabularies v databázi: 

- Barva základu 

- Licence 

- Motivy dekoru 

- Rostlinné motivy 

- Stylové období 

- Technika základu 

- Typ dekoru 

- Typ osnovy 

- Typ předmětu 

- Typ textilie 

- Země původu