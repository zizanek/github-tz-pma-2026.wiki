## 14) Editace poznámky 
- Vytvořit novou aktivitu EditNoteActivity
- V adapteru při kliknutí na tužku zavolat tuto aktivitu
- Do aktivity poslat ID poznámky
- V aktivitě podle ID načíst poznámku z DB
- Naplnit EditTexty

### 14.1) Vytvoření `EditNoteActivity`
- Vytvoříme novou aktivitu včetně layoutu.
- **New → Activity → Empty Views Activity**
- Nyní budeme mít připraven `EditNoteActivity.kt` a `activity_edit_note.xml` 


### 14.2) Úprava `MainActivity.kt`
- V **MainActivity** přidáme část kódu, která spustí **EditNoteActivity**

```kotlin
adapter = NoteAdapter(
    onEditClick = { note ->
        val intent = Intent(this, EditNoteActivity::class.java)
        intent.putExtra("note_id", note.id)
        startActivity(intent)
    },
    onDeleteClick = { note ->
        deleteNote(note)
    }
)

```

### 14.3) Layout pro EditNoteActivity - `activity_edit_note.xml`
- Použijeme stejnou strukturu jako u AddNote, ale idčka elementů budou jiná.

```xml
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp"
    tools:context=".EditNoteActivity">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical">

        <EditText
            android:id="@+id/etEditTitle"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Upravit název"
            android:layout_marginBottom="12dp"
            />

        <EditText
            android:id="@+id/etEditContent"
            android:layout_width="match_parent"
            android:layout_height="200dp"
            android:hint="Upravit obsah"
            android:layout_marginTop="12dp"
            android:inputType="textMultiLine"
            />

        <Button
            android:id="@+id/btnSaveChanges"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Uložit změny"
            android:layout_marginTop="20dp" />
    </LinearLayout>
</ScrollView>

```
### 14.4) Logika v `EditNoteActivity.kt`
- DAO
- načtení ID z intentu
- načtení poznámky z DB
- aktualizaci poznámky


```kotlin
package com.example.myapp012amynotehub

import android.os.Bundle
import androidx.activity.enableEdgeToEdge
import androidx.appcompat.app.AppCompatActivity
import androidx.core.view.ViewCompat
import androidx.core.view.WindowInsetsCompat
import androidx.lifecycle.lifecycleScope
import com.example.myapp012amynotehub.data.Note
import com.example.myapp012amynotehub.data.NoteDao
import com.example.myapp012amynotehub.data.NoteHubDatabaseInstance
import com.example.myapp012amynotehub.databinding.ActivityEditNoteBinding
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch

class EditNoteActivity : AppCompatActivity() {

    private lateinit var binding: ActivityEditNoteBinding
    private lateinit var noteDao: NoteDao
    private var noteId: Int = -1

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        binding = ActivityEditNoteBinding.inflate(layoutInflater)
        setContentView(binding.root)

        noteDao = NoteHubDatabaseInstance.getDatabase(this).noteDao()

        // Získáme ID poznámky z Intentu
        noteId = intent.getIntExtra("note_id", -1)

        // Načteme poznámku z DB
        lifecycleScope.launch {
            noteDao.getAllNotes().collect { notes ->
                val note = notes.find { it.id == noteId }
                if (note != null) {
                    binding.etEditTitle.setText(note.title)
                    binding.etEditContent.setText(note.content)
                }
            }
        }

        // Kliknutí na Uložit
        binding.btnSaveChanges.setOnClickListener {
            val updatedTitle = binding.etEditTitle.text.toString()
            val updatedContent = binding.etEditContent.text.toString()

            val updatedNote = Note(
                id = noteId,
                title = updatedTitle,
                content = updatedContent
            )

            lifecycleScope.launch(Dispatchers.IO) {
                noteDao.update(updatedNote)
                finish()
            }
        }

    }
}
```

## 15) navazující úkoly pro studenty

Úkoly rozšiřují aplikaci o reálné funkcionality, se kterými se setkáte v praxi.

### 15.1) Úkol - Potvrzení při mazání poznámky

Úkolem je doplnit potvrzovací dialog, který se zobrazí před smazáním poznámky.

**Požadavky:**
- Po kliknutí na ikonu koše se má zobrazit `AlertDialog`.
- Dialog musí obsahovat:
  - Text: „Opravdu chcete smazat tuto poznámku?“
  - Tlačítko **ANO** → provede smazání
  - Tlačítko **NE** → dialog zavřít, nic nedělat
- Samotné mazání musí zůstat běžet v `Dispatchers.IO`.
- UI (dialog) poběží na hlavním vlákně.

Cílem je, aby uživatel omylem nevymazal obsah aplikace bez potvrzení.

---

### 15.2) Úkol - Zobrazení ID poznámky při editaci

Úkolem je doplnit do `EditNoteActivity` zobrazení ID poznámky.
Můžete ID zobrazovat i v seznamu poznámek na domovské obrazovce.

**Požadavky:**
- Do layoutu `activity_edit_note.xml` přidat needitovatelné pole (např. `TextView`).
- V aktivitě načíst ID z Intentu.
- Zobrazit ID v TextView.

### 15.3) Úkol - Přidání nového atributu k poznámce
- Vymyslete si další atribut a ten přidejte k poznámce. Doporučuji zatím spíše nějaký jednoduchý, např. `priority`.
- Cílem je naučit se, jak se přidává nový sloupec do Room databáze a jak se tato změna promítne do všech vrstev aplikace (DB → DAO → UI → Adapter → Activity).

#### Migrace DB
- Kdykoli v Room databázi změníte strukturu tabulky (například přidáním nového sloupce), Room to vyhodnotí jako změnu „schématu“ databáze.  
- Proto je nutné upravit **verzi databáze** a provést **migraci**.
- Migrace říká Roomu, co má udělat, když se změní struktura tabulky:
  - buď databázi znovu vytvořit (destruktivní migrace),
  - nebo upravit existující tabulku bez ztráty dat (klasická migrace).
- Bez migrace by aplikace spadla, protože Room by zjistil, že existující databáze na zařízení neodpovídá nové definici tabulky.

Zkuste sami zjistit, **co vše je nutné změnit v souvislosti s migrací**, abyste mohli přidat nový atribut do entity `Note`.

---

## 16) Oprava chyby/bugu, který způsobuje pád aplikace na reálném telefonu

Na minulém cvičení někteří z vás zjistily, že pokud se aplikace spustí na reálném telefonu, tak spadne. Děje se to hlavně na starších telefonech.

chybu způsobuje následující řádek u elementu `floatingactionbutton` v souboru `activity_main.xml`

```xml
app:backgroundTint="@android:color/system_inverse_primary_dark"
```

stačí příslušný řádek upravit např. takto
```xml
android:backgroundTint="@color/black"
```

případně si v souboru `colors.xml` vydefinovat vlastní barvu a tu použít
```xml
<color name="fab_button_bg">#FFC107</color>
```

```xml
android:backgroundTint="@color/fab_button_bg"
```

nebo použijeme systémovou primární barvu
```xml
android:backgroundTint="?attr/colorPrimary"
```



 
