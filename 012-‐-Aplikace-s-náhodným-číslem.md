# MyApp012aRandomApp – Hra „Uhádni číslo“

Vytvořte nový projekt (**Empty Views Activity**) s názvem `MyApp012aRandomApp` (package name `com.example.myapp012arandomapp`).

### Zadání
- Vygenerovat náhodné číslo v intervalu **1–10**.
- Uživatel zadá svůj tip do textového pole.
- Po kliknutí na tlačítko aplikace zobrazí `Toast` (Správně / Vedle s nápovědou větší nebo menší) a počítá počet pokusů.
- Po uhodnutí se automaticky vygeneruje nové tajné číslo a počítadlo se vynuluje.

---

## 1. Zapnutí ViewBinding (`build.gradle.kts` – Module :app)

Do sekce `android` přidejte:

```kotlin
buildFeatures {
    viewBinding = true
}
```

Po úpravě klikněte na **Sync Now**.

---

## 2. Rozvržení obrazovky (`activity_main.xml`)

Použijeme jednoduchý vertikální `LinearLayout`. U `EditText` nastavíme `android:inputType="number"`, aby se uživateli rovnou otevřela číselná klávesnice. Atribut `android:fitsSystemWindows="true"` zajistí, že obsah nezajede pod horní stavovou lištu telefonu.

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:fitsSystemWindows="true"
    android:orientation="vertical"
    android:padding="20dp"
    tools:context=".MainActivity">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="20dp"
        android:layout_marginBottom="20dp"
        android:text="Uhádni číslo v intervalu 1 až 10"
        android:textSize="20sp" />

    <EditText
        android:id="@+id/etGuess"
        android:layout_width="200dp"
        android:layout_height="wrap_content"
        android:layout_marginBottom="20dp"
        android:hint="Tvůj tip"
        android:inputType="number" />

    <Button
        android:id="@+id/btnCheck"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Zkontrolovat tip" />

</LinearLayout>
```

---

## 3. Logika hry (`MainActivity.kt`)

> **Pozor na generování čísel:** Metoda `Random.nextInt(from, until)` bere dolní mez **včetně**, ale horní mez **bez** ní (interval $\langle 1, 11 )$). Pro rozsah 1 až 10 proto píšeme `Random.nextInt(1, 11)`.

```kotlin
package com.example.myapp012arandomapp

import android.os.Bundle
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import com.example.myapp012arandomapp.databinding.ActivityMainBinding
import kotlin.random.Random

class MainActivity : AppCompatActivity() {

    // ViewBinding – umožňuje bezpečně přistupovat k prvkům z activity_main.xml bez findViewById
    private lateinit var binding: ActivityMainBinding

    // Proměnná pro uložení tajného čísla, které uživatel hádá
    private var secretNumber = 0

    // Počítadlo pokusů v aktuálním kole
    private var attempts = 0

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Propojení XML layoutu s touto aktivitou pomocí ViewBindingu
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Hned po spuštění aplikace vygenerujeme první tajné číslo
        newNumber()

        // Reakce na kliknutí na tlačítko "Zkontrolovat tip"
        binding.btnCheck.setOnClickListener {
            // Načteme text z EditTextu a převedeme ho na String
            val guessText = binding.etGuess.text.toString()

            // Bezpečný převod textu na celé číslo (Int).
            // Pokud je pole prázdné nebo neplatné, vrátí null místo toho, aby aplikace spadla.
            val guess = guessText.toIntOrNull()

            // Kontrola, zda uživatel vůbec zadal číslo
            if (guess == null) {
                Toast.makeText(this, "Musíš zadat číslo!", Toast.LENGTH_SHORT).show()
                // Ukončí pouze tento blok kliknutí (ne celou metodu onCreate)
                return@setOnClickListener
            }

            // Kontrola, zda je zadané číslo v povoleném rozsahu 1 až 10
            if (guess !in 1..10) {
                Toast.makeText(this, "Zadej číslo od 1 do 10!", Toast.LENGTH_SHORT).show()
                return@setOnClickListener
            }

            // Platný tip – přičteme 1 pokus
            attempts++

            // Porovnání tipu s tajným číslem (when je v Kotlinu přehlednější náhrada za if / else if / else)
            when {
                guess == secretNumber -> {
                    Toast.makeText(
                        this,
                        "Správně :-) Počet pokusů: $attempts",
                        Toast.LENGTH_SHORT
                    ).show()
                    // Po výhře rovnou vygenerujeme nové číslo a vynulujeme pokusy pro další hru
                    newNumber()
                    attempts = 0
                }
                guess < secretNumber -> {
                    Toast.makeText(this, "Vedle! Zkus větší číslo.", Toast.LENGTH_SHORT).show()
                }
                else -> {
                    Toast.makeText(this, "Vedle! Zkus menší číslo.", Toast.LENGTH_SHORT).show()
                }
            }

            // Vyčistíme textové pole, aby uživatel nemusel předchozí tip ručně mazat
            binding.etGuess.text.clear()
        }
    }

    // Pomocná funkce pro vygenerování náhodného čísla od 1 do 10
    private fun newNumber() {
        // První parametr (1) je včetně, druhý parametr (11) je bez něj -> tedy 1 až 10
        secretNumber = Random.nextInt(1, 11)
    }
}
```

---

## 4. Náměty na rozšíření pro rychlejší studenty
- Zobrazovat historii tipů nebo aktuální počet pokusů přímo v `TextView` na obrazovce (místo pouze v `Toast`).
- Přidat tlačítko **Nová hra**, které vygeneruje nové číslo kdykoliv uprostřed hry.
- Přidat volbu obtížnosti (např. `RadioGroup` pro rozsahy 1–10, 1–50, 1–100).