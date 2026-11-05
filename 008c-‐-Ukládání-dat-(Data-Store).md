# Úkol 008 (Část B): Ukládání přes DataStore a neblokování UI

V první části jsme viděli, jak snadné je zablokovat aplikaci, pokud náročnější operace provádíme synchronně. Ve druhé verzi (`MyApp008bDataStore`) tento problém vyřešíme.

Použijeme moderní **Jetpack DataStore**, který nás přímo nutí používat tzv. **Coroutines** (asynchronní programování). Práce s úložištěm se tak přesune na vlákno na pozadí. Abychom uživateli ukázali, že aplikace "pracuje", zobrazíme během ukládání točící se načítací kolečko (`ProgressBar`).

Na závěr využijeme **Snackbar** – moderní vyskakovací lištu, která na rozdíl od Toastu umožňuje interakci (přidáme tlačítko Zpět).

## Krok 1: Přidání knihoven a ViewBindingu

Otevřete soubor `build.gradle.kts (Module :app)`.

1. Povolte ViewBinding.
2. Do sekce `dependencies` přidejte knihovnu pro DataStore.

```kotlin
android {
    // ...
    buildFeatures {
        viewBinding = true
    }
}

dependencies {
    // ...
    // Knihovna pro Preferences DataStore
    implementation("androidx.datastore:datastore-preferences:1.0.0")
}
```

*Klikněte na **Sync Now**.*

## Krok 2: Příprava kontejneru (MainActivity)

Stejně jako v první části potřebujeme připravit `MainActivity`, aby sloužila jako prázdná obálka pro náš Fragment.

**1. `res/layout/activity_main.xml`:**

```xml
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/fragmentContainer"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

**2. `MainActivity.kt`:**

```kotlin
package com.example.myapp008bdatastore

import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        if (savedInstanceState == null) {
            supportFragmentManager.beginTransaction()
                .replace(R.id.fragmentContainer, SettingsFragment())
                .commit()
        }
    }
}
```

## Krok 3: Vzhled s ProgressBar (`fragment_settings.xml`)

Vzhled je téměř identický, ale přidáváme zpět `ProgressBar`. Všimněte si parametru `android:visibility="invisible"` – kolečko je na začátku schované, ukážeme ho až z kódu po kliknutí na tlačítko.

**Proč používáme CoordinatorLayout?**
*Běžné layouty (jako LinearLayout nebo ConstraintLayout) jsou "hloupé" obálky – jen poskládají prvky na obrazovku. `CoordinatorLayout` je ale "chytrý" obal navržený přímo pro Material Design komponenty. Zajišťuje, aby se prvky na obrazovce navzájem nepletly a uměly spolu reagovat. Právě díky němu náš Snackbar na konci plynule vyjede ze spodní hrany (místo aby se tam jen trhaně objevil), nepřekryje nám navigační prvky a uživatel ho může prstem plynule odhodit do strany (tzv. swipe-to-dismiss).*

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.coordinatorlayout.widget.CoordinatorLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <LinearLayout android:layout_height="wrap_content" android:layout_width="match_parent" android:orientation="vertical" android:padding="24dp">

        <TextView android:layout_height="wrap_content" android:layout_marginBottom="16dp" android:layout_width="wrap_content" android:text="Herní profil" android:textSize="24sp" android:textStyle="bold"/>

        <EditText android:hint="Zadej herní přezdívku" android:id="@+id/etNickname" android:layout_height="wrap_content" android:layout_marginBottom="16dp" android:layout_width="match_parent"/>

        <com.google.android.material.switchmaterial.SwitchMaterial
            android:id="@+id/switchHardcoreMode"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Zapnout Hardcore režim"
            android:layout_marginBottom="24dp"/>

        <Button android:id="@+id/btnSave" android:layout_height="wrap_content" android:layout_width="match_parent" android:text="Uložit (DataStore)"/>

        <!-- Načítací kolečko je defaultně neviditelné -->
        <ProgressBar android:id="@+id/progressBar" android:visibility="invisible" android:layout_gravity="center" android:layout_height="wrap_content" android:layout_marginTop="32dp" android:layout_width="wrap_content"/>

    </LinearLayout>

</androidx.coordinatorlayout.widget.CoordinatorLayout>
```

## Krok 4: Zápis přes DataStore (`SettingsFragment.kt`)

Zde přichází ta hlavní magie. Zápis i čtení probíhá uvnitř bloku `lifecycleScope.launch`, což zajistí, že se operace přesunou na pozadí a nezablokují naši aplikaci. K simulaci dlouhé práce nyní použijeme `delay(3000)`, které obrazovku neuspí.

```kotlin
package com.example.myapp008bdatastore

import android.content.Context
import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import android.widget.Toast
import androidx.datastore.preferences.core.booleanPreferencesKey
import androidx.datastore.preferences.core.edit
import androidx.datastore.preferences.core.stringPreferencesKey
import androidx.datastore.preferences.preferencesDataStore
import androidx.fragment.app.Fragment
import androidx.lifecycle.lifecycleScope
import com.example.myapp008bdatastore.databinding.FragmentSettingsBinding
import com.google.android.material.snackbar.Snackbar
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.launch

// 1. Vytvoření instance DataStore na úrovni souboru (tzv. top-level)
val Context.dataStore by preferencesDataStore(name = "gamer_profile")

class SettingsFragment : Fragment() {

    private var _binding: FragmentSettingsBinding? = null
    private val binding get() = _binding!!

    // 2. Definice klíčů (DataStore je na rozdíl od SharedPreferences typově bezpečný)
    private val NICKNAME_KEY = stringPreferencesKey("NICKNAME")
    private val HARDCORE_KEY = booleanPreferencesKey("HARDCORE")

    override fun onCreateView(
        inflater: LayoutInflater, container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View {
        _binding = FragmentSettingsBinding.inflate(inflater, container, false)
        return binding.root
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        // 3. Načtení dat (Asynchronně přes Coroutines a Flow)
        viewLifecycleOwner.lifecycleScope.launch {
            val preferences = requireContext().dataStore.data.first()
            binding.etNickname.setText(preferences[NICKNAME_KEY] ?: "")
            binding.switchHardcoreMode.isChecked = preferences[HARDCORE_KEY] ?: false
        }

        // 4. Reakce na kliknutí tlačítka Uložit
        binding.btnSave.setOnClickListener {
            val currentName = binding.etNickname.text.toString()
            val currentHardcore = binding.switchHardcoreMode.isChecked

            // Spuštění asynchronní práce na pozadí
            viewLifecycleOwner.lifecycleScope.launch {
                // A) UX: Zobrazíme kolečko
                binding.progressBar.visibility = View.VISIBLE
                binding.btnSave.isEnabled = false // Zamezíme dvojitému kliknutí

                // B) Simulace těžké I/O operace na pomalém disku
                // Tímto odložíme práci na 3 vteřiny, ale HLAVNÍ VLÁKNO ZŮSTÁVÁ VOLNÉ!
                delay(3000)

                // C) Samotný asynchronní zápis do DataStore
                requireContext().dataStore.edit { prefs ->
                    prefs[NICKNAME_KEY] = currentName
                    prefs[HARDCORE_KEY] = currentHardcore
                }

                // D) UX: Skryjeme kolečko a zapneme zpět tlačítko
                binding.progressBar.visibility = View.INVISIBLE
                binding.btnSave.isEnabled = true

                // E) Zobrazení Snackbaru s interaktivním tlačítkem
                Snackbar.make(binding.root, "Uloženo moderní cestou", Snackbar.LENGTH_LONG)
                    .setAction("Zpět") {
                        // Ukázka interakce - zde by se v reálu přepsala data, my si pro ukázku zobrazíme Toast
                        Toast.makeText(requireContext(), "Akce vrácena zpět!", Toast.LENGTH_SHORT).show()
                    }
                    .show()
            }
        }
    }

    override fun onDestroyView() {
        super.onDestroyView()
        _binding = null
    }
}
```

### Co si zkusit při spuštění aplikace?

1. Spusťte aplikaci a zadejte jméno.
2. Klikněte na tlačítko "Uložit". Objeví se točící kolečko.
3. **Zkuste okamžitě kliknout na přepínač "Zapnout Hardcore režim".** Funguje to! Aplikace je krásně plynulá, kolečko se točí a systém reaguje na vaše dotyky. To vše díky tomu, že těžká práce (`delay` a `edit`) běží asynchronně.
4. Všimněte si vyskakovacího Snackbaru – zkuste v něm kliknout na tlačítko "Zpět" a uvidíte, jak Snackbar dokáže ovlivnit aplikaci (na rozdíl od starého Toastu).

---

### Shrnutí: Proč je DataStore lepší a co jsme se naučili?

V této ukázce jsme si prakticky ověřili, jak asynchronní přístup mění uživatelský zážitek:

1. **Responzivní UI:** Díky Kotlin Coroutines (blok `lifecycleScope.launch`) běží zdržení (`delay`) i samotný zápis dat na pozadí. Hlavní vlákno zůstalo volné, takže aplikace po celou dobu reagovala na klikání (přepínač) a plynule překreslovala načítací kolečko.
2. **Bezpečnější kód:** DataStore nás nutí definovat přesný datový typ klíče (např. `stringPreferencesKey`). Tím se vyhneme chybám ze starých SharedPreferences, kdy bychom do jména omylem uložili třeba číslo a aplikace by následně spadla.
3. **Správné UX návyky:** Vyzkoušeli jsme si profesionální přístup k uživatelskému rozhraní – zablokovali jsme tlačítko proti vícenásobnému kliknutí, navázali zobrazení/skrytí načítacího kolečka na reálný začátek a konec operace a použili moderní komponentu Snackbar s možností interakce.