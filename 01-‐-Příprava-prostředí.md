# První kroky v Android Studiu: Instalace, pojmy a první projekt

Tento návod slouží pro rychlou orientaci v prostředí Android Studia, vysvětlení základních pojmů a zprovoznění první funkční aplikace.

---

## 1. Základní pojmy: IDE vs. SDK vs. AVD vs. Gradle

Před začátkem vývoje je nutné rozlišovat základní součásti celého ekosystému:

* **Android Studio (IDE):** Samotný program / vývojové prostředí od Googlu postavené na platformě IntelliJ IDEA. Slouží k psaní kódu, návrhu grafiky a ladění chyb.
* **Android SDK (Software Development Kit):** Balík nástrojů, překladačů a systémových knihoven Androidu. Bez SDK počítač nerozumí kódu Androidu a nedokáže aplikaci zkompilovat do balíčku `.apk`. Standardně leží v uživatelském profilu systému (`AppData/Local/Android/Sdk`).
* **AVD (Android Virtual Device):** Emulátor – virtuální telefon běžící přímo v okně na počítači. K běhu vyžaduje stažený systémový obraz (System Image) z SDK. Pokud je na PC nedostatek paměti RAM, lze emulátor nahradit fyzickým telefonem připojeným přes USB kabel s povoleným *Ladením USB*.
* **Gradle a složka `.gradle`:** Automatizační nástroj pro sestavování projektů (Build System). Má na starosti stahování externích knihoven z internetu, kompilaci kódu a zabalení všech prostředků do výsledné aplikace. 
  * Složka `.gradle` v domovském adresáři uživatele (`C:\Users\<Uzivatel>\.gradle`) slouží jako centrální mezipaměť (cache). Ukládají se sem všechny jednou stažené knihovny a verze Gradle wrapperu, aby se při každém novém sestavení nemusely stahovat ze sítě znovu.

---

## 2. Doporučené nastavení emulátoru v učebně

Při vytváření virtuálního zařízení v **Device Manageru** je doporučeno následující nastavení z důvodu stability a šetření systémových prostředků:

1. **Hardware profil:** Je doporučeno zvolit **Pixel 7a** nebo **Pixel 8** (pro slabší počítače **Small Phone**). Profilu *Medium Phone* je vhodné se vyhnout z důvodu častého zasekávání.
2. **System Image (Verze Androidu):** Je doporučeno zvolit stabilní vydání, např. **API 34 (Android 14)** nebo **API 35 (Android 15)**. Experimentální náhledové verze (např. *CinnamonBun*) by neměly být používány.
3. **Services:** Je doporučeno přepnout na **Google APIs** (namísto *Google Play Store*). Emulátor bez obchodu Play Store na pozadí neaktualizuje aplikace a spotřebovává výrazně méně paměti RAM.

---

## 3. Založení nového projektu

1. Na úvodní obrazovce se zvolí **New Project**.
2. V sekci *Phone and large screens* se vybere šablona **Empty Views Activity** (pro klasickou výuku pracující s vizuálním XML návrhářem a logikou v Kotlinu).
3. V dalším kroku se zvolí název projektu a jako jazyk se nastaví **Kotlin**.

> **Tip pro promítání a čitelnost:**
> Barevný motiv lze přepnout v nabídce **Settings (Ctrl+Alt+S) → Appearance & Behavior → Appearance → Theme: Light**.  
> Zvětšení textu kolečkem myši lze povolit v **Settings → Editor → General → Change font size with Ctrl+Mouse Wheel in Editor**.

---

## 4. Testovací projekt: Minihra „Uhodni číslo (1 až 100)“

Ukázkový projekt demonstruje propojení grafického rozhraní (XML) s logikou (Kotlin), zpracování uživatelského vstupu, přetypování a větvení kódu.

### Krok 1: Vzhled rozhraní (`res/layout/activity_main.xml`)

Veškerý kód v souboru se nahradí tímto zápisem:

    <?xml version="1.0" encoding="utf-8"?>
    <androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:app="http://schemas.android.com/apk/res-auto"
        xmlns:tools="http://schemas.android.com/tools"
        android:id="@+id/main"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:padding="24dp"
        tools:context=".MainActivity">

        <TextView
            android:id="@+id/textTitle"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Myslím si číslo od 1 do 100"
            android:textSize="22sp"
            android:textStyle="bold"
            app:layout_constraintBottom_toTopOf="@id/editGuess"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="parent"
            app:layout_constraintVertical_chainStyle="packed" />

        <EditText
            android:id="@+id/editGuess"
            android:layout_width="160dp"
            android:layout_height="wrap_content"
            android:layout_marginVertical="16dp"
            android:gravity="center"
            android:hint="Tvůj tip"
            android:inputType="number"
            android:maxLength="3"
            android:textSize="26sp"
            app:layout_constraintBottom_toTopOf="@id/btnSubmit"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@id/textTitle" />

        <Button
            android:id="@+id/btnSubmit"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:paddingHorizontal="32dp"
            android:text="Tipnout"
            android:textSize="18sp"
            app:layout_constraintBottom_toTopOf="@id/textResult"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@id/editGuess" />

        <TextView
            android:id="@+id/textResult"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="24dp"
            android:text="Zadej číslo a zkus štěstí!"
            android:textSize="20sp"
            app:layout_constraintBottom_toTopOf="@id/textAttempts"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@id/btnSubmit" />

        <TextView
            android:id="@+id/textAttempts"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:text="Počet pokusů: 0"
            android:textColor="#757575"
            android:textSize="16sp"
            app:layout_constraintBottom_toBottomOf="parent"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@id/textResult" />

    </androidx.constraintlayout.widget.ConstraintLayout>

---

### Krok 2: Logika aplikace (`MainActivity.kt`)

Je nutné zkontrolovat první řádek balíčku (`package ...`), aby odpovídal danému projektu, a zbytek souboru se nahradí:

    package com.example.myapp001

    import android.graphics.Color
    import android.os.Bundle
    import android.view.inputmethod.InputMethodManager
    import android.widget.Button
    import android.widget.EditText
    import android.widget.TextView
    import androidx.activity.enableEdgeToEdge
    import androidx.appcompat.app.AppCompatActivity
    import androidx.core.view.ViewCompat
    import androidx.core.view.WindowInsetsCompat
    import kotlin.random.Random

    class MainActivity : AppCompatActivity() {

        private var secretNumber = Random.nextInt(1, 101)
        private var attempts = 0
        private var gameOver = false

        override fun onCreate(savedInstanceState: Bundle?) {
            super.onCreate(savedInstanceState)
            enableEdgeToEdge()
            setContentView(R.layout.activity_main)

            // Ošetření systémových lišt (status bar / navigační lišta)
            ViewCompat.setOnApplyWindowInsetsListener(findViewById(R.id.main)) { v, insets ->
                val systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars())
                v.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom)
                insets
            }

            // Vazba na prvky definované v XML
            val editGuess = findViewById<EditText>(R.id.editGuess)
            val btnSubmit = findViewById<Button>(R.id.btnSubmit)
            val textResult = findViewById<TextView>(R.id.textResult)
            val textAttempts = findViewById<TextView>(R.id.textAttempts)

            btnSubmit.setOnClickListener {
                // Restart hry po uhodnutí
                if (gameOver) {
                    secretNumber = Random.nextInt(1, 101)
                    attempts = 0
                    gameOver = false
                    btnSubmit.text = "Tipnout"
                    textResult.text = "Nová hra! Zadej číslo od 1 do 100."
                    textResult.setTextColor(Color.DKGRAY)
                    textAttempts.text = "Počet pokusů: 0"
                    editGuess.text.clear()
                    return@setOnClickListener
                }

                // Skrytí softwarové klávesnice po odeslání tipu
                val imm = getSystemService(INPUT_METHOD_SERVICE) as InputMethodManager
                imm.hideSoftInputFromWindow(editGuess.windowToken, 0)

                val guess = editGuess.text.toString().toIntOrNull()

                // Ošetření prázdného nebo neplatného vstupu
                if (guess == null || guess !in 1..100) {
                    textResult.text = "Zadej platné číslo mezi 1 a 100!"
                    textResult.setTextColor(Color.RED)
                    return@setOnClickListener
                }

                attempts++
                textAttempts.text = "Počet pokusů: $attempts"

                // Logika vyhodnocení
                when {
                    guess < secretNumber -> {
                        textResult.text = "PŘIDEJ! Moje číslo je VĚTŠÍ ⬆️"
                        textResult.setTextColor(Color.rgb(33, 150, 243))
                    }
                    guess > secretNumber -> {
                        textResult.text = "UBER! Moje číslo je MENŠÍ ⬇️"
                        textResult.setTextColor(Color.rgb(255, 152, 0))
                    }
                    else -> {
                        textResult.text = "TREFIL JSI TO! 🎉 ($secretNumber)"
                        textResult.setTextColor(Color.rgb(76, 175, 80))
                        btnSubmit.text = "Hrát znovu"
                        gameOver = true
                    }
                }

                editGuess.text.clear()
            }
        }
    }

---

## 5. Spuštění projektu

1. V horní nástrojové liště se zkontroluje, zda je v rozbalovacím menu vybráno vytvořené zařízení (AVD) nebo připojený fyzický telefon.
2. Klikne se na zelené tlačítko **Run 'app'** (zelená šipka Play).
3. Spustí se emulátor, Gradle sestaví aplikaci a automaticky ji nainstaluje na obrazovku.