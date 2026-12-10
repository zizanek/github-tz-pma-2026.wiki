# MyApp016bRestApi – Práce s REST API (Retrofit + Gson)

Vytvořte nový projekt (**Empty Views Activity**) s názvem `MyApp016bRestApi` (package name `com.example.myapp016brestapi`).

### Stručný úvod

V projektu `MyApp016aRestApi` jsme stahovali data „ručně“ pomocí `URL().readText()` a parsovali je přes `JSONObject`. Pro jedno jednoduché volání to stačí, ale v reálných aplikacích se používá **Retrofit** (průmyslový standard pro síťovou komunikaci na Androidu) v kombinaci s knihovnou **Gson** (automatický převod JSON ↔ Kotlin objekty).

| Vlastnost | `URL` + `JSONObject` (`016a`) | **Retrofit + Gson (`016b`)** |
| :--- | :--- | :--- |
| **Zpracování JSON** | Ručně po jednom poli (`json.getString(...)`) | **Automaticky** přímo do Kotlin `data class` |
| **Vlákna (Coroutines)** | Musíte ručně přepínat na `Dispatchers.IO` | **`suspend` funkce** v Retrofitu běží na pozadí samy |
| **Přehlednost a škálování** | Vhodné pro 1–2 jednoduché dotazy | Ideální pro desítky endpointů, parametry, hlavičky a POST požadavky |

---

## 1. Zapnutí ViewBinding a přidání knihoven (`build.gradle.kts` – Module :app)

Do sekce `android` přidejte:

```kotlin
buildFeatures {
    viewBinding = true
}
```

Do sekce `dependencies` přidejte knihovny **Retrofit** a **Gson Converter**:

```kotlin
    // Retrofit – knihovna pro volání REST API
    implementation("com.squareup.retrofit2:retrofit:3.0.0")
    // Gson Converter – automatický převod JSON na Kotlin data class
    implementation("com.squareup.retrofit2:converter-gson:3.0.0")
```

Po úpravě klikněte v horní liště na **Sync Now**.

---

## 2. Oprávnění pro internet (`AndroidManifest.xml`)

Stejně jako v předchozím projektu přidejte do `app/src/main/AndroidManifest.xml` (před značku `<application>`) oprávnění pro přístup k internetu:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

---

## 3. Datový model (`JokeResponse.kt`)

Knihovna **Gson** potřebuje vědět, jak vypadá JSON ze serveru, aby ho mohla automaticky převést na Kotlin objekt.

Když se podíváme na odpověď z `https://v2.jokeapi.dev/joke/Programming?safe-mode&type=twopart`, zajímají nás hlavně pole `setup`, `delivery` a `error`. Ostatní pole z JSONu Gson bezpečně ignoruje.

Klikněte pravým tlačítkem na balíček `com.example.myapp016brestapi` → **New** → **Kotlin Class/File** → vyberte **Data class** a pojmenujte ji `JokeResponse`:

```kotlin
package com.example.myapp016brestapi

data class JokeResponse(
    val error: Boolean,
    val category: String,
    val setup: String,
    val delivery: String
)
```

> **Pozor:** Názvy proměnných v `data class` se musí **přesně shodovat** s názvy klíčů v JSONu (jinak by bylo potřeba použít anotaci `@SerializedName("nazev_v_jsonu")`).

---

## 4. Definice API rozhraní (`JokeApiService.kt`)

V Retrofitu nepíšeme samotný kód pro otevírání HTTP spojení. Pouze v rozhraní (`interface`) **popíšeme**, jaké požadavky chceme posílat – Retrofit si zbytek vygeneruje sám.

Vytvořte nový soubor **Interface** s názvem `JokeApiService`:

```kotlin
package com.example.myapp016brestapi

import retrofit2.http.GET

interface JokeApiService {

    // Relativní cesta za základní adresou (BASE_URL)
    @GET("joke/Programming?safe-mode&type=twopart")
    suspend fun getProgrammingJoke(): JokeResponse
}
```

- **`@GET(...)`** říká, že jde o HTTP GET požadavek na danou cestu.
- **`suspend fun`** umožňuje funkci volat přímo z Coroutine (`lifecycleScope.launch`). Retrofit se sám postará o to, aby síťový požadavek běžel mimo hlavní vlákno.

---

## 5. Instance Retrofitu (`RetrofitInstance.kt`)

Abychom nevytvářeli nové připojení při každém kliknutí, vytvoříme jeden sdílený objekt (**Singleton** pomocí klíčového slova `object`).

Vytvořte nový soubor **Object** s názvem `RetrofitInstance`:

```kotlin
package com.example.myapp016brestapi

import retrofit2.Retrofit
import retrofit2.converter.gson.GsonConverterFactory

object RetrofitInstance {

    // Základní adresa serveru – VŽDY musí končit lomítkem "/"
    private const val BASE_URL = "https://v2.jokeapi.dev/"

    val api: JokeApiService by lazy {
        Retrofit.Builder()
            .baseUrl(BASE_URL)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
            .create(JokeApiService::class.java)
    }
}
```

*(Klíčové slovo `by lazy` zajistí, že se Retrofit vytvoří až ve chvíli, kdy ho aplikace poprvé skutečně potřebuje.)*

---

## 6. Rozvržení obrazovky (`activity_main.xml`)

Rozvržení je stejné jako v `MyApp016aRestApi` – vnější `FrameLayout` s `fitsSystemWindows="true"` a uvnitř vertikální `LinearLayout`.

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
            android:text="Programátorské vtipy (Retrofit)"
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

## 7. Logika aplikace (`MainActivity.kt`)

Všimněte si, jak čistá teď `MainActivity.kt` je oproti verzi `016a`:
- **Žádné `withContext(Dispatchers.IO)`** – `suspend` funkce v Retrofitu přepíná vlákno automaticky.
- **Žádné ruční `JSONObject` a `getString(...)`** – rovnou dostaneme typovaný objekt `JokeResponse` a přistupujeme k jeho vlastnostem `joke.setup` a `joke.delivery`.

```kotlin
package com.example.myapp016brestapi

import android.os.Bundle
import android.view.View
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import androidx.lifecycle.lifecycleScope
import com.example.myapp016brestapi.databinding.ActivityMainBinding
import kotlinx.coroutines.launch

class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        binding.btnLoadJoke.setOnClickListener {
            loadJoke()
        }

        // Načtení prvního vtipu hned při spuštění
        loadJoke()
    }

    private fun loadJoke() {
        lifecycleScope.launch {
            binding.progressBar.visibility = View.VISIBLE
            binding.btnLoadJoke.isEnabled = false

            try {
                // Zavolání REST API přes Retrofit (běží na pozadí, vrací rovnou Kotlin objekt)
                val joke = RetrofitInstance.api.getProgrammingJoke()

                if (!joke.error) {
                    binding.tvSetup.text = joke.setup
                    binding.tvDelivery.text = joke.delivery
                } else {
                    binding.tvSetup.text = "Server vrátil chybu."
                    binding.tvDelivery.text = ""
                }

            } catch (e: Exception) {
                binding.tvSetup.text = "Nepodařilo se načíst data."
                binding.tvDelivery.text = "Zkontroluj připojení k internetu."
                Toast.makeText(
                    this@MainActivity,
                    "Chyba: ${e.localizedMessage}",
                    Toast.LENGTH_SHORT
                ).show()
            } finally {
                binding.progressBar.visibility = View.GONE
                binding.btnLoadJoke.isEnabled = true
            }
        }
    }
}
```

---

## 8. Rozšíření: Dynamický výběr kategorie (`@Path` + `Spinner`)

Pokud chcete studentům ukázat, proč je Retrofit v praxi tak silný, rozšiřte aplikaci o výběr kategorie vtipu. Místo ručního skládání URL řetězců použijeme anotaci **`@Path`**, která vybranou hodnotu automaticky dosadí přímo do adresy požadavku.

### Krok 1: Úprava rozhraní (`JokeApiService.kt`)

Přidejte import `retrofit2.http.Path`, nahraďte v anotaci `@GET` pevnou kategorii `Programming` zástupným symbolem `{category}` a upravte metodu tak, aby kategorii přijímala jako parametr:

```kotlin
package com.example.myapp016brestapi

import retrofit2.http.GET
import retrofit2.http.Path

interface JokeApiService {

    // Místo {category} doplní Retrofit hodnotu parametru (např. "Programming", "Pun", "Misc")
    @GET("joke/{category}?safe-mode&type=twopart")
    suspend fun getJokeByCategory(
        @Path("category") category: String
    ): JokeResponse
}
```

### Krok 2: Přidání `Spinner` do rozvržení (`activity_main.xml`)

Do `LinearLayout` (například hned pod hlavní nadpis `TextView`) přidejte popisek a rozbalovací seznam `Spinner`:

```xml
<TextView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Vyber kategorii:"
    android:textSize="14sp" />

<Spinner
    android:id="@+id/spinnerCategory"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_marginBottom="20dp" />
```

### Krok 3: Napojení v `MainActivity.kt`

#### Co se v `MainActivity.kt` změnilo oproti základní verzi?
* **Seznam kategorií:** Přibyla proměnná `categories` s dostupnými kategoriemi z JokeAPI (`Programming`, `Pun`, `Misc`, `Any`).
* **Naplnění `Spinner`u v `onCreate()`:** Pomocí `ArrayAdapter` jsme propojili seznam textových řetězců s prvkem `binding.spinnerCategory`.
* **Čtení vybrané položky v `loadJoke()`:** Před spuštěním korutiny si uložíme aktuálně zvolenou kategorii přes `binding.spinnerCategory.selectedItem.toString()`.
* **Dynamické volání API:** Původní `getProgrammingJoke()` jsme nahradili voláním `getJokeByCategory(selectedCategory)`.

#### Kompletní kód (`MainActivity.kt`)

```kotlin
package com.example.myapp016brestapi

import android.os.Bundle
import android.view.View
import android.widget.ArrayAdapter
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import androidx.lifecycle.lifecycleScope
import com.example.myapp016brestapi.databinding.ActivityMainBinding
import kotlinx.coroutines.launch

class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding

    // Kategorie podporované JokeAPI (v safe-mode)
    private val categories = listOf("Programming", "Pun", "Misc", "Any")

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Naplnění Spinneru kategoriemi
        val adapter = ArrayAdapter(
            this,
            android.R.layout.simple_spinner_dropdown_item,
            categories
        )
        binding.spinnerCategory.adapter = adapter

        binding.btnLoadJoke.setOnClickListener {
            loadJoke()
        }

        loadJoke()
    }

    private fun loadJoke() {
        // Získání aktuálně vybrané kategorie ze Spinneru
        val selectedCategory = binding.spinnerCategory.selectedItem.toString()

        lifecycleScope.launch {
            binding.progressBar.visibility = View.VISIBLE
            binding.btnLoadJoke.isEnabled = false

            try {
                // Volání Retrofitu s vybranou kategorií
                val joke = RetrofitInstance.api.getJokeByCategory(selectedCategory)

                if (!joke.error) {
                    binding.tvSetup.text = joke.setup
                    binding.tvDelivery.text = joke.delivery
                } else {
                    binding.tvSetup.text = "Server vrátil chybu."
                    binding.tvDelivery.text = ""
                }

            } catch (e: Exception) {
                binding.tvSetup.text = "Nepodařilo se načíst data."
                binding.tvDelivery.text = "Zkontroluj připojení k internetu."
                Toast.makeText(
                    this@MainActivity,
                    "Chyba: ${e.localizedMessage}",
                    Toast.LENGTH_SHORT
                ).show()
            } finally {
                binding.progressBar.visibility = View.GONE
                binding.btnLoadJoke.isEnabled = true
            }
        }
    }
}
```