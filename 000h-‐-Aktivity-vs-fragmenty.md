# Architektura Android aplikace: Aktivita vs. Fragment

Při vývoji pro Android se dlouhou dobu používal přístup, kdy každá nová obrazovka znamenala vytvoření nové `Aktivity`. Dnes se ale standardem stala tzv. **Single-Activity Architecture** (Architektura jedné aktivity), kde aplikace obsahuje pouze jednu hlavní Aktivitu a zbytek uživatelského rozhraní se dynamicky přeskládává pomocí `Fragmentů`.

## Aktivita (Activity) – Hlavní kontejner

Aktivitu si lze představit jako pevný rám obrazu nebo okno, které pro vaši aplikaci vyhradí operační systém. 

* **Systémový vstupní bod:** Je to komponenta, o které ví samotný Android (musí být zapsána v `AndroidManifest.xml`).
* **Vlastník okna:** Aktivita dostává od systému prostor na displeji a řeší základní systémové události (např. tmavý/světlý režim, systémová tlačítka).
* **Těžkotonážní komponenta:** Přepínání mezi Aktivitami je pro telefon výpočetně a paměťově náročnější. Každá Aktivita si nese velkou režii.
* **Správce životního cyklu:** Její životní cyklus (kdy se vytvoří, uspí, zničí) řídí striktně operační systém na základě toho, co uživatel s telefonem právě dělá.

## Fragment – Modulární stavební blok

Fragment je naproti tomu samotné plátno uvnitř rámu. Představuje konkrétní uživatelské rozhraní (nebo jeho část), které lze libovolně měnit, zatímco rám (Aktivita) zůstává na svém místě.

* **Závislost na Aktivitě:** Fragment nemůže nikdy existovat sám o sobě. Musí být vždy "zahostován" uvnitř nějaké Aktivity.
* **Odlehčenost:** Přepínání Fragmentů je bleskově rychlé, protože se nemění systémové okno, jen se překresluje vnitřní obsah.
* **Modularita a znovupoužitelnost:** Jeden Fragment (např. detail kontaktu) můžete použít na telefonu přes celou obrazovku, ale na tabletu ho zobrazit jen v pravé polovině vedle seznamu.
* **Vlastní, ale podřízený životní cyklus:** Fragment má svůj vlastní životní cyklus, který ale nikdy nemůže překročit možnosti své mateřské Aktivity (když systém zničí Aktivitu, zničí i všechny její Fragmenty).
* **Vlastní Back Stack:** Historii navigace (tlačítko Zpět) si dnes Fragmenty spravují samy uvnitř Aktivity.

## Přehledné srovnání pro praxi

| Vlastnost | Aktivita (Activity) | Fragment |
| :--- | :--- | :--- |
| **Metafora** | Rám obrazu / Jeviště | Samotné plátno / Herci na jevišti |
| **Závislost** | Samostatná, řízena OS Android. | Závislý, existuje pouze uvnitř Aktivity. |
| **Navigace a přechody** | Pomocí třídy `Intent`. Nákladné na výkon. | Pomocí `FragmentManager` nebo `Navigation Component`. Velmi rychlé. |
| **Předávání dat** | Přes `Intent extras`. | Sdílený `ViewModel` (nejlepší praxe) nebo `Safe Args`. |
| **Znovupoužitelnost** | Nízká. Je vázána na konkrétní obrazovku. | Vysoká. Lze poskládat více Fragmentů na jednu obrazovku (např. na tabletu). |

## Jak se to dělá dnes (Modern Android Development)

Vývoj na Androidu se neustále posouvá. Pokud dnes zakládáte nový projekt (přes XML layouty), doporučený postup je následující:

1. **Jedna Aktivita (`MainActivity`):** Slouží pouze jako prázdný kontejner, který inicializuje navigační mapu.
2. **Jetpack Navigation Component:** Moderní knihovna, která se stará o to, jaké Fragmenty se zobrazují. Definuje se pomocí vizuálního grafu (NavGraph), který přesně ukazuje, ze kterého Fragmentu se dá přejít na jaký další.
3. **Sdílení dat přes ViewModel:** Už si neposíláme složitá data z jedné obrazovky na druhou. Fragmenty si data tahají z jednoho centrálního `ViewModelu`, který přežije i otočení displeje.

*Poznámka k Jetpack Compose:* V nejmodernějším deklarativním přístupu (Jetpack Compose) koncept Fragmentů postupně mizí úplně. Místo nich se používají tzv. `Composable` funkce, ale princip jedné "hostující" Aktivity a rychlého přeskládávání vnitřního obsahu zůstává stejný.

## Kdy použít více Fragmentů a kdy raději novou Aktivitu?

Ačkoliv je dnešním standardem tzv. **Single-Activity Architecture** (jedna hlavní Aktivita a zbytek aplikace tvoří Fragmenty), v praxi narazíme na situace, kdy je lepší použít více Fragmentů, i na situace, kdy se bez druhé Aktivity neobejdeme.

### Typické případy (Use Cases) pro více Fragmentů

Fragmenty jsou vhodné tam, kde potřebujeme plynule měnit obsah obrazovky bez přerušení uživatelského zážitku.

1. **Spodní navigace (Bottom Navigation)**
   * **Příklad:** Instagram, Spotify, YouTube.
   * **Proč:** Uživatel přepíná mezi "Domů", "Hledání" a "Profil". Hlavní Aktivita drží spodní lištu neustále zobrazenou a pouze vyměňuje Fragmenty v prostoru nad ní.
2. **Krokoví průvodci (Wizards) a Onboarding**
   * **Příklad:** Průvodce první instalací aplikace nebo vícekrokový košík v e-shopu (1. Košík -> 2. Doprava -> 3. Platba).
   * **Proč:** Sdílíte jeden `ViewModel` s rozpracovanou objednávkou. Změna obrazovky je plynulá a rychlá.
3. **Master-Detail zobrazení (Tablety)**
   * **Příklad:** E-mailový klient na tabletu.
   * **Proč:** Na telefonu vidíte nejprve seznam (Fragment A) a po kliknutí detail (Fragment B). Na velkém displeji tabletu ale můžete zobrazit oba Fragmenty vedle sebe ve stejné Aktivitě.
4. **Záložky (Tabs / ViewPager)**
   * **Příklad:** WhatsApp (Přepínání mezi Chaty, Statusy a Hovory přejetím prstu do strany).
   * **Proč:** Každá záložka je jeden Fragment. Zajišťuje to plynulé animace a posouvání (swiping) mezi obrazovkami.

---

### Kdy dává smysl vytvořit druhou Aktivitu?

I v moderních aplikacích existují pádné důvody, proč vytvořit zcela novou Aktivitu. Většinou jde o situace, kdy obrazovka představuje **zcela odlišný kontext** nebo potřebuje **oddělený životní cyklus**.

1. **Obrazovka volaná z jiné aplikace (Deep Linking / Share)**
   * **Příklad:** Vaše aplikace má funkci "Sdílet fotku". Uživatel je v Galerii, klikne na sdílení a vybere vaši aplikaci.
   * **Proč:** V tomto případě nechcete spouštět celou vaši hlavní aplikaci (s menu a navigací). Otevřete jen jednu malou, specializovanou Aktivitu pro příjem fotky, která se chová jako vyskakovací okno.
2. **Přihlášení vs. Hlavní aplikace (Login Flow)**
   * **Příklad:** Aplikace vyžadující přihlášení (např. bankovnictví).
   * **Proč:** Je velmi běžné mít `LoginActivity` a `MainActivity`. Jakmile se uživatel úspěšně přihlásí, `LoginActivity` se trvale ukončí (`finish()`) a spustí se `MainActivity`. Uživatel se tak tlačítkem "Zpět" omylem nevrátí na přihlašovací obrazovku.
3. **Přehrávač videa nebo fotoaparát**
   * **Příklad:** Aplikace jako YouTube nebo spuštění skeneru QR kódů.
   * **Proč:** Přehrávač videa často vyžaduje specifická systémová nastavení (např. vynucené přetočení na šířku, skrytí horní systémové lišty, zamezení zhasnutí displeje). Je mnohem jednodušší tyto vlastnosti vnutit jedné izolované Aktivitě než je složitě zapínat a vypínat v rámci jednoho Fragmentu.
4. **Otevření aplikace přes Notifikaci**
   * **Příklad:** Kliknutí na notifikaci o nové zprávě.
   * **Proč:** Někdy chcete uživatele z notifikace vzít přímo do detailu zprávy bez toho, aby musel procházet úvodní obrazovkou. Samostatná Aktivita (nebo specializovaná část navigace) tento přímý vstup usnadňuje.