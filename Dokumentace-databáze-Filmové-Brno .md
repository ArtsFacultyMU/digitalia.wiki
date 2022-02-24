**Kontaktní email**: <digitalia@phil.muni.cz>

Aktualizováno: 23. 2. 2022

# Představení

Databáze Filmové Brno má za cíl zprostředkovat odborné i široké
veřejnosti informace o filmové kultuře v Brně v letech 1918­–1945.
Databáze vznikla v rámci projektu Lokální filmová historie: Brno a
kulturní dějiny filmu do r. 1945, podpořeného Grantovou agenturou České
republiky
([408/08/0959](https://starfos.tacr.cz/cs/project/GA408%2F08%2F0959)).

Databáze má dvě hlavní části. První část obsahuje informace o
jednotlivých kinech, jejich programu a informace o promítaných filmech v
Brně v letech 1918–1945. Druhá část se skládá z přepisů
polostrukturovaných rozhovorů s pamětníky – návštěvníky brněnských kin
před rokem 1945. Jednotlivé rozhovory jsou dále děleny na konkrétní
pasáže (citáty) podle utříděných kategorií. Databáze obsahuje obrazové
materiály, a to archivní fotografie kin a naskenované programy z novin.
Roku 2021 bylo rozhodnuto o přidělení licencí na základě
[návrhu](https://ucnmuni.sharepoint.com/:w:/r/teams/dariah-ffmu/_layouts/15/Doc.aspx?sourcedoc=%7B57BAC486-0640-4AFF-AB6C-74F53B2CD0E9%7D&file=Podklad%20pro%20rozhodnut%C3%AD%20o%20nastaven%C3%AD%20licenc%C3%AD%20pro%20datab%C3%A1zi%20Filmov%C3%A9%20Brno.docx&action=default&mobileredirect=true)
vypracovaného týmem Open Science na Masarykově univerzitě.

Zamýšlenou cílovou skupinou jsou primárně akademici a studenti fakulty a
další zaměstnanci, sekundárně pak studenti a akademici z jiných
univerzit i široká veřejnost.

Na kurátorském vývoji databáze se podíleli Pavel Skopal, Petr
Szczepanik, Lucie Česálková a Anna Batistová, technické aspekty databáze
zajišťoval Dušan Barok. V pozdější fázi převzala péči o databázi Terézia
Porubčanská a práci na sběru dat koordinoval Michal Večeřa.

V roce 2022 byla databáze Filmové Brno v rámci [projektu
LINDAT/CLARIAH-CZ](https://digitalia.phil.muni.cz/) převedena do
stávajícího systému Islandora. Filmové Brno se tím stalo součástí
fakultní infrastruktury [Digitalia MUNI
ARTS](https://digitalia.phil.muni.cz/).

# Technická implementace

Systém [Islandora](https://islandora.ca/) se skládá z několika
komponent:

-   Systém [Drupal](https://www.drupal.org/) slouží pro správu obsahu
    repozitáře, ukládání metadat a poskytuje přívětivé uživatelské
    rozhraní.

-   Samotné soubory jsou uloženy v systému
    [Fedora](https://duraspace.org/fedora/). Mezi služby Fedory patří i
    verzování a kontrola stability (fixity checking).

-   [Apache Solr](https://lucene.apache.org/solr/) slouží pro indexaci
    obsahu a vyhledávání v repozitáři.

-   Mikroslužby Islandory poskytují synchronizaci obsahu systémů Drupal
    a Fedora a integraci různých aplikací na zpracování obrázků, videí a
    textů.

Podrobnější [diagram
architektury](https://islandora.github.io/documentation/technical-documentation/diagram/)
systému Islandora je součástí jeho
[dokumentace](https://islandora.github.io/documentation/).

Jednotlivé záznamy ve faktografické databázi Filmové Brno jsou uloženy
jako Drupal Nodes a seskupeny podle typu do Content types. Faktografická
databáze obsahuje tyto Content types:

Cinema, Film, Organisation, Narrator, Number, Person, Programme, Quote

Kromě těchto typů jsou zahrnuty další pomocné typy, které slouží pro
lepší filtrování záznamů nebo ukládají informace o vztazích mezi
objekty: Cinema name, Cinema location, Licence holder reference
(company) a Licence holder reference (person). Tyto typy jsou pro
uživatele skryté (nedají se procházet ani vyhledávat).

Soubory (obrázky) jsou v repozitáři uložené jako Media entity typu
Simple image. Media jsou následně připojená k jednotlivým Nodes (jenom
typy Cinema a Programme).

Na zobrazování obrázků na stránkách kin a programů se využívá JavaScript
prohlížeč [PhotoSwipe](https://photoswipe.com/) (integrovaný pomocí
modulu Drupalu [PhotoSwipe](https://www.drupal.org/project/photoswipe)).

**Indexace a vyhledávání**

Obsah ve faktografické databázi Filmové Brno je možné procházet podle
jednotlivých typů – v záložce Database v hlavním menu jsou stránky
Cinema, Film, Number, Programme, Person a Organisation. V záložce Oral
histories jsou stránky Narrators a Quotes.

Na úvodní stránce má uživatel k dispozici mapu Brna, na které si může
filtrovat kina ve faktografické databázi podle roku jejich existencie.
Na mapě se kina zobrazí v lokalitě a s názvem, který měla v daném roce.

Pro indexaci a vyhledávání v repozitáři se využívá Apache Solr.

Platforma obsahuje 3 indexy:

-   Filmove Brno content – indexuje záznamy typů Cinema, Cinema name,
    Cinema location, Film, Organisation, Number a Person.

-   Filmove Brno programmes – samostatný index pro záznamy typu
    Programme.

-   Filmove Brno oral history – indexuje záznamy typů Narrator a Quote.

Globální plnotextové vyhledávání (v pravém horním roku) prohledává
položky indexu Filmové Brno content. Krom toho na stránkách jednotlivých
typů (v záložkách Database nebo Oral histories) může uživatel
plnotextově prohledávat všechny záznamy příslušného typu.

Všechna vyhledávací pole poskytují funkci autocomplete, tedy
našeptávače.

Na stránkách jednotlivých typů záznamů se dají aplikovat i filtry
specifické pro daný typ. Například stránka Film poskytuje filtr Year a
Country (rok a země výroby filmu).

Při vyhledávání jsou ignorovány znaky patřící do těchto kategorií
([Unicode Character
Categories](https://www.compart.com/en/unicode/category/)):

-   Punctuation, Connector Characters

-   Punctuation, Dash Characters

-   Punctuation, Close Characters

-   Punctuation, Final quote Characters

-   Punctuation, Initial quote Characters

-   Punctuation, Other Characters

-   Punctuation, Open Characters

**Servery, zálohování, integrita a autenticita**

Pro provoz systému se využívá infrastruktury pro provoz virtuálních
serverů na Masarykově univerzitě postavené na technologii VMware
umístěné na ÚVT MU. Operační systém je Ubuntu LTS (dle doporučení
Islandora Community).

Zálohování probíhá pravidelně na páskové zařízení postavené na systému
Bacula spravované na ÚVT MU.

V Drupalu se zaznamenávají změny v metadatech všech typů záznamů.
Uživatelé s rolí Content editor mohou verze objektů (tzv. Revisions)
zobrazit, porovnat, mazat, nebo navrátit obsah k předchozí verzi.

**Uživatelské role**

Obsah faktografické databáze je zpřístupněný i nepřihlášeným uživatelům.
Takový uživatel může prohlížet jednotlivé záznamy a soubory, aplikovat
filtry a využívat plnotextové vyhledávání.

Přihlášení uživatelé s rolí Content editor mají přístup k editačním
formulářům záznamů. Mohou také spravovat verze objektů (viz Servery,
zálohování, integrita a autenticita).

Obsah je přístupný také přes REST API. Podporované formáty pro metodu
GET jsou csv, json a jsonld.

URI jednotlivých objektů:
[https://cinematic-brno.phil.muni.cz/node/\[id](https://cinematic-brno.phil.muni.cz/node/%5bid)
záznamu\]

**Ochrana osobních údajů**

Pro sledování využívanosti stránek je nasazen nástroj
[Matomo](https://matomo.org/). Sbíraná data jsou uložena na lokálním
serveru.

# Obsah faktografické databáze

**Podmínky použití**

Filozofická fakulta MU licencuje autorská práva k databázi (vyjma
autorských děl jako přímých prvků databáze) pod licencí Creative Commons
Uveďte původ 4.0 Mezinárodní (CC BY 4.0). Dále licencuje zvláštní práva
pořizovatele databáze pod licencí [Creative Commons CC0 1.0 Univerzální
(CC0 1.0)](https://creativecommons.org/publicdomain/zero/1.0/deed.cs).
Upozorňujeme, že poskytovaná distribuce datové sady obsahuje osobní
údaje ve smyslu [zákona č. 101/2000 Sb., o zpracování osobních
údajů](https://www.zakonyprolidi.cz/cs/2019-110) a [nařízení EU č.
2016/679 (Obecné nařízení o ochraně osobních údajů, tzv.
GDPR)](http://eur-lex.europa.eu/legal-content/CS/TXT/HTML/?uri=CELEX:32016R0679&from=CS).
Příjemce této distribuce datové sady se stává správcem osobních údajů.
S ohledem na to musí plnit zákonné povinnosti, které mu z účinné právní
úpravy ochrany osobních údajů vyplývají. Jde zejména o povinnost
zpracovávat osobní údaje k účelům, které jsou v souladu se zákonem,
vhodným způsobem a po dobu nezbytnou k dosažení těchto účelů, a to na
základě zákonného právního titulu. Pokud takovým účelem sekundární
uživatel databáze nedisponuje, není možné tuto část databáze dále
zpracovávat.

**Obsažené soubory**

Faktografická databáze Filmové Brno obsahuje obrázky kin a skeny
programů ve formátu JPEG. Tyto obrázky se dají prohlížet na stránkách
jednotlivých kin a programů pomocí prohlížeče PhotoSwipe.

**Metadata**

Faktografická databáze Filmové Brno ukládá metadata v Drupal Fields.
Jednotlivé typy záznamů mají nadefinovaný seznam příslušných Fields. Při
exportu metadat v schématu DC se tyto Fields namapují na prvky schématu
DC.

Kompletní metadatové schéma faktografické databáze Filmové Brno.

Některé z polí obsahují hodnoty z řízených slovníků (Vocabularies).
Seznam Vocabularies ve faktografické databázi:

-   Audience

-   Country

-   Date of birth

-   District

-   Education

-   Family

-   Film category

-   Gender

-   Language

-   Nationality

-   Organisation type

-   Profession

-   Quote category

-   Social class

-   Source