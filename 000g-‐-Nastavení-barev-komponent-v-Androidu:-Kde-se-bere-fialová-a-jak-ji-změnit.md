# Nastavení barev komponent v Androidu: Kde se bere fialová a jak ji změnit

Při vytvoření nového projektu v moderním Android Studiu mají tlačítka (`Button`), přepínače (`RadioButton`) i zaškrtávací pole (`CheckBox`) ve výchozím stavu fialový odstín. Tento vzhled je dán systémem **Material Design (Material 3)**.

---

## 1. Proč jsou prvky ve výchozím stavu fialové

V moderních aplikacích se vizuální styl neřídí náhodně, ale vychází z centrální barevné palety definované v souboru stylů. 

* Výchozí barva prvků odpovídá atributu **`colorPrimary`** (hlavní systémová barva).
* Knihovna Material Components automaticky aplikuje tuto barvu na interaktivní komponenty:
  * aktivní stav a rámeček u `RadioButton`,
  * zaškrtnutí u `CheckBox`,
  * výplň u `Button`,
  * aktivní posuvníky (`Switch`) a indikátory průběhu (`ProgressBar`).

Pro úpravu barevnosti existují dva přístupy: **globální** (pro celou aplikaci najednou) a **lokální** (pouze pro vybraný prvek).

---

## 2. Globální změna: Nastavení firemní barvy pro celou aplikaci (Doporučeno)

Pokud je cílem sjednotit design aplikace (např. do zelené barvy značky), je doporučeno přepsat systémovou barvu v souborech stylů. Změna se automaticky promítne do všech obrazovek i komponent.

### Krok 1: Definice barvy v `res/values/colors.xml`
V souboru barev se přidá nová požadovaná barva v hexadecimálním formátu:

    <?xml version="1.0" encoding="utf-8"?>
    <resources>
        <!-- Nová primární barva (např. lesní zelená) -->
        <color name="my_primary">#2E7D32</color>
        <color name="my_primary_dark">#1B5E20</color>
    </resources>

---

### Krok 2: Přetížení `colorPrimary` v `res/values/themes.xml`
V souboru témat se uvnitř stylu aplikace definuje hodnota `colorPrimary`:

    <resources xmlns:tools="http://schemas.android.com/tools">
        <!-- Základní styl aplikace -->
        <style name="Base.Theme.MyApp004Objednavka" parent="Theme.Material3.DayNight.NoActionBar">
            
            <!-- Přepsání hlavní barvy aplikace -->
            <item name="colorPrimary">@color/my_primary</item>

        </style>
    </resources>

> **Poznámka pro noční režim:**  
> Pokud projekt obsahuje i soubor `res/values-night/themes.xml`, je doporučeno provést stejné nastavení i tam, aby barva zůstala zachována i při přepnutí systému do tmavého režimu.

---

## 3. Lokální změna: Úprava jednoho konkrétního prvku v XML layoutu

Pokud je vyžadováno odlišit pouze jedno konkrétní tlačítko nebo přepínač (např. červené tlačítko pro smazání či zelené pro potvrzení), barva se nastavuje přímo v souboru layoutu (`activity_main.xml`).

### A. Úprava tlačítka (`Button` / `MaterialButton`)
U tlačítek z knihovny Material Design nelze použít standardní `android:background`, protože by došlo ke ztrátě zakulacení rohů a efektu vlnění při kliknutí (ripple effect). 

Místo toho je použit atribut **`app:backgroundTint`**:

    <Button
        android:id="@+id/btnOrder"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/button_make_order_text"
        app:backgroundTint="#2E7D32" />

---

### B. Úprava přepínačů a zaškrtávátek (`RadioButton`, `CheckBox`)
Pro změnu barvy výběrového puntíku nebo fajfky je určen atribut **`app:buttonTint`** (případně `android:buttonTint`):

    <RadioButton
        android:id="@+id/rbBike1"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Oiz M10"
        android:checked="true"
        app:buttonTint="#2E7D32" />

    <CheckBox
        android:id="@+id/cbFork"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="lepší vidlice"
        app:buttonTint="#2E7D32" />

---

## 4. Shrnutí pravidel pro výuku

* **Jednotnost aplikace:** Vždy je preferována **globální změna v `themes.xml`**, aby aplikace působila konzistentním dojmem a barvy nebyly duplikovány v desítkách XML souborů.
* **Tlačítka v Material 3:** Pro barvu tlačítka se používá výhradně **`app:backgroundTint`**, nikoli `android:background`.
* **Přepínače a zaškrtávací pole:** Pro barvu indikátoru se používá **`app:buttonTint`**.