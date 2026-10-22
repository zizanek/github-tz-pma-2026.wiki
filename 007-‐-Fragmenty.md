# Aplikace s Fragmenty: Přepínání obrazovek

V tomto tutoriálu si společně vytvoříme jednoduchou aplikaci. Naším cílem je mít jednu hlavní Aktivitu se dvěma tlačítky, která budou dynamicky přepínat obsah (zobrazovat dva různé prázdné Fragmenty) ve vymezeném prostoru na displeji.

## Krok 1: Příprava hlavní obrazovky (`activity_main.xml`)

Naše hlavní Aktivita už nebude sloužit k zobrazení celého obsahu, ale stane se z ní "řídící panel". Bude obsahovat dvě tlačítka pro navigaci a jeden speciální kontejner, do kterého budeme vkládat naše Fragmenty.

Otevřete soubor `activity_main.xml` a vložte do něj následující kód. Jako kontejner pro fragmenty používáme moderní komponentu **`FragmentContainerView`**:

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout 
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <LinearLayout 
        android:id="@+id/linearLayout" 
        android:layout_height="wrap_content" 
        android:layout_width="match_parent" 
        android:orientation="horizontal" 
        app:layout_constraintEnd_toEndOf="parent" 
        app:layout_constraintStart_toStartOf="parent" 
        app:layout_constraintTop_toTopOf="parent">

        <Button 
            android:id="@+id/btnFragmentA" 
            android:layout_height="wrap_content" 
            android:layout_margin="8dp" 
            android:layout_weight="1" 
            android:layout_width="0dp" 
            android:text="Zobrazit Fragment A"/>

        <Button 
            android:id="@+id/btnFragmentB" 
            android:layout_height="wrap_content" 
            android:layout_margin="8dp" 
            android:layout_weight="1" 
            android:layout_width="0dp" 
            android:text="Zobrazit Fragment B"/>
    </LinearLayout>

    <!-- Zde se budou dynamicky zobrazovat naše Fragmenty -->
    <androidx.fragment.app.FragmentContainerView
        android:id="@+id/fragmentContainer"
        android:layout_width="0dp"
        android:layout_height="0dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/linearLayout" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

## Krok 2: Vytvoření prázdných Fragmentů

Nyní potřebujeme vytvořit samotné Fragmenty, které se budou v našem kontejneru střídat. 

1. V levém panelu Android Studia klikněte pravým tlačítkem na složku s vaším balíčkem (tam, kde je `MainActivity`).
2. Zvolte **New -> Fragment -> Fragment (Blank)**.
3. První fragment pojmenujte `FragmentA` (layout se automaticky pojmenuje `fragment_a`).
4. Postup zopakujte a vytvořte druhý fragment s názvem `FragmentB`.

### Očištění vygenerovaného kódu
Android Studio vygeneruje pro nový Fragment spoustu pomocného kódu (tzv. boilerplate), který pro naše základní použití není potřeba a zbytečně by vás mátl. **Otevřete si `FragmentA.kt` a smažte z něj vše kromě tohoto nutného základu:**

```kotlin
package com.example.vaseslozka // Zkontrolujte si svůj název balíčku!

import android.os.Bundle
import androidx.fragment.app.Fragment
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup

class FragmentA : Fragment() {

    // Nejdůležitější metoda Fragmentu - zde se propojuje Kotlin kód s XML vzhledem
    override fun onCreateView(
        inflater: LayoutInflater, container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View? {
        // "Nafoukne" (zobrazí) layout pro tento fragment
        return inflater.inflate(R.layout.fragment_a, container, false)
    }
}
```
*To samé proveďte i pro `FragmentB.kt`.*

### Rozlišení Fragmentů
Abychom po spuštění poznali, jaký Fragment právě vidíme, otevřete si jejich vzhledy (`fragment_a.xml` a `fragment_b.xml`). Místo vygenerovaného `FrameLayoutu` můžete použít klasický `ConstraintLayout` nebo jen upravit existující `TextView` uprostřed.

Pro **`fragment_a.xml`**:
* Změňte text na: "Toto je Fragment A"
* Změňte velikost textu (textSize) na např. `24sp`
* Volitelně změňte barvu pozadí (`android:background="#FFCDD2"`), abyste změnu ihned vizuálně poznali.

Pro **`fragment_b.xml`**:
* Změňte text na: "Toto je Fragment B"
* Změňte barvu pozadí (např. na modrou `#BBDEFB`).

## Krok 3: Přepínání fragmentů v MainActivity (ViewBinding)

Aby naše tlačítka fungovala a dokázala měnit obsah obrazovky, musíme je oživit v `MainActivity`. K propojení kódu a vzhledu opět využijeme **ViewBinding**, přesně jak jsme zvyklí.

Při práci s fragmenty využíváme tzv. **`FragmentManager`** (správce fragmentů). Ten funguje jako takový "režisér" – říkáme mu, jaký fragment má vzít a do jakého kontejneru na obrazovce ho má vložit.

Otevřete `MainActivity.kt` a upravte jej následovně:

- kód bude doplněn po hodině

```kotlin
package com.example.vaseslozka // Nezapomeňte zkontrolovat svůj název balíčku!

import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import com.example.vaseslozka.databinding.ActivityMainBinding

class MainActivity : AppCompatActivity() {

    // 1. Deklarace ViewBindingu
    private lateinit var binding: ActivityMainBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        
        // 2. Inicializace ViewBindingu
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // (Volitelné) Zobrazení výchozího fragmentu po spuštění aplikace
        // Pokud toto vynecháte, bude kontejner po zapnutí aplikace prázdný
        if (savedInstanceState == null) {
            supportFragmentManager.beginTransaction()
                .replace(R.id.fragmentContainer, FragmentA())
                .commit()
        }

        // 3. Nastavení kliknutí na první tlačítko
        binding.btnFragmentA.setOnClickListener {
            supportFragmentManager.beginTransaction()
                .replace(R.id.fragmentContainer, FragmentA()) // Vymění obsah kontejneru za FragmentA
                .commit() // Potvrdí a provede změnu
        }

        // 4. Nastavení kliknutí na druhé tlačítko
        binding.btnFragmentB.setOnClickListener {
            supportFragmentManager.beginTransaction()
                .replace(R.id.fragmentContainer, FragmentB()) // Vymění obsah kontejneru za FragmentB
                .commit() // Potvrdí a provede změnu
        }
    }
}
```

### Co se v kódu děje?

Pokaždé, když chceme na obrazovce změnit fragment, musíme zahájit takzvanou **transakci** (`beginTransaction`). 
1. Pomocí metody **`replace()`** řekneme: *"Vezmi prvek s ID `fragmentContainer` a nahraď všechno, co v něm aktuálně je, novou instancí `FragmentA()` (nebo `FragmentB()`)."*
2. Transakce se neprovede hned. Aby se změny na obrazovce skutečně projevily, musíme to na konci potvrdit metodou **`commit()`**.

