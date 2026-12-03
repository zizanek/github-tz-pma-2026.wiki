# Navigační prvky v Android aplikacích (stručný přehled)

Tato stránka shrnuje nejčastěji používané navigační prvky v moderních Android aplikacích, jejich typické použití. Praktická ukázka následuje na stránce:  - [013b ‐ Navigace ‐ ukázka](https://github.com/zizanek/github-tz-pma-2026/wiki/013b-%E2%80%90--Navigace-%E2%80%90-uk%C3%A1zka).

---

## 📌 1. Bottom Navigation Bar
**Popis:**  
Navigační lišta umístěná dole na obrazovce. Obsahuje 3–5 hlavních sekcí aplikace.

**Kdy použít:**  
- Aplikace má několik hlavních částí (např. Home, Profile, Settings).  
- Uživatel často přepíná mezi sekcemi.

**Výhody:**  
- Vždy viditelná.  
- Rychlý přístup k nejdůležitějším částem.

**Nevýhody:**  
- Není vhodná pro více než 5 položek.  
- Při přeplnění je rozhraní nepřehledné.

---

## 📌 2. Navigation Drawer (vysouvací menu)
**Popis:**  
Skryté menu, které se vysouvá z levé strany po kliknutí na hamburger ikonku nebo swipe gestem.

**Kdy použít:**  
- Aplikace má mnoho sekcí (více než 5).  
- Sekce nejsou hlavní součást UI, ale doplňkové (About, Help, Settings).

**Výhody:**  
- Umožňuje velké množství položek.  
- Nezabírá místo na obrazovce.

**Nevýhody:**  
- Položky jsou skryté → méně viditelné.  
- Méně vhodné pro rychlou navigaci.

---

## 📌 3. App Bar (Toolbar) a Up/Back Navigation
**Popis:**  
Horní lišta, která podporuje tlačítko „Up/Back“, hamburger ikonu, titulek obrazovky a další akce.

**Kdy použít:**  
- Pro navigaci zpět v hierarchii obrazovek.  
- Pro zobrazení názvu aktuální obrazovky a kontextových akcí.

**Výhody:**  
- Jednotné chování v rámci Androidu.  
- Snadná integrace s Navigation Component.

---

## 📌 4. TabLayout (karty)
**Popis:**  
Vizuální karty umístěné nahoře (nebo dole) pro rychlé přepínání mezi kategoriemi. Často kombinované s `ViewPager2`.

**Kdy použít:**  
- Obsah je rozdělen do kategorií stejného typu (např. News → Sport / Tech / Politics).  
- Uživatel přepíná mezi podobnými datovými pohledy.

**Výhody:**  
- Rychlé přepínání.  
- Velmi přehledné pro kategorizovaný obsah.

**Nevýhody:**  
- Není vhodné pro mnoho položek (max. 4–6).

---

## 📌 5. NavigationRail (moderní alternativa draweru)
**Popis:**  
Vertikální navigační panel na levém okraji (Material Design 3). Ideální pro tablety nebo telefony s velkým displejem.

**Kdy použít:**  
- Aplikace se používá na větších displejích.  
- Místo draweru / bottom nav chcete modernější řešení.

**Výhody:**  
- Nezabírá obsahovou plochu.  
- Přehlednější než drawer.

**Nevýhody:**  
- Nehodí se na malé telefony.

---

## 📌 6. Gesture-based Navigation
**Popis:**  
Navigace pomocí gest (swipe zleva → otevření Draweru, swipe z okraje → zpět).

**Kdy použít:**  
- Minimalistické UI.  
- Aplikace využívá Material You design.

**Výhody:**  
- UI je čisté, bez zbytečných tlačítek.  
- Intuitivní pro moderní uživatele.

**Nevýhody:**  
- Horší objevitelnost pro začátečníky.

---

## 📌 7. Navigation Component (doporučený standard)
**Popis:**  
Oficiální knihovna Androidu pro řízení navigace pomocí `NavController`, `NavHostFragment` a `nav_graph.xml`.

**Kdy použít:**  
- Téměř vždy v moderních Android aplikacích.  
- Pokud používáte fragmenty a chcete automatické přechody, správu backstacku a podporu bottom nav / draweru.

**Výhody:**  
- Automatické řízení navigace.  
- Výborná integrace s UI prvky.  
- Čitelný `nav_graph.xml` pro přehled všech obrazovek.

**Nevýhody:**  
- Je potřeba naučit se základní koncepty (`NavController`, navigační graf).

---

## 📌 Shrnutí

| Navigační prvek | Nejlepší použití |
| :--- | :--- |
| **Bottom Navigation** | 3–5 hlavních sekcí |
| **Navigation Drawer** | mnoho sekcí, doplňkové funkce |
| **App Bar (Toolbar)** | základní navigace zpět, titulek a akce |
| **TabLayout** | kategorizovaný obsah |
| **NavigationRail** | velké displeje, moderní UI |
| **Gesta** | minimalistické aplikace |
| **Navigation Component** | doporučeno pro všechny nové aplikace |

---