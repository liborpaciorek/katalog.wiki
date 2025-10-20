### **Nástroj pro evidenci a správu sbírek (muzea, galerie, soukromí sběratelé)**

#### **Proč je tento nástroj potřeba?**

V Česku existuje **stovky malých muzeí, galerií, antikvariátů a soukromých sběratelů**, kteří potřebují **evidovat, spravovat a digitalizovat své sbírky**. Dosud však chybí **lokalizovaný, jednoduchý a cenově dostupný nástroj**, který by byl přizpůsobený českým podmínkám a legislativě (např. evidence kulturních památek, pojištění sbírek, nebo generování katalogů pro výstavy).

**Stávající řešení:**

-   **Excel/Google Sheets:** Neprofesionální, špatně škálovatelné, bez možnosti generování katalogů nebo sdílení.
-   **Adobe Portfolio:** Příliš obecné, drahé, bez funkcí pro evidenci a správu sbírek.
-   **Specializované muzejní systémy (např. MuseumPlus, PastPerfect):** Příliš drahé a komplexní pro malé sběratele nebo regionální muzea.

* * * * *

### **Klíčové funkce nástroje**

#### **1\. Evidence sbírek**

-   **Základní údaje o předmětech:**
    -   Název, popis, autor, rok vzniku, materiál, rozměry, stav.
    -   Fotografie (možnost nahrání více snímků, 3D modelů).
    -   Kategorie (např. malby, sochy, knihy, mince, nábytek).
    -   Umístění (např. "Sklad A", "Výstava -- Sál 1").
-   **Historie předmětu:**
    -   Evidence původu (provenience), předchozích majitelů, restaurátorských zásahů.
    -   Poznámky o výstavách, kde byl předmět prezentován.
-   **Hodnota a pojištění:**
    -   Odhadní cena, pojišťovací údaje, datum posledního ocenení.

#### **2\. Digitalizace a katalogizace**

-   **Generování katalogů:**
    -   Automatické vytváření **PDF katalogů** nebo **webových galerií** pro výstavy, aukce, nebo prezentaci na webu.
    -   Možnost filtrování podle kategorií, autorů, nebo období.
-   **QR kódy pro exponáty:**
    -   Vygenerování QR kódů, které návštěvníci naskenují a zobrazí se jim detailní informace o předmětu (např. na mobilu).
-   **Export dat:**
    -   Možnost exportu do Excelu, CSV, nebo formátů pro tisk (např. pro aukční katalogy).

#### **3\. Správa a sdílení**

-   **Přístupové úrovně:**
    -   Rozdílná práva pro správce, kurátory, nebo externí experty (např. restaurátory).
-   **Sdílení s pojišťovnami:**
    -   Možnost vygenerovat **souhrnné zprávy** pro pojištění sbírek (např. seznam předmětů s fotografiemi a odhadní cenou).
-   **Backup a synchronizace:**
    -   Automatické zálohování dat do cloudu (např. Google Drive, Dropbox) nebo na vlastní server.

#### **4\. Podpora pro výstavy a aukce**

-   **Plánování výstav:**
    -   Kalendář výstav, evidence zapůjčených předmětů, správu rezervací.
-   **Podpora pro aukce:**
    -   Evidence nabídek, generování aukčních katalogů, sledování prodeje.
-   **Statistiky a analýzy:**
    -   Přehled nejnavštěvovanějších exponátů, historický vývoj hodnoty sbírky.

* * * * *

### **Technické požadavky**

-   **Frontend:**
    -   **React.js** nebo **Vue.js** pro responsivní webové rozhraní.
    -   **Mobilní aplikace** (např. v React Native) pro správu sbírek na cestách.
-   **Backend:**
    -   **Node.js** nebo **Python (Django/Flask)** pro logiku aplikace.
    -   **Databáze:** PostgreSQL nebo Firebase (pro jednoduchost).
-   **Ukládání souborů:**
    -   **Cloudové úložiště** (např. AWS S3, Google Cloud Storage) pro fotografie a dokumenty.
-   **Integrace:**
    -   **API pro platební brány** (např. GoPay pro prodej vstupenek nebo exponátů).
    -   **API pro generování QR kódů** a PDF katalogů.

* * * * *

### **Cílová skupina**

Typ uživatele

Příklady

Potřeby

**Malá muzea**

Regionální muzea, památníky, expozice

Evidence sbírek, generování katalogů, správa výstav

**Galerie**

Soukromé galerie, výstavní síně

Digitalizace děl, správa autorů, prodej uměleckých předmětů

**Antikvariáty**

Obchody se starými knihami, nábytkem, nebo uměním

Evidence zásob, generování aukčních katalogů, správa prodeje

**Soukromí sběratelé**

Sběratelé mincí, známek, uměleckých děl, nebo historických předmětů

Digitalizace sbírky, evidence hodnoty, pojištění, sdílení s odborníky

**Restaurátoři**

Odborníci na opravy uměleckých děl nebo historických předmětů

Evidence restaurátorských zásahů, historie předmětů

* * * * *

### **Monetizace**

Model

Cena

Popis

**Předplatné**

199--499 Kč/měsíc

Základní funkce + cloudové úložiště (např. 5 GB).

**Jednorázový poplatek**

2 999--4 999 Kč

Trvalá licence pro offline použití (např. pro soukromé sběratele).

**Premium funkce**

+99--299 Kč/měsíc

Rozšířené funkce (např. generování QR kódů, aukční moduly).

**B2B řešení**

Individuální nabídka

Pro muzea a galerie (např. integrace s pokladními systémy).

* * * * *

### **Konkurence a diferenciace**

Konkurence

Nevýhody

Jak se odlišit?

**Excel/Google Sheets**

Neprofesionální, špatně škálovatelné, bez automatizace

Nabídnout **specializovaný nástroj** s generováním katalogů a QR kódů.

**Adobe Portfolio**

Drahé, bez funkcí pro evidenci a správu sbírek

Zaměřit se na **evidenci, historii předmětů a pojištění**.

**MuseumPlus**

Příliš drahé a komplexní pro malé sběratele

Nabídnout **cenově dostupné řešení** pro malá muzea a soukromníky.

**PastPerfect**

Komplexní, určené pro velké instituce

**Jednoduché UI**, lokalizace pro český trh, integrace s českými systémy.

* * * * *

### **Náročnost vývoje**

-   **Časový odhad:** 1--2 roky (1 člověk, full-time).
-   **Fáze projektu:**
    1.  **MVP (3--6 měsíců):**
        -   Základní evidence sbírek + nahrávání fotografií.
        -   Generování PDF katalogů.
    2.  **Rozšíření (6--12 měsíců):**
        -   Mobilní aplikace, QR kódy, integrace s platebními branami.
        -   Pokročilé funkce pro aukce a výstavy.
    3.  **Optimalizace (6 měsíců):**
        -   Zlepšení UI/UX, automatické zálohování, podpora pro větší sbírky.

* * * * *

### **Jak oslovit zákazníky?**

-   **Partneři:**
    -   Spolupráce s **Asociací muzeí a galerií ČR**, **antikvariáty**, nebo **pojišťovnami** (např. pro slevy na pojištění sbírek).
-   **Marketing:**
    -   **Blog a návody** (např. "Jak digitalizovat sbírku za 5 kroků").
    -   **Ukázkové webináře** pro muzea a galerie.
    -   **Slevy pro neziskové organizace** (např. muzea).
-   **Pilotní projekty:**
    -   Nabídnout **zdarma testovací období** pro vybraná muzea nebo galerie výměnou za reference.

* * * * *

### **Závěr**

Tento projekt má **velký potenciál**, protože **na českém trhu chybí specializovaný, jednoduchý a cenově dostupný nástroj** pro správu sbírek. Díky **nízké konkurenci** a **jasné cílové skupině** (malá muzea, galerie, sběratelé) by mohl rychle získat uživatele. Klíčem k úspěchu je **lokalizace, jednoduchost a cenová dostupnost**.