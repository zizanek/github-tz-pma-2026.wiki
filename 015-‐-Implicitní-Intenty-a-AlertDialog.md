# MyApp015aIntentsDialog – Implicitní Intenty a AlertDialog

Vytvořte nový projekt (**Empty Views Activity**) s názvem `MyApp015aIntentsDialog` (package name `com.example.myapp015aintentsdialog`).

### Stručný úvod
* **Explicitní vs. Implicitní Intent:** Zatímco u *explicitního* Intentu přesně určíme cílovou aktivitu v naší aplikaci (např. `SummaryActivity::class.java`), u **implicitního Intentu** jen popíšeme požadovanou akci (zobrazit web, sdílet text, vytočit číslo) a systém Android sám najde vhodnou nainstalovanou aplikaci.
* **`AlertDialog`:** Modální okno, které vyžaduje reakci uživatele – hodí se pro potvrzení důležité akce, zobrazení upozornění nebo rychlý výběr ze seznamu.

---

## 1. Zapnutí ViewBinding (`build.gradle.kts` – Module :app)

Do sekce `android` přidejte:

```kotlin
buildFeatures {
    viewBinding = true
}
```

Po úpravě klikněte na **Sync Now**.

*(Žádné další knihovny ani oprávnění v `AndroidManifest.xml` nejsou potřeba.)*

---

## 2. Rozvržení obrazovky (`activity_main.xml`)

Použijeme vnější `FrameLayout` s atributem `fitsSystemWindows="true"` (který zajistí bezpečné odsazení od horní a spodní systémové lišty) a dovnitř vložíme vertikální `LinearLayout` s vlastním `padding="20dp"`, ve kterém budou tři tlačítka a jedno textové pole pro zprávu ke sdílení.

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
            android:layout_marginBottom="20dp"
            android:text="Rychlé akce"
            android:textSize="22sp"
            android:textStyle="bold" />

        <Button
            android:id="@+id/btnOpenWeb"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginBottom="12dp"
            android:text="Otevřít web (s potvrzením)" />

        <Button
            android:id="@+id/btnDial"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginBottom="24dp"
            android:text="Vytočit číslo (výběr ze seznamu)" />

        <EditText
            android:id="@+id/etMessage"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginBottom="12dp"
            android:hint="Napiš zprávu ke sdílení..."
            android:inputType="text" />

        <Button
            android:id="@+id/btnShare"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Sdílet text" />

    </LinearLayout>

</FrameLayout>
```

---

## 3. Logika aplikace (`MainActivity.kt`)

V kódu si ukážeme tři nejběžnější typy `AlertDialogu` (potvrzovací, výběrový a informační) propojené se třemi základními implicitními Intenty (`ACTION_VIEW`, `ACTION_DIAL`, `ACTION_SEND`).

```kotlin
package com.example.myapp015aintentsdialog

import android.content.Intent
import android.net.Uri
import android.os.Bundle
import androidx.appcompat.app.AlertDialog
import androidx.appcompat.app.AppCompatActivity
import com.example.myapp015aintentsdialog.databinding.ActivityMainBinding

class MainActivity : AppCompatActivity() {

    // ViewBinding pro bezpečný přístup k prvkům z activity_main.xml
    private lateinit var binding: ActivityMainBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // ------------------------------------------------------------------
        // 1. POTVRZOVACÍ ALERTDIALOG + OTEVŘENÍ WEBU (Intent.ACTION_VIEW)
        // ------------------------------------------------------------------
        binding.btnOpenWeb.setOnClickListener {
            AlertDialog.Builder(this)
                .setTitle("Otevřít prohlížeč?")
                .setMessage("Opravdu chcete opustit aplikaci a přejít na web Android Developers?")
                .setPositiveButton("Ano") { _, _ ->
                    // Implicitní intent – systému jen předáme akci a URL adresu.
                    // Android sám vybere výchozí prohlížeč.
                    val intent = Intent(Intent.ACTION_VIEW, Uri.parse("https://developer.android.com"))
                    startActivity(intent)
                }
                // Pokud jako listener předáme null, dialog se po kliknutí jen zavře
                .setNegativeButton("Zrušit", null)
                .show()
        }

        // ------------------------------------------------------------------
        // 2. VÝBĚROVÝ ALERTDIALOG + ČÍSELNÍK (Intent.ACTION_DIAL)
        // ------------------------------------------------------------------
        binding.btnDial.setOnClickListener {
            // Pole s popisky pro uživatele a odpovídající telefonní čísla
            val contacts = arrayOf("Tísňová linka (112)", "Informace (1188)", "Testovací číslo")
            val numbers = arrayOf("112", "1188", "+420123456789")

            AlertDialog.Builder(this)
                .setTitle("Komu chceš zavolat?")
                .setItems(contacts) { _, which ->
                    // Parametr 'which' obsahuje index položky, na kterou uživatel klikl (0, 1 nebo 2)
                    val selectedNumber = numbers[which]

                    // ACTION_DIAL pouze otevře číselník s předvyplněným číslem (hovor sám nespustí),
                    // proto nevyžaduje žádné oprávnění v AndroidManifest.xml
                    val intent = Intent(Intent.ACTION_DIAL, Uri.parse("tel:$selectedNumber"))
                    startActivity(intent)
                }
                .setNegativeButton("Zavřít", null)
                .show()
        }

        // ------------------------------------------------------------------
        // 3. INFORMAČNÍ ALERTDIALOG + SDÍLENÍ TEXTU (Intent.ACTION_SEND)
        // ------------------------------------------------------------------
        binding.btnShare.setOnClickListener {
            // Načteme text z EditTextu a odstraníme případné mezery na začátku/konci
            val message = binding.etMessage.text.toString().trim()

            // Pokud je pole prázdné, upozorníme uživatele informačním dialogem
            if (message.isEmpty()) {
                AlertDialog.Builder(this)
                    .setTitle("Prázdná zpráva")
                    .setMessage("Nejdřív napiš nějaký text, který chceš sdílet.")
                    .setPositiveButton("OK", null)
                    .show()
                return@setOnClickListener
            }

            // Vytvoříme implicitní intent pro sdílení prostého textu
            val sendIntent = Intent(Intent.ACTION_SEND).apply {
                type = "text/plain"
                putExtra(Intent.EXTRA_TEXT, message)
            }

            // Intent.createChooser zajistí, že se uživateli vždy zobrazí výběr aplikací
            val chooser = Intent.createChooser(sendIntent, "Sdílet zprávu přes:")
            startActivity(chooser)
        }
    }
}
```

---

## 4. Volitelná rozšíření (nápověda)

* **Otevření mapy na konkrétním místě:**
  ```kotlin
  val mapIntent = Intent(Intent.ACTION_VIEW, Uri.parse("geo:0,0?q=Praha"))
  startActivity(mapIntent)
  ```
* **Odeslání e-mailu s předvyplněným předmětem:**
  ```kotlin
  val emailIntent = Intent(Intent.ACTION_SENDTO).apply {
      data = Uri.parse("mailto:nekdo@example.com")
      putExtra(Intent.EXTRA_SUBJECT, "Zpráva z mé Android aplikace")
  }
  startActivity(emailIntent)
  ```