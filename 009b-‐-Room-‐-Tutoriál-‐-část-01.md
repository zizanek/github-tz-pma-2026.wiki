## 0) příprava pro viewBinding

```kotlin
buildFeatures {
        viewBinding = true
}
```

```kotlin
class MainActivity : AppCompatActivity() {

    // 1. Deklarace bindingu na úrovni třídy, aby byl přístupný i v jiných metodách
    private lateinit var binding: ActivityMainBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()

        // 2. Inicializace (nafouknutí) layoutu přes ViewBinding
        binding = ActivityMainBinding.inflate(layoutInflater)

        // 3. Zobrazení kořenového elementu (místo původního R.layout.activity_main)
        setContentView(binding.root)

        // 4. Využití bindingu i pro EdgeToEdge insets (místo findViewById(R.id.main) použijeme binding.main)
        ViewCompat.setOnApplyWindowInsetsListener(binding.root) { v, insets ->
            val systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars())
            v.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom)
            insets
        }
    }
}

```

## 1) Nově: Databázová vrstva aplikace – Gradle soubory


Dokumentace:
- https://developer.android.com/training/data-storage/room
- https://kotlinlang.org/docs/ksp-overview.html

### a. `gradle/libs.versions.toml`

libs.versions.toml – konfigurační soubor Gradlu, který slouží k centrální správě verzí knihoven a pluginů (tzv. _Version Catalog_).

- [versions] – definuje verze knihoven a pluginů.
- [libraries] – definuje používané knihovny.
- [plugins] – definuje Gradle pluginy.

**Výhoda:** Verze spravujeme na jednom místě a v souborech `build.gradle.kts` na ně odkazujeme pomocí `libs`.


Do sekce `[versions]` přidáme:

```toml
ksp = "2.3.13"
```

Do sekce `[plugins]` přidáme:

```toml
ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }
```

### b. Projektový `build.gradle.kts`

Do bloku `plugins` přidáme:

```kotlin
alias(libs.plugins.ksp) apply false
```

- `apply false` – plugin deklarujeme, ale v kořenovém projektu ho neaktivujeme.

### c. Modulový `build.gradle.kts`

Do bloku `plugins` přidáme:

```kotlin
alias(libs.plugins.ksp)
```

Do bloku `dependencies` přidáme:

```kotlin
val room_version = "3.0.3"

implementation("androidx.room3:room3-runtime:$room_version")
ksp("androidx.room3:room3-compiler:$room_version")
```

- **KSP** – generuje kód podle anotací.
- **room3-runtime** – knihovna pro práci s databází.
- **room3-compiler** – generuje implementace databáze a DAO z anotací `@Entity`, `@Dao`, `@Database`.

### d. Synchronizace

Provedeme **Sync Project with Gradle Files**.

**Pozor:** KSP musí být v celém projektu deklarováno ve stejné verzi. Pokud je již načtena jiná verze, musíme nejprve odstranit konflikt.

### Co je KSP a proč ho Room potřebuje?

**KSP (Kotlin Symbol Processing)** je nástroj, který během kompilace pomáhá automaticky generovat programový kód.

Například u Room používáme anotace:
- `@Entity` – označuje databázovou tabulku.
- `@Dao` – označuje rozhraní pro práci s databází.
- `@Database` – označuje hlavní databázovou třídu.

#### Jak to funguje?

1. **My** napíšeme, co má databáze obsahovat a umět.
2. **KSP** prozkoumá náš Kotlin kód, najde anotace a předá informace Room Compileru.
3. **Room Compiler** podle nich automaticky vygeneruje potřebný databázový kód.

#### Proč to Room neumí sám?

Room ví, **jaký databázový kód má vytvořit**, ale pro analýzu Kotlin kódu využívá KSP.

Mohl by mít vlastní nástroj pro čtení Kotlin kódu, ale bylo by to zbytečné. KSP je univerzální nástroj, který používají i jiné knihovny.

#### Jednoduché přirovnání – stavba domu

- **My = architekt** – navrhneme, co chceme.
- **KSP = technik** – přečte projektovou dokumentaci.
- **Room Compiler = stavitel** – podle dokumentace vytvoří potřebný kód.

**Shrnutí:** Room umí generovat databázový kód, ale KSP mu pomáhá porozumět našemu Kotlin programu.

---
---

## 1) Databázová vrstva aplikace - gradle soubory

https://developer.android.com/training/data-storage/room

https://developer.android.com/training/data-storage/room#kts

https://kotlinlang.org/docs/ksp-quickstart.html#add-a-processor


Projektový `build.gradle.kts`
- přidáme: `id("com.google.devtools.ksp") version "2.0.21-1.0.27" apply false`
- Deklarujeme plugin KSP s touto verzí, ale zatím ho neaplikujeme automaticky.
```kotlin
plugins {
    alias(libs.plugins.android.application) apply false
    alias(libs.plugins.kotlin.android) apply false

    id("com.google.devtools.ksp") version "2.0.21-1.0.27" apply false
    //id("com.google.devtools.ksp") version "2.2.10-2.0.2" apply false
}
```

Modulový `build.gradle.kts`
- přidáme:
`id("com.google.devtools.ksp")`
  - KSP - Kotlin Symbol Processing – nástroj, který umožňuje generovat kód během kompilace na základě anotací.
  - Používá ho např. právě Room (generuje databázový kód z anotací `@Entity`, `@Dao`, `@Database`)
  - Bez KSP by Room nemohl vytvořit automaticky všechny třídy a implementace DAO. 

- přidáme do projektu hlavní knihovnu Room, která obsahuje:
  - všechny třídy pro práci s databází (RoomDatabase, DAO, Entity),
  - runtime logiku (vytváření připojení, migrace atd.).
```kotlin
val room_version = "2.8.3"
implementation("androidx.room:room-runtime:${room_version}")
```
 
- přidáme kompilační část Room - tzv. **annotation processor**:
  - zapne kompilátor, který generuje DAO kód
  - pomocí pluginu KSP (který jsme aktivovali výše) vezme naše anotace `@Entity` `@Dao` `@Database` a automaticky vygeneruje potřebný kód (např. implementace DAO metod)
  - bez tohoto řádku by Room nefungoval

```kotlin
ksp("androidx.room:room-compiler:$room_version")
```

#### výsledný kód

```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)

    id("com.google.devtools.ksp")
}


dependencies {
    val room_version = "2.8.3"
    implementation("androidx.room:room-runtime:${room_version}")

    ksp("androidx.room:room-compiler:$room_version")

    implementation(libs.androidx.core.ktx)
    implementation(libs.androidx.appcompat)
    implementation(libs.material)
    implementation(libs.androidx.activity)
    implementation(libs.androidx.constraintlayout)
    testImplementation(libs.junit)
    androidTestImplementation(libs.androidx.junit)
    androidTestImplementation(libs.androidx.espresso.core)
}


```

_**Po těchto krocích je potřeba provést Gradle Sync (ikonka slona) !!!**_