# Úvod do Firebase a Firestore  
*(teoretická část pro studenty)*

## Co je Firebase?
**Firebase** je cloudová platforma od Googlu pro vývoj mobilních a webových aplikací.  
Poskytuje nástroje, které zjednodušují různé části vývoje – například:

- autentizaci uživatelů (Firebase Auth),
- databáze a ukládání dat (Firestore, Realtime Database),
- cloudové funkce,
- push notifikace (Cloud Messaging),
- hosting webových aplikací,
- ukládání souborů (Firebase Storage).

Firebase řeší věci, které by jinak museli programátoři implementovat sami na serveru.  
Cílem Firebase je **urychlit vývoj** a **umožnit aplikacím komunikovat s cloudem bezpečně a jednoduše**.

---

## Co je Cloud Firestore?
**Cloud Firestore** je cloudová NoSQL (přesněji Document-oriented NoSQL database - dokumentová databáze) databáze od Googlu.  
Je součástí Firebase a slouží k ukládání a sdílení dat mezi zařízeními.

### Hlavní vlastnosti:
- ukládá data ve formátu **kolekce → dokumenty → pole**,  
- podporuje **realtime synchronizaci** (změna se projeví na všech zařízeních okamžitě),
- automaticky řeší **offline režim** (data se uloží lokálně a po připojení se synchronizují),
- není třeba psát vlastní backend (servery obstarává Google),
- jednoduché API pro Android, iOS i Web.

Firestore je ideální pro mobilní aplikace, které potřebují:

- sdílet data mezi více uživateli,
- okamžitou synchronizaci,
- jednoduché CRUD operace,
- bezpečnost pomocí rules.

---

## Jaký je rozdíl mezi Firebase a Firestore?

### Firebase je **celá platforma**  
Obsahuje mnoho služeb, například:

- Authentication  
- Firestore  
- Realtime Database  
- Storage  
- Cloud Functions  
- Analytics  
- Hosting  
- Remote Config  
- Crashlytics  

➡ Firestore je jen **jedna z těchto služeb**.

### Firestore je **databáze**  
Slouží pouze k ukládání dat a práci s nimi.

---

## Firestore vs. Realtime Database (častý dotaz)

| Funkce | Firestore | Realtime Database |
|--------|------------|--------------------|
| Datová struktura | Kolekce → Dokumenty | JSON strom |
| Realtime synchronizace | Ano | Ano |
| Režim offline | Ano | Ano |
| Dotazování (queries) | Silné, filtrování, řazení | Omezené |
| Cena | Platí se za dotazy + data | Platí se za přenesená data |
| Škálovatelnost | Lepší | Starší technologie |

**Firestore je modernější a doporučený**.

---

## Proč Firestore v mobilních aplikacích?
- velmi jednoduché CRUD operace,
- data se synchronizují automaticky,
- žádný vlastní server není třeba,
- výborný pro školní úkoly a studentské projekty,
- lze dobře vizualizovat strukturu dat,
- funguje napříč zařízeními v reálném čase.

---

## Jak Firestore ukládá data?
Firestore ukládá data v hierarchii:
- kolekce (např. "tasks")
  - dokument (automatické ID generované Firestorem)
    - pole: title = "Nakoupit"
    - pole: completed = false
---

## Firestore - limity a omezení (free usage)

https://firebase.google.com/docs/firestore/quotas

---
---

# SQL vs NoSQL – výhody a nevýhody

## Co je SQL databáze?
SQL databáze (např. MySQL, PostgreSQL, Oracle) používají **relační model**:

- data jsou uložená v **tabulkách**
- tabulky mají **sloupce s typy**
- řádky reprezentují jednotlivé záznamy
- mezi tabulkami existují **relace** (1:N, M:N)
- používá se dotazovací jazyk **SQL**

SQL = strukturovaná, striktní a velmi dobře normalizovaná data.

---

## Co je NoSQL databáze?
NoSQL databáze nepoužívají tradiční tabulkový model.  
Místo toho mohou být:

- dokumentové (např. Firestore, MongoDB)  
- key-value (např. Redis)  
- grafové (Neo4j)  
- wide-column (Cassandra, BigTable)

NoSQL = flexibilnější struktura, méně striktní schéma.


## Firestore patří do **Document-based NoSQL database**
Ukládá data jako:
**kolekce** → **dokumenty** → **pole**

Každý dokument je JSON-like objekt s volnou strukturou.

---

## Výhody NoSQL (obecně)

### **Flexibilní struktura**
- nemusíme definovat schéma předem  
- dokument může mít libovolná pole  
- ideální pro rychvý vývoj / prototypy

### **Snadná práce s hierarchií**
Data se přirozeně ukládají jako:
`users/{userId}/tasks/{taskId}`

### **Velmi dobrá škálovatelnost**
- horizontální škálování  
- ideální pro velké systémy

### **Rychlý vývoj**
Proto je NoSQL oblíbené v mobilních a webových aplikacích.

### **Lepší práce s ne-strukturovanými daty**
JSON, pole, mapy, objekty.

---
## Nevýhody NoSQL

### **Nejsou zde JOIN operace**

### Menší kontrola nad konzistencí dat

### Dotazování má omezení

### Nutnost denormalizace
V NoSQL se často ukládají data vícekrát, aby se snáze četla.



 

  