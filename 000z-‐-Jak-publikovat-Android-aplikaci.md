# Jak publikovat Android aplikaci

Dokud aplikaci spouštíte tlačítkem **Run (▶)** v Android Studiu, vytváří se tzv. **Debug** verze určená jen pro vývoj. Pokud chcete aplikaci poslat kamarádům, dát ji do portfolia nebo vydat na Google Play, musíte vytvořit podepsanou **Release** verzi.

---

## 1. Příprava projektu před vydáním

Než aplikaci zabalíte, zkontrolujte v souboru `app/build.gradle.kts` tyto tři položky:

- **`applicationId`** – unikátní identifikátor aplikace (obdoba domény).
  - **Pozor:** Google Play **odmítne** balíček začínající na `com.example...`. Před publikací ho změňte např. na `cz.vasejmeno.nazevaplikace`.
- **`versionCode`** – celé číslo (`1`, `2`, `3`...), které Android používá k rozpoznání novější verze. Při každé aktualizaci se musí zvýšit.
- **`versionName`** – textová verze pro uživatele (např. `"1.0"`, `"1.1.0"`).

### Název a vlastní ikona
- **Název aplikace:** Zkontrolujte hodnotu `app_name` v souboru `res/values/strings.xml`.
- **Ikona aplikace:** Klikněte pravým tlačítkem na složku `res` → **New** → **Image Asset**. V průvodci *Asset Studio* můžete nahrát vlastní obrázek (`.png` / `.svg`) a nastavit barvu pozadí pro adaptivní ikonu.

---

## 2. APK vs. AAB – jaký formát vybrat?

| Formát | K čemu slouží | Kdy ho použít |
| :--- | :--- | :--- |
| **APK** *(Android Package)* | Kompletní instalační soubor, který lze rovnou nainstalovat do telefonu. | Poslání kamarádům, odevzdání do školy, sdílení přes GitHub Releases. |
| **AAB** *(Android App Bundle)* | Balíček pro Google Play. Obchod z něj pro každý typ telefonu automaticky vygeneruje menší, optimalizované APK. | **Povinný formát** pro publikaci na Google Play. |

---

## 3. Podepsání aplikace (Keystore) a sestavení

Android nedovolí nainstalovat nepodepsanou Release aplikaci. Digitální podpis zaručuje, že budoucí aktualizace pochází opravdu od vás.

### Postup v Android Studiu
1. V horním menu vyberte **Build** → **Generate Signed App Bundle or APK...**
2. Zvolte **APK** (pro přímé sdílení) nebo **Android App Bundle** (pro Google Play) a klikněte na **Next**.
3. U pole *Key store path* klikněte na **Create new...** a vytvořte nový podpisový klíč (`.jks`):
   - Zvolte umístění souboru a hesla (pro *Key Store* i pro samotný *Key*).
   - Vyplňte *Alias* (např. `key0`) a alespoň jedno pole v sekci *Certificate* (např. vaše jméno).
4. Zvolte build variantu **release** a klikněte na **Create**.
5. Po dokončení vyskočí vpravo dole notifikace – kliknutím na **locate** se otevře složka s hotovým souborem (`app-release.apk` nebo `app-release.aab`).

> **Důležité:** Soubor `.jks` a jeho hesla si pečlivě zálohujte a **nikdy je nenahrávejte do veřejného GitHub repozitáře**! Pokud klíč ztratíte, nebudete moci vydávat aktualizace existující aplikace.

---

## 4. Jak aplikaci sdílet bez Google Play (zdarma)

Pokud nechcete platit za vývojářský účet a chcete aplikaci jen rozdat známým nebo ji ukázat v portfoliu:

1. **Přímo jako APK:** Pošlete soubor `app-release.apk` (e-mailem, na Google Disk, Discord). Uživatel v telefonu při instalaci jen povolí *Instalaci z neznámých zdrojů*.
2. **GitHub Releases (doporučeno pro portfolio a odevzdání):**
   - Ve svém repozitáři na GitHubu klikněte vpravo na **Releases** → **Create a new release**.
   - Zadejte verzi (tag např. `v1.0`), název, krátký popis aplikace a přetáhněte sem soubor `app-release.apk`.
   - Po kliknutí na **Publish release** získáte trvalý odkaz ke stažení, který můžete dát třeba do životopisu nebo převést na QR kód.
3. **Firebase App Distribution:** Služba od Googlu, která umí zdarma rozesílat testovací verze vybraným testerům přímo do mobilu.

---

## 5. Publikace na Google Play (stručný přehled)

Pro zveřejnění v oficiálním obchodě potřebujete účet v **Google Play Console**:

1. **Registrace vývojáře:** Jednorázový poplatek **25 USD** (vyžaduje ověření identity).
2. **Vytvoření záznamu v obchodě:** Název, krátký a dlouhý popis, ikona (`512×512 px`), úvodní grafika (`1024×500 px`), minimálně 2 screenshoty z aplikace a případně odkaz na *Zásady ochrany osobních údajů (Privacy Policy)*.
3. **Uzavřené testování (povinné pro nové osobní účty):** Před vydáním pro všechny uživatele Google vyžaduje, aby aplikaci v režimu *Closed testing* vyzkoušelo alespoň **12 testerů po dobu 14 dnů v kuse**.
4. **Nahrání `.aab` a schválení:** Po splnění testování nahrajete soubor `.aab` do produkce. Google aplikaci zkontroluje (obvykle 1–7 dní) a poté se objeví na Google Play.

### Kolik to stojí?
- **Jednorázový poplatek 25 USD** (cca 550–600 Kč) při založení účtu – platí se jen jednou a na jeden účet můžete nahrát libovolný počet aplikací (pro srovnání: u Apple App Store se platí **99 USD každý rok**).
- **Bezplatné aplikace = 0 Kč navíc:** Pokud je aplikace zdarma a neobsahuje nákupy v aplikaci, už Googlu nic dalšího neplatíte.
- **Provize z prodejů:** Pokud aplikaci prodáváte nebo obsahuje nákupy/předplatné, bere si Google provizi (pro malé vývojáře do 1 mil. USD ročně typicky kolem **15 %**).
- **Podmínky registrace:** Pro založení účtu je potřeba věk **alespoň 18 let** (u mladších studentů musí účet založit rodič) a standardní platební karta (předplacené karty Google nebere).

### Jak dlouho publikace trvá?

Pro nového vývojáře s osobním účtem počítejte od prvního nahrání po veřejné vydání minimálně se **3 týdny (cca 18–22 dní)**.

| Situace | Obvyklá doba | Poznámka |
| :--- | :--- | :--- |
| **První aplikace na novém osobním účtu** | **cca 3 týdny** (min. 18–22 dní) | Zdržuje povinné **14denní uzavřené testování** (alespoň 12 testerů v kuse) + následné schválení přístupu do produkce (3–7 dní). |
| **První aplikace na firemním / starším účtu** | **1–7 dní** | Nemusí procházet 14denním testováním, probíhá rovnou kontrola od Googlu. |
| **Aktualizace již vydané aplikace** | **Pár hodin až 2 dny** | U zaběhnutých aplikací bývá schválení velmi rychlé (výjimečně až 7 dní). |
| **Interní testování (Internal testing)** | **Pár minut** | Prakticky bez kontroly – ideální pro rychlé poslání testovací verze kamarádům. |

> **Tipy z praxe:**
> - Samotné ověření identity při založení účtu trvá obvykle **1–2 dny**.
> - U 14denního testu si raději sežeňte **15–20 testerů** do rezervy – pokud počet aktivních testerů klesne pod 12 (nebo aplikaci jen nainstalují a neotevřou), Google může vydání zamítnout a testování prodloužit.