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
        ViewCompat.setOnApplyWindowInsetsListener(binding.main) { v, insets ->
            val systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars())
            v.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom)
            insets
        }
    }
}

```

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