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