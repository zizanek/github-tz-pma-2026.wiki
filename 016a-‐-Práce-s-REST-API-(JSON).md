# MyApp016aRestApi – Práce s REST API (JSON)

Vytvořte nový projekt (**Empty Views Activity**) s názvem `MyApp016aRestApi` (package name `com.example.myapp016arestapi`).

### Stručný úvod

- **REST API a JSON:** Většina moderních aplikací nezískává data jen z lokální databáze, ale stahuje je ze serveru přes internet. Server nejčastěji vrací text ve formátu **JSON** (klíč–hodnota, např. `{"setup": "...", "delivery": "..."}`).
- **Proč Coroutines (`Dispatchers.IO`)?** Android **zakazuje** provádět síťovou komunikaci na hlavním (UI) vlákně – aplikace by během čekání na server zamrzla a systém by ji ukončil s chybou `NetworkOnMainThreadException`. Proto stahování dat přesouváme na vlákno na pozadí (`Dispatchers.IO`) a výsledek pak bezpečně vykreslíme zpět v UI.

---

## 1. Zapnutí ViewBinding (`build.gradle.kts` – Module :app)

Do sekce `android` přidejte:

```kotlin
buildFeatures {
    viewBinding = true
}
```

Po úpravě klikněte na **Sync Now**.

*(Poznámka: Knihovna pro `lifecycleScope` je v nových projektech Android Studia přidaná automaticky. Pokud by vám `lifecycleScope` svítilo červeně, přidejte do sekce `dependencies` řádek `implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.8.7")` a klikněte na Sync Now.)*

---

## 2. Oprávnění pro internet (`AndroidManifest.xml`)

Aby aplikace mohla komunikovat se serverem, musíme v souboru `app/src/main/AndroidManifest.xml` (před značku `<application>`) přidat oprávnění `INTERNET`:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

---

## 3. Rozvržení obrazovky (`activity_main.xml`)

Použijeme vnější `FrameLayout` s atributem `fitsSystemWindows="true"` (pro bezpečné odsazení od systémových lišt) a dovnitř vložíme vertikální `LinearLayout` s `padding="20dp"`. Zobrazíme nadpis, dva `TextView` pro otázku a pointu vtipu, `ProgressBar` (výchozí stav `gone`) a tlačítko pro načtení dalšího vtipu.

```xml
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:fitsSystemWindows="true"
    tools:context=".MainActivity">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:orientation="vertical"
        android:padding="20dp">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginBottom="24dp"
            android:text="Programátorské vtipy"
            android:textSize="22sp"
            android:textStyle="bold" />

        <TextView
            android:id="@+id/tvSetup"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginBottom="12dp"
            android:text="Klikni na tlačítko pro načtení vtipu..."
            android:textSize="18sp"
            android:textStyle="bold" />

        <TextView
            android:id="@+id/tvDelivery"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginBottom="24dp"
            android:text=""
            android:textSize="18sp" />

        <ProgressBar
            android:id="@+id/progressBar"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center_horizontal"
            android:layout_marginBottom="16dp"
            android:visibility="gone" />

        <Button
            android:id="@+id/btnLoadJoke"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Načíst nový vtip" />

    </LinearLayout>

</FrameLayout>
```

---

## 4. Logika aplikace (`MainActivity.kt`)

V kódu využijeme veřejné API `https://v2.jokeapi.dev/joke/Programming?safe-mode&type=twopart`, které vrací JSON s poli `setup` a `delivery`.

### Kde a jak přesně probíhá komunikace s REST API?
Samotné stažení a zpracování dat ze serveru se skládá ze dvou hlavních kroků:

1. **Odeslání HTTP GET požadavku (na vlákně na pozadí):**
   ```kotlin
   val responseText = withContext(Dispatchers.IO) {
       URL(apiUrl).readText()
   }
   ```
   Funkce `URL(apiUrl).readText()` kontaktuje vzdálený server a stáhne jeho odpověď jako obyčejný text (JSON). Díky `withContext(Dispatchers.IO)` běží tento krok mimo hlavní vlákno, takže aplikace nezamrzne.

2. **Zpracování (parsování) JSON odpovědi:**
   ```kotlin
   val json = JSONObject(responseText)
   val setup = json.getString("setup")
   val delivery = json.getString("delivery")
   ```
   Třída `JSONObject` převede stažený text na strukturovaný objekt, ze kterého si jednoduše vytáhneme hodnoty podle názvů klíčů (`setup` a `delivery`) a zapíšeme je do `TextView`.

*(Všechno ostatní kolem – `lifecycleScope.launch`, `ProgressBar` a blok `try / catch / finally` – slouží k bezpečnému řízení uživatelského rozhraní a ošetření případného výpadku internetu.)*

### Kompletní kód (`MainActivity.kt`)

```kotlin
package com.example.myapp016arestapi

import android.os.Bundle
import android.view.View
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import androidx.lifecycle.lifecycleScope
import com.example.myapp016arestapi.databinding.ActivityMainBinding
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext
import org.json.JSONObject
import java.net.URL

class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding

    // Veřejné API pro programátorské vtipy (safe-mode filtruje nevhodný obsah)
    private val apiUrl = "[https://v2.jokeapi.dev/joke/Programming?safe-mode&type=twopart](https://v2.jokeapi.dev/joke/Programming?safe-mode&type=twopart)"

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Načtení nového vtipu po kliknutí na tlačítko
        binding.btnLoadJoke.setOnClickListener {
            loadJoke()
        }

        // Volitelně: načteme první vtip rovnou při spuštění aplikace
        loadJoke()
    }

    private fun loadJoke() {
        // Spustíme korutinu navázanou na životní cyklus aktivity (při zavření aplikace se sama zruší)
        lifecycleScope.launch {
            // 1. Příprava UI před stahováním (běží na hlavním vlákně)
            binding.progressBar.visibility = View.VISIBLE
            binding.btnLoadJoke.isEnabled = false

            try {
                // 2. Přepnutí na vlákno na pozadí (Dispatchers.IO) pro síťový požadavek
                val responseText = withContext(Dispatchers.IO) {
                    URL(apiUrl).readText()
                }

                // 3. Zpracování JSON odpovědi
                val json = JSONObject(responseText)
                val setup = json.getString("setup")
                val delivery = json.getString("delivery")

                // 4. Zobrazení výsledku v UI (jsme zpět na hlavním vlákně)
                binding.tvSetup.text = setup
                binding.tvDelivery.text = delivery

            } catch (e: Exception) {
                // Ošetření chyby (např. vypnutý internet nebo nedostupný server)
                binding.tvSetup.text = "Nepodařilo se načíst data."
                binding.tvDelivery.text = "Zkontroluj připojení k internetu."
                Toast.makeText(
                    this@MainActivity,
                    "Chyba připojení: ${e.localizedMessage}",
                    Toast.LENGTH_SHORT
                ).show()
            } finally {
                // 5. Blok finally se provede vždy (při úspěchu i při chybě)
                binding.progressBar.visibility = View.GONE
                binding.btnLoadJoke.isEnabled = true
            }
        }
    }
}
```

---

## 5. Alternativní API a tipy k rozšíření

- **Fakta o kočkách (`https://catfact.ninja/fact`):**
  Pokud chcete místo vtipů stahovat fakta o kočkách, stačí změnit `apiUrl` a v JSONu načíst jediné pole:
  ```kotlin
  val fact = json.getString("fact")
  binding.tvSetup.text = fact
  ```
- **Tlačítko Sdílet (volitelné rozšíření):**
  Spojte si `binding.tvSetup.text` a `binding.tvDelivery.text` do jednoho řetězce a odešlete ho pomocí `Intent.ACTION_SEND` (stejně jako v úkolu `MyApp015aIntentsDialog`).

---

> ### Jak se to dělá v praxi?
> Pro jednoduché stažení jednoho JSONu stačí vestavěné `URL` + `JSONObject`, abyste pochopili princip HTTP komunikace bez nutnosti přidávat další knihovny. V reálných velkých aplikacích (a v navazujícím projektu `MyApp016bRestApi`) se však pro komunikaci s REST API používají specializované knihovny jako **Retrofit** (s převodníkem **Gson** / **Moshi**) nebo **Ktor**, které umí JSON automaticky převádět přímo na Kotlin `data class` a řeší pokročilé funkce (hlavičky, autentizaci, časové limity).