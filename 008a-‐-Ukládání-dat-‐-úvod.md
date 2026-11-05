# Ukládání dat v Androidu (Persistence)

Když uživatel aplikaci zavře, „sestřelí“ ji v paměti RAM nebo restartuje telefon, data, která jsme si drželi pouze v proměnných (nebo ve ViewModelu), se mohou ztratit. Pokud chceme, aby si aplikace něco pamatovala i po svém dalším spuštění, musíme data uložit trvale (*persistentně*) do úložiště zařízení nebo do cloudu.

Android nabízí také mechanismy pro dočasné obnovení stavu obrazovky (např. `SavedStateHandle`), ale ty nenahrazují trvalé ukládání dat.

V Androidu se způsob uložení vybírá podle toho, **jaká data**, **v jakém množství** a **za jakým účelem** chceme ukládat.

---

## 1. Malá a jednoduchá data (Klíč – Hodnota)

Tento přístup je ideální pro ukládání uživatelských nastavení, předvoleb (např. zapnutý tmavý režim), uložení jména přihlášeného uživatele nebo nejvyššího dosaženého skóre ve hře.

Data se ukládají ve formátu `klíč = hodnota` (např. `"USERNAME" = "Karel"`).

- **SharedPreferences:** Tradiční a jednoduchý způsob ukládání malých dat. Data se zpravidla ukládají do XML souboru. Implementace je poměrně snadná, ale technologie má určitá omezení, zejména při práci s asynchronním ukládáním a ošetřováním chyb. SharedPreferences nejsou oficiálně odstraněné ani označené jako `deprecated`, Google však pro nové aplikace doporučuje modernější DataStore.

- **Jetpack DataStore (Preferences):** Moderní náhrada za SharedPreferences. Využívá Kotlin Coroutines a Flow, takže umožňuje asynchronní čtení a zápis bez zbytečného blokování hlavního vlákna. Poskytuje bezpečnější a robustnější práci s daty a je dnes doporučovaným řešením pro ukládání jednoduchých nastavení.

**Další možností je DataStore s typovanými daty:** Kromě varianty Preferences existuje také DataStore využívající serializované objekty (například pomocí Protocol Buffers). Umožňuje ukládat strukturovanější data s předem definovaným datovým typem.

**Pozor:** DataStore není náhradou za relační databázi. Pokud potřebujeme vyhledávat, filtrovat nebo propojovat větší množství záznamů, je vhodnější Room.

## 2. Strukturovaná data a seznamy (Lokální databáze)

Pokud potřebujete ukládat desítky, stovky nebo tisíce položek (např. seznam úkolů, historii objednávek, katalog produktů) přímo do telefonu, ukládání pomocí klíčů a hodnot přestává být praktické. Vhodnějším řešením je lokální databáze.

Databázi přitom můžeme využít i pro menší množství dat, pokud mezi nimi potřebujeme vytvářet vztahy, vyhledávat nebo je filtrovat.

- **SQLite:** Samotný operační systém Android obsahuje zabudovanou relační databázi SQLite. Umožňuje ukládat data do tabulek a pracovat s nimi pomocí jazyka SQL. Přímá práce s databází ale vyžaduje více kódu a ruční správu některých operací, což může být zdlouhavé a náchylné k chybám.

- **Jetpack Room:** Moderní a oficiálně doporučovaný způsob práce s lokální databází v Androidu. Room funguje jako abstrakční vrstva nad SQLite a nabízí funkce ORM (Object-Relational Mapping).

  Místo ručního vytváření celé databázové infrastruktury si definujete běžné Kotlin třídy (např. `data class Kolo(...)`) a pomocí speciálních anotací (`@Entity`, `@Dao`, `@Database`) Room připraví odpovídající databázové struktury a potřebný přístupový kód.

  **SQL se ale úplně nezbavíme.** Například při získávání dat se běžně používá anotace `@Query`, do které zapisujeme SQL dotazy.

  Room poskytuje kontrolu SQL dotazů už při kompilaci a dobře se integruje s ViewModelem, Kotlin Coroutines a Flow (případně LiveData).

**Hlavní výhoda lokální databáze:** Aplikace může s daty pracovat i bez připojení k internetu. Data zůstávají uložená v telefonu a jsou k dispozici při dalším spuštění aplikace.

## 3. Cloudová databáze a synchronizace v reálném čase (BaaS)

Pokud aplikace potřebuje data sdílet mezi více uživateli, zálohovat je do cloudu nebo fungovat napříč zařízeními (např. chatovací aplikace, sociální sítě, online hry), samotná lokální databáze v telefonu (Room) už nestačí.

Jednou z možností je využití služby typu *BaaS (Backend as a Service)*, která poskytuje hotové serverové služby bez nutnosti vytvářet celý vlastní backend.

- **Firebase Firestore (Cloud Firestore):** Jedná se o NoSQL dokumentovou databázi od Googlu běžící v cloudu (na internetu). Data se neukládají do klasických relačních tabulek a řádků, ale do **kolekcí** a **dokumentů** (podobně jako struktura složek a souborů).

  - **Hlavní výhoda – synchronizace v reálném čase:** Firestore umožňuje sledovat změny databáze pomocí tzv. *listenerů*. Když uživatel A upraví data, připojenému uživateli B s aktivním listenerem se změna automaticky projeví na displeji, zpravidla s velmi malým zpožděním, aniž by musel aplikaci ručně aktualizovat. To je velmi užitečné například pro chaty nebo sdílené dokumenty.

  - **Offline podpora:** Firestore obsahuje vlastní lokální mezipaměť (*cache*) s podporou offline persistence. V Androidu je tato funkce standardně zapnutá. Když telefon ztratí připojení, aplikace může dál pracovat s dostupnými lokálními daty a provádět podporované zápisy. Jakmile se připojení obnoví, Firestore automaticky synchronizuje čekající změny se serverem.

  - **Konflikty při synchronizaci:** Pokud více uživatelů upravuje stejný dokument současně, může dojít ke konfliktu. Firestore u běžných konfliktních zápisů používá princip *last write wins* – výsledná hodnota odpovídá poslednímu zápisu podle pořadí na serveru. Složitější situace je případně nutné řešit vhodným návrhem dat a aplikační logikou.

  - **Zabezpečení:** Protože jsou data uložená na vzdáleném serveru a mohou být dostupná více uživatelům, je důležité správně nastavit přístupová pravidla (*Firebase Security Rules*).

**Room a Firestore se nevylučují.** Aplikace může používat Room pro rychlou lokální práci s daty a Firestore pro jejich sdílení mezi zařízeními. V takovém případě je ale potřeba navrhnout také mechanismus synchronizace mezi oběma databázemi.

## 4. Binární data a velké soubory (Souborový systém)

Databáze (ať už lokální, nebo cloudová) zpravidla není nejvhodnějším místem pro ukládání velkých souborů, jako jsou fotografie, natočená videa, stažená PDF nebo zvukové nahrávky.

Pro taková data se využívá souborový systém zařízení nebo specializované cloudové úložiště.

- **Interní úložiště (Internal Storage):** Soukromý „píseček“ vaší aplikace. Data jsou uložena v prostoru vyhrazeném konkrétní aplikaci a ostatní běžné aplikace k nim nemají přístup. Uživatel je také běžně neuvidí přes standardní správce souborů.

  Ideální pro soukromé soubory aplikace, konfigurační data nebo dočasné soubory (*cache*). Když uživatel aplikaci odinstaluje, tato data se automaticky smažou.

  Interní úložiště poskytuje izolaci dat, ale samo o sobě neznamená jejich dodatečné šifrování. U zvlášť citlivých informací je potřeba řešit i jejich zabezpečení.

- **Externí / sdílené úložiště (External / Shared Storage):** Prostor pro soubory, které mohou být dostupné uživateli nebo dalším aplikacím (např. složky *Downloads*, *Pictures*, *Documents*).

  Označení „externí“ neznamená automaticky paměťovou SD kartu. Může jít i o část vestavěného úložiště telefonu.

  Moderní Android používá systém **Scoped Storage**, který omezuje přístup aplikací k souborům jiných aplikací a ke sdílenému úložišti.

  Aplikace proto nemůže automaticky libovolně číst a zapisovat všechny soubory telefonu.

  Pro práci se soubory se používají například následující možnosti:

  - **MediaStore:** Systémové rozhraní pro práci se sdílenými multimediálními soubory, jako jsou fotografie, videa a zvukové nahrávky. Pro ukládání vlastních médií zpravidla není potřeba zvláštní oprávnění k úložišti. Přístup k médiím vytvořeným jinými aplikacemi může podle situace vyžadovat oprávnění nebo výběr uživatelem.

  - **Storage Access Framework (SAF):** Umožňuje uživateli vybrat konkrétní soubor nebo složku prostřednictvím systémového dialogu. Aplikace tak může například otevřít PDF nebo nechat uživatele vybrat, kam se má uložit exportovaný dokument, aniž by potřebovala obecné oprávnění k celému úložišti.

  - **App-specific external storage:** Externí prostor vyhrazený konkrétní aplikaci. Ostatním aplikacím není běžně volně přístupný a nevyžaduje standardní oprávnění k úložišti. Soubory uložené v tomto prostoru se při odinstalování aplikace obvykle smažou.

**Důležitý rozdíl:** Soubory uložené do běžného sdíleného úložiště (např. fotografie nebo PDF v Downloads) zpravidla zůstávají i po odinstalování aplikace. Naopak soubory v úložišti vyhrazeném aplikaci se při odinstalování obvykle odstraní.

### Cloudové úložiště souborů

Pokud potřebujeme fotografie, videa nebo jiné soubory ukládat na internet, můžeme využít například **Cloud Storage for Firebase**.

Na rozdíl od Firestore je tato služba určená přímo pro ukládání souborů. Firestore pak může obsahovat pouze jejich metadata (např. název souboru, vlastníka nebo cestu k souboru).

---

## Shrnutí: Co kdy vybrat?

| Typ uložení | Ideální pro | Technologie / Nástroj |
| :--- | :--- | :--- |
| **Klíč – Hodnota** | Nastavení, skóre, filtry, stav aplikace | `DataStore` (příp. `SharedPreferences`) |
| **Lokální databáze** | Strukturovaná data, offline režim, cache | `Room Database` (nadstavba SQLite) |
| **Cloudová databáze** | Sdílená data, chat, synchronizace v reálném čase | `Firebase Firestore` |
| **Soubory** | Fotografie, média, PDF, exporty dat | File I/O, `MediaStore`, `Storage Access Framework` (lokální), `Cloud Storage for Firebase` (cloud) |

### Praktické příklady

| Co chceme ukládat? | Vhodné řešení |
| :--- | :--- |
| Zapnutí tmavého režimu | DataStore |
| Nejvyšší dosažené skóre | DataStore |
| Seznam úkolů v telefonu | Room |
| Historie objednávek dostupná offline | Room |
| Chat mezi více uživateli | Firestore |
| Sdílený seznam úkolů mezi telefony | Firestore, případně v kombinaci s Room |
| Fotografie pouze pro potřeby aplikace | Interní úložiště |
| Fotografie do galerie telefonu | MediaStore |
| PDF exportované uživatelem do vybrané složky | Storage Access Framework |
| Fotografie přístupné z více zařízení | Cloud Storage for Firebase |

**Základní pravidlo:** Neexistuje jeden univerzální způsob ukládání dat. V praxi se jednotlivé technologie často kombinují podle konkrétních potřeb aplikace.