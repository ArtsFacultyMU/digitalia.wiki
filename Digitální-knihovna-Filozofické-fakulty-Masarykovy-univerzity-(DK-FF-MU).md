Kontaktní email: digitalia@phil.muni.cz  

Aktualizováno: 19. 9. 2022 

Zpracovali Josef Schwarz a Alžbeta Strakošová 

## Představení  

Základní informace jsou dostupné na stránkách databáze v sekci [O projektu](https://digilib.phil.muni.cz/cs/about). 

## Technická implementace 

Obecný model databáze je popsán v [samostatném dokumentu](https://github.com/ArtsFacultyMU/digitalia/wiki/Digitalia-MUNI-ARTS-%E2%80%93-z%C3%A1kladn%C3%AD-technick%C3%A1-dokumentace). 

Jednotlivé záznamy ve DK FF MU jsou uloženy jako Drupal Nodes a seskupeny podle typu do Content types. Databáze obsahuje tyto Content types: Seriál, Ročník, Číslo, Článek, Knižní série, Kniha, Kapitola, Autor, Autor ID. 

Soubory (dokumenty PDF, obrázky, e-knihy, audio přílohy) jsou v repozitáři uložené jako Media entity. Media jsou následně připojená k jednotlivým Nodes. 

URI jednotlivých objektů:  `https://digilib.phil.muni.cz/cs/node/[id]`

## Indexace a vyhledávání 

Základní informace o možnostech prohlížení a vyhledávání se nacházejí na stránkách databáze v sekci [Nápověda](https://digilib.phil.muni.cz/cs/help). 

Platforma obsahuje indexy: 

* DK FF Content (indexuje všechny záznamy typů Serial, Volume, Issue, Article, Book series, Book a Chapter); 

* DK FF Media (indexuje extrahované texty z PDF); 

* DK FF Authors (indexuje všechny záznamy typů Author a Author ID). 

## Obsah databáze 

Obsah DK FF MU je popsán na stránkách databáze v sekci [Nápověda](https://digilib.phil.muni.cz/cs/help). 

### Podmínky použití 

DK FF MU obsahuje autorská díla zpřístupněná nejčastěji pod licencemi [Creative Commons Uveďte původ-Zachovejte licenci ](https://creativecommons.org/licenses/by-sa/4.0/deed.cs)[(CC BY-SA](https://creativecommons.org/licenses/by-sa/4.0/deed.cs)[)](https://creativecommons.org/licenses/by-sa/4.0/deed.cs) a [Creative Commons Uveďte původ-Neužívejte komerčně-Nezpracovávejte (CC BY-NC-ND)](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.cs), popř. pod licencí neurčenou. Většina dokumentů je volně přístupná a je možné s nimi nákladat v souladu s danými licencemi. 

### Obsažené soubory 

DK FF MU obsahuje: 

* plné texty dokumentů ve formátu PDF; 

* obálky knih a čísel časopisů ve formátu PNG; 

* plné texty dokumentů ve formátech MOBI a EPUB; 

* audio přílohy ve formátu ZIP. 

### Metadata 

DK FF MU ukládá metadata v Drupal Fields. Jednotlivé typy záznamů mají nadefinovaný seznam příslušných Fields. Při exportu metadat v schématu Dublin Core (DC) se tyto Fields namapují na prvky schématu DC. 

Kompletní metadatové schéma DK FF MU se nachází v [samostatném souboru](https://github.com/ArtsFacultyMU/digitalia/wiki/List-of-metadata). 

Některé z polí obsahují hodnoty z řízených slovníků (Vocabularies). Seznam Vocabularies v databázi: 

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