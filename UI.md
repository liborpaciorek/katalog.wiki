Návrh UI pro **nástroj pro evidenci a správu sbírek** by měl být **intuitivní, čistý a přizpůsobený potřebám uživatelů** (muzea, galerie, sběratelé). Zde je podrobný koncept, který kombinuje **jednoduchost** s **profesionálním vzhledem** a respektuje české uživatele.

* * * * *

**1\. Základní principy UI**
----------------------------

### **Cíle návrhu:**

-   **Minimalismus:** Žádné zbytečné prvky, vše na jedno kliknutí.
-   **Lokalizace:** Čistá čeština, terminologie z muzejnictví (např. "exponát", "provenience").
-   **Responzivita:** Funkční na **desktopu, tabletu i mobilu** (pro práci v terénu).
-   **Vizuální hierarchie:** Důležité funkce (např. "Přidat předmět", "Generovat katalog") musí být okamžitě viditelné.

### **Design systém:**

-   **Barvy:** Tiché, profesionální tóny (např. tmavě modrá, šedá, bílé pozadí) pro důvěryhodnost.
-   **Typografie:** Čitelný font (např. **Roboto** nebo **Open Sans**).
-   **Ikony:** Jednoduché, intuitivní (např. 📷 pro fotografie, 🏷️ pro kategorie, 🔗 pro propojení).
-   **Mikrointerakce:** Např. potvrzení po přidání předmětu ("Exponát úspěšně přidán").

* * * * *

**2\. Hlavní obrazovky a jejich návrh**
---------------------------------------

### **A. Přihlášení / Registrace**

-   **Jednoduchý formulář** s možností přihlášení přes e-mail nebo Google/Facebook.
-   **Ukázka:**

     Copy

    `[Logo aplikace]
    --- Přihlášení ---
    E-mail: [pole]
    Heslo: [pole]
    [Tlačítko: Přihlásit se]
    [Odkaz: Registrace / Zapomenuté heslo]`

-   **Pro registraci:** Základní údaje (jméno, e-mail, typ uživatele: muzeum/galerie/sběratel).

* * * * *

### **B. Dashboard (Úvodní obrazovka)**

-   **Přehled sbírky:**
    -   Počet exponátů, poslední přidané předměty, rychlé akce.
    -   **Grafy:** Např. rozložení kategorií (malby, sochy, knihy).
-   **Rychlé akce:**
    -   [Přidat nový předmět] (velké, zelené tlačítko).
    -   [Generovat katalog] (modré tlačítko).
    -   [Zálohovat data] (šedé tlačítko).
-   **Ukázka:**

     Copy

    `--- Dashboard ---
    [Graf: Kategorie sbírky]
    [Seznam: Poslední přidané předměty (náhled + foto)]
    [Tlačítka: Přidat předmět | Generovat katalog | Zálohovat]`

* * * * *

### **C. Evidence předmětů (Hlavní funkce)**

#### **Seznam předmětů**

-   **Tabulka** s filtry (kategorie, autor, umístění).
-   **Sloupce:** Název, fotografie, kategorie, stav, akce (upravit/smazat).
-   **Hromadné akce:** Označení více předmětů a generování katalogů/QR kódů.
-   **Ukázka:**

     Copy

    `[Vyhledávání: "Název nebo autor"]
    [Filtry: Kategorie ▼ | Umístění ▼]
    | Fotografie | Název          | Autor       | Kategorie | Stav   | Akce          |
    |------------|----------------|-------------|-----------|--------|----------------|
    | [obrazek]  | Socha Venuše   | Neznámý     | Sochy     | Dobrý  | Upravit/Smazat|`

#### **Detail předmětu**

-   **Základní informace:** Název, popis, fotografie (galerie), kategorie.
-   **Rozšířené informace:**
    -   **Provenience** (historie vlastnictví).
    -   **Hodnota a pojištění** (odhadní cena, pojišťovna).
    -   **Umístění** (např. "Sklad A, police 3").
    -   **Poznámky** (např. "Restaurováno v roce 2020").
-   **Akce:**
    -   Upravit, přidat fotografii, generovat QR kód, přidat do katalogu.
-   **Ukázka:**

     Copy

    `--- Socha Venuše ---
    [Galerie fotografií]
    Popis: [textové pole]
    Autor: [textové pole]
    Rok vzniku: [pole]
    Kategorie: Sochy
    Stav: Dobrý
    Provenience: [seznam předchozích majitelů]
    Hodnota: 50 000 Kč (pojištěno u ČP)
    [Tlačítka: Upravit | Generovat QR | Přidat do katalogu]`

* * * * *

### **D. Generování katalogů**

-   **Výběr předmětů:** Zaškrtnutí položek ze seznamu.
-   **Nastavení katalogu:**
    -   Název katalogu, úvodní text, logo instituce.
    -   Formát výstupu (PDF, webová galerie, tisk).
-   **Náhled a export:**
    -   Ukázka generovaného PDF s možností úprav.
    -   Tlačítko "Stáhnout" nebo "Odeslat e-mailem".
-   **Ukázka:**

     Copy

    `--- Generovat katalog ---
    [Zaškrtnutí předmětů]
    Název katalogu: [pole]
    Úvodní text: [textové pole]
    Formát: ▼ PDF / Webová galerie
    [Náhled katalogu]
    [Tlačítko: Vygenerovat a stáhnout]`

* * * * *

### **E. QR kódy pro exponáty**

-   **Generování:**
    -   Výběr předmětů → tlačítko "Generovat QR".
    -   Možnost přizpůsobení (barva, logo, odkaz na detail předmětu).
-   **Správa QR kódů:**
    -   Seznam vygenerovaných kódů s možností tisku nebo odeslání e-mailem.
-   **Ukázka:**

     Copy

    `--- QR kódy ---
    [Výběr předmětů]
    [Náhled QR kódu s logem muzea]
    [Tlačítka: Stáhnout PNG | Odeslat e-mailem | Vytisknout]`

* * * * *

### **F. Nastavení a správu**

-   **Uživatelé a práva:**
    -   Přidávání správců, kurátorů, externích expertů.
    -   Nastavení přístupových práv (např. "pouze prohlížení").
-   **Zálohování:**
    -   Automatické zálohy do cloudu (Google Drive, Dropbox) nebo na vlastní server.
-   **Integrace:**
    -   Propojení s účetními systémy (např. Pohoda) nebo platebními branami (GoPay).
-   **Ukázka:**

     Copy

    `--- Nastavení ---
    [Záložky: Uživatelé | Zálohy | Integrace]
    --- Uživatelé ---
    | Jméno       | E-mail          | Role          | Akce       |
    |-------------|-----------------|---------------|------------|
    | Jan Novák   | jan@muzeum.cz   | Správce      | Upravit    |`

* * * * *

**3\. Mobilní verze (React Native)**
------------------------------------

-   **Hlavní funkce:**
    -   **Skenování QR kódů** (např. pro rychlé zobrazení detailu exponátu).
    -   **Přidávání fotografií** přímo z mobilu.
    -   **Offline režim** pro práci v terénu (např. při inventuře).
-   **Ukázka obrazovky:**

     Copy

    `[Horní lišta: Logo | Vyhledávání]
    [Tlačítko: + Přidat předmět]
    [Seznam předmětů (náhled + foto)]`

* * * * *

**4\. Prototyp v Figma**
------------------------

Pro rychlé testování UI doporučuji vytvořit **interaktivní prototyp v Figma** (zdarma pro jednotlivce). Zde je **odkaz na šablonu**, kterou můžeš upravit: 🔗 [Figma Community: Museum Collection Template](https://www.figma.com/community/search?model_type=hub_files&q=museum+collection) (vyhledej "museum collection" nebo "inventory management").

**Co v prototypu nezapomenout:**

-   **Realistická data** (např. ukázkové exponáty s fotografiemi).
-   **Testování s uživateli** (např. s kurátory muzea nebo sběrateli).

* * * * *

**5\. Tipy pro implementaci**
-----------------------------

-   **Frontend:**
    -   **React.js** nebo **Vue.js** pro webovou verzi.
    -   **React Native** pro mobilní aplikaci.
-   **Backend:**
    -   **Node.js (Express)** nebo **Python (Django)** pro API.
    -   **Firebase** nebo **Supabase** pro rychlé nasazení databáze a autentizace.
-   **Databáze:**
    -   **PostgreSQL** pro strukturovaná data (exponáty, uživatele).
    -   **AWS S3** nebo **Google Cloud Storage** pro ukládání fotografií.

* * * * *

### **Závěr**

Tento návrh UI kombinuje **profesionální vzhled** s **jednoduchým ovládáním**, což je klíčové pro cílovou skupinu (muzea, galerie, sběratelé). Důraz na **lokalizaci, rychlé akce a generování výstupů** (katalogy, QR kódy) z něj dělá **konkurenční výhodu** oproti stávajícím řešením.

* * * * *

**Další kroky:**

1.  Vytvoř **prototyp v Figma** a otestuj ho s potenciálními uživateli.
2.  Začni s **MVP** (evidence předmětů + generování PDF katalogů).
3.  Postupně přidávej **pokročilé funkce** (QR kódy, mobilní aplikace, integrace).