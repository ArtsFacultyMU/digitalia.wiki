Kontaktní email: [digitalia@phil.muni.cz](mailto:digitalia@phil.muni.cz) 

Aktualizováno: 25. 1. 2022

## Představení 

Databáze Filmové Brno má za cíl zprostředkovat odborné i široké veřejnosti informace o filmové kultuře v Brně v letech 1918-1945. Databáze vznikla v rámci projektu Lokální filmová historie: Brno a kulturní dějiny filmu do r. 1945, podpořeného Grantovou agenturou České republiky ([408/08/0959](https://starfos.tacr.cz/cs/project/GA408%2F08%2F0959)). 

Databáze má dvě hlavní části. Databáze obsahuje informace o jednotlivých kinech, jejich programu a informace o promítaných filmech v Brně v letech 1918–1945. Druhá část se skládá z přepisů polostrukturovaných rozhovorů s pamětníky – návštěvníky brněnských kin před rokem 1945. Jednotlivé rozhovory jsou dále děleny na konkrétní citáty podle utříděných kategorií. Databáze obsahuje obrazové materiály, a to archivní fotografie kin a naskenované programy z novin. Roku 2021 bylo rozhodnuto o přidělení licencí na základě [návrhu](https://ucnmuni.sharepoint.com/:w:/r/teams/dariah-ffmu/_layouts/15/Doc.aspx?sourcedoc=%7B57BAC486-0640-4AFF-AB6C-74F53B2CD0E9%7D&file=Podklad%20pro%20rozhodnut%C3%AD%20o%20nastaven%C3%AD%20licenc%C3%AD%20pro%20datab%C3%A1zi%20Filmov%C3%A9%20Brno.docx&action=default&mobileredirect=true) vypracovaného Open Science týmem 

Zamýšlenou cílovou skupinou jsou primárně akademici a studenti fakulty a další zaměstnanci, sekundárně pak studenti a akademici z jiných univerzit i široká veřejnosti. 

Na kurátorském vývoji databáze se podíleli Pavel Skopal, Petr Szczepanik, Lucie Česálková a Anna Batistová, technické aspekty databáze zajišťoval Dušan Barok. V pozdější fázi převzala péči o databázi Terézia Porubčanská a práci na sběru dat koordinoval Michal Večeřa. 

V roce 2022 byla Digitální knihovna Filozofické fakulty Masarykovy univerzity v rámci [projektu LINDAT/CLARIAH-CZ](https://lindat.mff.cuni.cz/) převedena do stávajícího systému Islandora. 

## Technická implementace 

Systém [Islandora](https://islandora.ca/) se skládá z několika komponent: 

- Systém [Drupal](https://www.drupal.org/) slouží pro správu obsahu repozitáře, ukládání metadat a poskytuje bohaté uživatelské rozhraní. 
- Samotné soubory jsou uložené v systému [Fedora](https://duraspace.org/fedora/). Mezi služby Fedory patří i  verzování a fixity checking. 
- [Apache Solr](https://lucene.apache.org/solr/) slouží pro indexaci obsahu a vyhledávání v repozitáři. 
- Mikroslužby Islandory poskytují synchronizaci obsahu systémů Drupal a Fedora a integraci různých aplikací na zpracování obrázků, videí a textů. 

Podrobnější [diagram architektury](https://islandora.github.io/documentation/technical-documentation/diagram/) systému Islandora je součástí jeho [dokumentace](https://islandora.github.io/documentation/). 

Jednotlivé záznamy v @ jsou uložené jako Drupal Nodes a seskupené podle typu do Content types. @ obsahuje Content types:  

Cinema, Film, Organisation, Narrator, Number, Person, Programme, Quote 

Kromě těchto typů jsou v @ zahrnuty další pomocné typy, které slouží pro lepší filtrování záznamů nebo ukládají informace o vztazích mezi objekty: Cinema name, Cinema location, Licence holder reference (company) a Licence holder reference (person). Tyto typy jsou pro uživatele skryté (nedají se procházet ani vyhledávat). 

Soubory (obrázky) jsou v repozitáři uložené jako Media entity typu Simple image. Media jsou následně připojená k jednotlivým Nodes (jenom typy Cinema a Programme). 

Na zobrazování obrázků na stránkách kin a programů se využívá JavaScript prohlížeč [PhotoSwipe](https://photoswipe.com/) (integrovaný pomocí Drupal modulu [PhotoSwipe](https://www.drupal.org/project/photoswipe)). 

## Indexace a vyhledávání 

Obsah v @ je možné procházet podle jednotlivých typů – v záložce Database v hlavním menu jsou stránky Cinema, Film, Number, Programme, Person a Organisation. V záložce Oral histories jsou stránky Narrators a Quotes. 

Na úvodní stránce má uživatel k dispozici mapu Brna, na které si může filtrovat kina v @ podle roku jejich existencie. Na mapě se kina zobrazí v lokalitě a s názvem, který měla v daném roce. 

Pro indexaci a vyhledávání v repozitáři se využívá Apache Solr. 

V @ jsou vytvořené 3 indexy: 

- Filmove Brno content – indexuje záznamy typov Cinema, Cinema name, Cinema location, Film, Organisation, Number a Person. 
- Filmove Brno programmes – samostatný index pre záznamy typu Programme. 
- Filmove Brno oral history – indexuje záznamy typov Narrator a Quote. 

Globální fulltextové vyhledávání (v pravém horním roku) prohledává položky indexu Filmové Brno content. Krom toho na stránkách jednolitých typů (v záložkách Database nebo Oral histories) může uživatel fulltextově prohledávat všechny záznamy příslušného typu.  

Všechna vyhledávací pole v @ poskytují funkci autocomplete, tedy našeptávače.  

Na stránkách jednotlivých typů záznamů se dají aplikovat i filtry specifické pro daný typ. Například stránka Film poskytuje filtr Year a Country (rok a země vydání filmu).  

Při vyhledávání jsou ignorovány znaky patřící do těchto kategorií (Unicode Character Categories): 

- Punctuation, Connector Characters 
- Punctuation, Dash Characters 
- Punctuation, Close Characters 
- Punctuation, Final quote Characters 
- Punctuation, Initial quote Characters 
- Punctuation, Other Characters 
- Punctuation, Open Characters 

## Servery, zálohování, integrita a autenticita 

Pro provoz systému se využívá infrastruktury pro provoz virtuálních serverů na Masarykově univerzitě postavené na technologii VMware umístěné na ÚVT MU. Operační systém je Ubuntu LTS (dle doporučení Islandora Community). 

Zálohování probíhá pravidelně na páskové zařízení postavené na systému Bacula spravované na ÚVT MU. 

V Drupalu se zaznamenávají změny v metadatech všech typů záznamů. Uživatelé s rolí Content editor mohou verze objektů (tzv. Revisions) zobrazit, porovnat, mazat, anebo navrátit obsah k předchozí verzi. 

## Uživatelské role 

Obsah @ je zpřístupněný i nepřihlášeným uživatelům. Takovýto uživatel může 'prohlížet'  jednotlivé záznamy a soubory, aplikovat filtry a využívat fulltextové vyhledávání.   

Přihlášení uživatelé s rolí Content editor mají přístup k editačním formulářům záznamů. Mohou také spravovat verze objektů (viz Servery, zálohovaní, integrita a autenticita). 

Obsah repozitáře je přístupný přes REST API. Podporované formáty pro metodu GET jsou csv, json a jsonld. 

URI jednotlivých objektů: `https://cinematic-brno.phil.muni.cz/node/[id záznamu]`

## Ochrana osobních údajů 

Pro sledování využívanosti stránek je nasazen nástroj [Matomo](https://matomo.org/). Sbíraná data jsou uložena na lokálním serveru. 

## Obsah digitální knihovny 

### Podmínky použití 

Distribuce datové sady neobsahuje autorská díla. Součástí poskytované distribuce datové sady nejsou autorská díla ve smyslu [§ 2 zákona č. 121/2000 Sb., o právu autorském, o právech souvisejících s právem autorským a o změně některých zákonů (autorský zákon)](https://www.zakonyprolidi.cz/cs/2000-121#p2). Autorské právo tak nikterak nebrání libovolnému opětovnému užití obsahu poskytované distribuce datové sady.  

### Obsažené soubory 

Knihovna obsahuje obrázky kin a skeny programů ve formátu JPEG. Tyto obrázky se dají prohlížet na stránkách jednotlivých kin a programů pomocí prohlížeče PhotoSwipe.  

### Postup digitalizace 

### Metadata 

@ ukládá metadata v Drupal Fieds. Jednotlivé typy záznamů v @ mají nadefinovaný seznam příslušných Fields. 

Metadatové schéma: 

Některé z polí obsahují hodnoty z řízených slovníků (Vocabularies). Seznam Vocabularies v @: 

- Audience 
- Country 
- Date of birth 
- District 
- Education 
- Family 
- Film category 
- Gender 
- Language 
- Nationality 
- Organisation type 
- Person 
- Profession 
- Quote category 
- Social class 