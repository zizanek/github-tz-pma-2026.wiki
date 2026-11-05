# Úkol 008 (Část A): Ukládání pomocí SharedPreferences a zablokování aplikace

V této první verzi aplikace (`MyApp008aSharedPref`) si vytvoříme jednoduchý herní profil. Data uložíme tradiční, starší cestou pomocí **SharedPreferences**.

Zároveň si ukážeme, proč se tento způsob nehodí pro ukládání velkého množství dat – úmyslně aplikaci "uspíme", abychom viděli, jak zablokování hlavního vlákna celou aplikaci zasekne a ta přestane reagovat na dotyk. O výsledku uživatele informujeme pomocí klasické bubliny **Toast**.

---

## Krok 0: Příprava hlavní obálky (MainActivity)

Při založení projektu vygeneruje Android Studio výchozí obrazovku s textem "Hello World". My tento text smažeme a vytvoříme místo něj prázdný prostor (kontejner), do kterého budeme vkládat naše Fragmenty.

**1. Úprava `res/layout/activity_main.xml`:**
Smažte původní kód a vložte tento jednoduchý `FrameLayout`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/fragmentContainer"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

**2. Úprava `MainActivity.kt`:**
V kódu zajistíme, aby se hned po spuštění vložil do prázdného kontejneru náš nový `SettingsFragment` (který vytvoříme v následujících krocích).

```kotlin
package com.example.myapp008asharedpref // Zkontrolujte svůj balíček!

import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // Pokud se aplikace zapíná poprvé, načteme SettingsFragment
        if (savedInstanceState == null) {
            supportFragmentManager.beginTransaction()
                .replace(R.id.fragmentContainer, SettingsFragment())
                .commit()
        }
    }
}
```

---

## Krok 1: Příprava ViewBindingu

Otevřete soubor `build.gradle.kts (Module :app)` a do bloku `android { ... }` přidejte povolení pro ViewBinding:

```kotlin
buildFeatures {
    viewBinding = true
}
```

*Nezapomeňte kliknout na **Sync Now** v pravém horním rohu.*

---

## Krok 2: Vytvoření XML Layoutu (`fragment_settings.xml`)

Pro tuto obrazovku použijeme `CoordinatorLayout`. V této první verzi to ještě není nutné, ale připravíme si tak půdu pro druhou verzi aplikace, kde `CoordinatorLayout` zajistí správné zobrazení Snackbaru.

Vytvořte si Fragment (`SettingsFragment`) a jeho XML soubor upravte takto:

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.coordinatorlayout.widget.CoordinatorLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <!-- Hlavní obsah zarovnáme lineárně pod sebe -->
    <LinearLayout android:layout_height="wrap_content" android:layout_width="match_parent" android:orientation="vertical" android:padding="24dp">

        <TextView android:layout_height="wrap_content" android:layout_marginBottom="16dp" android:layout_width="wrap_content" android:text="Herní profil" android:textSize="24sp" android:textStyle="bold"/>

        <EditText android:hint="Zadej herní přezdívku" android:id="@+id/etNickname" android:layout_height="wrap_content" android:layout_marginBottom="16dp" android:layout_width="match_parent"/>

        <com.google.android.material.switchmaterial.SwitchMaterial
            android:id="@+id/switchHardcoreMode"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Zapnout Hardcore režim"
            android:layout_marginBottom="24dp"/>

        <Button android:id="@+id/btnSave" android:layout_height="wrap_content" android:layout_width="match_parent" android:text="Uložit (Stará metoda)"/>

    </LinearLayout>

</androidx.coordinatorlayout.widget.CoordinatorLayout>
```

---

## Krok 3: Logika a uložení dat (`SettingsFragment.kt`)

Nyní propojíme vzhled s kódem. Při otevírání Fragmentu data načteme. Po kliknutí na tlačítko "Uložit" nejprve uměle uspíme hlavní vlákno pomocí `Thread.sleep(3000)`, následně data uložíme přes `SharedPreferences` a zobrazíme uživateli `Toast`.

```kotlin
package com.example.myapp008asharedpref

import android.content.Context
import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import android.widget.Toast
import androidx.fragment.app.Fragment
import com.example.myapp008asharedpref.databinding.FragmentSettingsBinding

class SettingsFragment : Fragment() {

    private var _binding: FragmentSettingsBinding? = null
    private val binding get() = _binding!!

    override fun onCreateView(
        inflater: LayoutInflater, container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View {
        _binding = FragmentSettingsBinding.inflate(inflater, container, false)
        return binding.root
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        // 1. Získání SharedPreferences (Vytvoří "trezor" s názvem GamerProfile)
        val sharedPref = requireActivity().getSharedPreferences("GamerProfile", Context.MODE_PRIVATE)

        // 2. Načtení uložených dat ihned po otevření obrazovky (výchozí hodnoty jsou prázdné)
        val savedName = sharedPref.getString("NICKNAME", "")
        val isHardcore = sharedPref.getBoolean("HARDCORE", false)

        // Propsání načtených dat do UI
        binding.etNickname.setText(savedName)
        binding.switchHardcoreMode.isChecked = isHardcore

        // 3. Reakce na kliknutí tlačítka Uložit
        binding.btnSave.setOnClickListener {
            val currentName = binding.etNickname.text.toString()
            val currentHardcore = binding.switchHardcoreMode.isChecked

            // Příprava dat k zápisu
            val editor = sharedPref.edit()
            editor.putString("NICKNAME", currentName)
            editor.putBoolean("HARDCORE", currentHardcore)

            // --- SIMULACE PROBLÉMU: Zablokování UI ---
            // Metoda commit() ukládá data na disk synchronně. Uložení dvou slov
            // by bylo bleskové. My zde ale uspáním vlákna simulujeme situaci,
            // jako by metoda commit() právě ukládala 10 MB soubor
            // nebo zápis probíhal na pomalé úložiště staršího telefonu.
            // VŠIMNĚTE SI: Tlačítko sice vizuálně normálně "odcvakne" (díky
            // samostatnému grafickému vláknu), ale aplikace jako taková zamrzne!
            // Zkuste hned po kliknutí přepnout Switch - nepůjde to, aplikace je hluchá.
            Thread.sleep(3000)
            editor.commit() // Skutečný synchronní zápis

            // Zobrazení Toast notifikace (Jednoduchá bublina, na kterou nejde kliknout)
            Toast.makeText(requireContext(), "Uloženo starou cestou", Toast.LENGTH_SHORT).show()
        }
    }

    override fun onDestroyView() {
        super.onDestroyView()
        _binding = null
    }
}
```

---

### Co si zkusit při spuštění aplikace?

1. Spusťte aplikaci a zadejte jméno.
2. Klikněte na tlačítko "Uložit".
3. **Okamžitě zkuste kliknout na přepínač "Zapnout Hardcore režim".** Všimněte si, že aplikace je na 3 sekundy úplně "hluchá" a nereaguje. Až poté vyskočí Toast a zablokované kliknutí se opožděně provede. Přesně to se stane, když těžké operace neřešíte na pozadí!
4. "Sestřelte" aplikaci v telefonu (vyhoďte ji z naposledy spuštěných), zapněte ji znovu a ověřte, že jméno zůstalo načtené.


### Shrnutí: Proč se aplikace zasekla a co to znamená?

V naší ukázce jsme použili metodu `commit()`, která data ukládá **synchronně**. To znamená, že aplikace se zastaví a natvrdo čeká na dokončení fyzického zápisu na disk, než spustí jakýkoliv další kód. 

Když ukládáme jen dvě krátká slova, zápis trvá zlomek milisekundy a prošlo by to bez povšimnutí. My jsme ale pomocí příkazu `Thread.sleep(3000)` nasimulovali situaci, jako by metoda `commit()` právě zpracovávala:
* Obrovské množství dat (např. 10 MB JSON soubor nebo obrázek).
* Zápis na pomalejší úložiště staršího telefou.

Výsledkem je, že se zablokuje **hlavní vlákno (UI thread)** – to jediné místo v telefonu, které se stará o překreslování displeje a snímání dotyků. Aplikace na několik vteřin úplně zamrzne, tlačítko zůstane viset v zamáčknutém stavu a uživatel si myslí, že aplikace spadla.

*(Poznámka pro zvídavé: SharedPreferences sice nabízí i asynchronní metodu `apply()`, ta ale neřeší problém s blokováním vlákna při načítání dat a u větších dat může způsobit vynucené ukončení aplikace systémem).*

**Závěr:** Dokázali jsme si, že náročnější práce s úložištěm (I/O operace) nepatří na hlavní vlákno. Jak to udělat správně, bezpečně a moderně, si ukážeme v Části B pomocí **Jetpack DataStore**!