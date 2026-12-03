# MyApp011aImageToApp – Načtení obrázku z galerie

Vytvořte nový projekt (**Empty Views Activity**) s názvem `MyApp011aImageToApp` (package name `com.example.myapp011aimagetoapp`).

### Zadání
- Vytvořte aplikaci, která načte obrázek z galerie (nebo souborů v telefonu) a zobrazí ho v aplikaci.
- **Navazující část:** Úplný základ uděláme společně. Následně vymyslíte (můžete využít nápady generativní umělé inteligence), co by se s vybraným obrázkem dalo dělat dále. Bude zajímavé porovnat, co každému z vás AI doporučí.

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

Na obrazovku umístíme `ImageView` pro zobrazení vybraného obrázku a `Button`, kterým otevřeme výběr z galerie.

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:fitsSystemWindows="true"
    android:padding="20dp"
    tools:context=".MainActivity">

    <ImageView
        android:id="@+id/ivImage"
        android:layout_width="250dp"
        android:layout_height="400dp"
        android:layout_marginTop="60dp"
        android:background="#424242"
        android:contentDescription="Vybraný obrázek"
        android:scaleType="fitCenter"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        tools:srcCompat="@tools:sample/avatars" />

    <Button
        android:id="@+id/btnTakeImage"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="20dp"
        android:text="Vybrat obrázek"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/ivImage" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

---

## 3. Logika aplikace (`MainActivity.kt`)

Pro výběr souboru použijeme moderní **Activity Result API** (`registerForActivityResult`). Výhodou tohoto přístupu je, že výběr obstará přímo systém Android a aplikace **nepotřebuje žádat o žádná oprávnění** v `AndroidManifest.xml`.

```kotlin
package com.example.myapp011aimagetoapp

import android.net.Uri
import android.os.Bundle
import androidx.activity.result.contract.ActivityResultContracts
import androidx.appcompat.app.AppCompatActivity
import com.example.myapp011aimagetoapp.databinding.ActivityMainBinding

class MainActivity : AppCompatActivity() {

    // ViewBinding pro bezpečný přístup k prvkům z activity_main.xml
    private lateinit var binding: ActivityMainBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Propojení XML layoutu s aktivitou
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Registrace "spouštěče", který otevře systémový výběr obsahu a počká na výsledek.
        // ActivityResultContracts.GetContent() vrátí Uri (adresu) vybraného souboru,
        // nebo null, pokud uživatel výběr zruší.
        val getContent = registerForActivityResult(ActivityResultContracts.GetContent()) { uri: Uri? ->
            // Bezpečná kontrola: obrázek nastavíme jen tehdy, když uživatel opravdu něco vybral
            // (pokud zmáčkne Zpět, uri je null a původní obrázek v ImageView zůstane)
            uri?.let { selectedUri ->
                binding.ivImage.setImageURI(selectedUri)
            }
        }

        // Reakce na kliknutí na tlačítko "Vybrat obrázek"
        binding.btnTakeImage.setOnClickListener {
            // Spustí systémový výběr souborů s filtrem "image/*" (zobrazí pouze obrázky)
            getContent.launch("image/*")
        }
    }
}
```

---

## 4. Tip pro testování v emulátoru

Pokud v emulátoru nemáte žádné fotky:
1. Stačí jakýkoliv obrázek (`.jpg` nebo `.png`) z počítače **přetáhnout myší přímo na okno běžícího emulátoru**.
2. Obrázek se automaticky uloží do složky *Downloads* v emulátoru a hned ho uvidíte při kliknutí na tlačítko **Vybrat obrázek**.

---

## 5. Samostatná práce – rozšíření s pomocí AI

Základ funguje – obrázek umíte načíst a zobrazit. Teď je řada na vás:
1. Zeptejte se libovolné generativní AI, jaké funkce by se daly k této aplikaci doplnit (např. rotace, filtry, ořez, sdílení, přidání textu, zobrazení informací o obrázku apod.).
2. Vyberte si **jeden nebo dva nápady**, které vám přijdou nejzajímavější, a zkuste je do aplikace implementovat.