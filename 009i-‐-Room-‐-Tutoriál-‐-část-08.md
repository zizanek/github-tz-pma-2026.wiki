## 18) Implementace nových atributů do UI
- implementace kategorie do UI
  - ukládání kategorie (společně)
  - zobrazování kategorie (studenti samostatně)
  - editace kategorie (studenti samostatně) 

### 18.1) Úprava layoutu `activity_add_note.xml`
- Přidáme `spinner` pro výběr kategorie.

<details>
  <summary>Zdrojový kód</summary>

```xml

        <!-- Kategorie (Label) -->
        <TextView
            android:id="@+id/labelCategory"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Kategorie"
            android:textStyle="bold"
            android:layout_marginBottom="6dp" />

        <!-- Kategorie (Spinner) -->
        <Spinner
            android:id="@+id/spinnerCategory"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginBottom="20dp" />
```
</details>

- Můžeme přidat i sekci pro datum, byť zde nebude mít žádný velký význam.

<details>
  <summary>Zdrojový kód</summary>

```xml
        <!-- Datum vytvoření - pouze info -->
        <TextView
            android:id="@+id/textCreatedAtInfo"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Vytvořeno: ---"
            android:textColor="@android:color/darker_gray"
            android:layout_marginBottom="20dp" />
```
</details>

---

### 18.2) Úprava logiky `AddNoteActivity.kt`

- naplnění kategorií a logika pro spinner

<details>
  <summary>Zdrojový kód</summary>

```kotlin
        // ---------- Kategorie (Spinner) ----------
        val categories = listOf("General", "Škola", "Práce", "Osobní")

        val adapter = ArrayAdapter(
            this,
            R.layout.simple_spinner_item,
            categories
        )
        adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item)

        binding.spinnerCategory.adapter = adapter
```
</details>

- logika pro datum

<details>
  <summary>Zdrojový kód</summary>

```kotlin
        // ---------- Datum vytvoření ----------
        val now = System.currentTimeMillis()
        val formatted = SimpleDateFormat("dd.MM.yyyy HH:mm", Locale.getDefault())
            .format(Date(now))

        binding.textCreatedAtInfo.text = "Vytvořeno: $formatted"
```
</details>

- do `binding.btnSaveNote.setOnClickListener` přidáme

<details>
  <summary>Zdrojový kód</summary>

```kotlin
         val category = binding.spinnerCategory.selectedItem.toString()
```
</details>

- a také zde v `binding.btnSaveNote.setOnClickListener` upravíme `val note`

<details>
  <summary>Zdrojový kód</summary>

```kotlin
            val note = Note(
                title = title,
                content = content,
                category = category,
                createdAt = now)
```
</details>

- Celý aktuální kód `AddNoteActivity.kt`

<details>
  <summary>Zdrojový kód</summary>

```kotlin
package com.example.myapp012amynotehub

import android.R
import android.R.attr.category
import android.os.Bundle
import android.widget.ArrayAdapter
import android.widget.Toast
import androidx.activity.enableEdgeToEdge
import androidx.appcompat.app.AppCompatActivity
import androidx.core.view.ViewCompat
import androidx.core.view.WindowInsetsCompat
import com.example.myapp012amynotehub.data.Note
import com.example.myapp012amynotehub.data.NoteHubDatabaseInstance
import com.example.myapp012amynotehub.databinding.ActivityAddNoteBinding
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch
import java.text.SimpleDateFormat
import java.util.Date
import java.util.Locale

class AddNoteActivity : AppCompatActivity() {

    private lateinit var binding: ActivityAddNoteBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        binding = ActivityAddNoteBinding.inflate(layoutInflater)
        setContentView(binding.root)

        val db = NoteHubDatabaseInstance.getDatabase(this)
        val noteDao = db.noteDao()

        // ---------- Kategorie (Spinner) ----------
        val categories = listOf("General", "Škola", "Práce", "Osobní")

        val adapter = ArrayAdapter(
            this,
            R.layout.simple_spinner_item,
            categories
        )
        adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item)

        binding.spinnerCategory.adapter = adapter

        // ---------- Datum vytvoření ----------
        val now = System.currentTimeMillis()
        val formatted = SimpleDateFormat("dd.MM.yyyy HH:mm", Locale.getDefault())
            .format(Date(now))

        binding.textCreatedAtInfo.text = "Vytvořeno: $formatted"

        // ---------- Uložení poznámky ----------
        binding.btnSaveNote.setOnClickListener {
            val title = binding.editTextTitle.text.toString()
            val content = binding.editTextContent.text.toString()
            val category = binding.spinnerCategory.selectedItem.toString()

            if (title.isEmpty() || content.isEmpty()) {
                Toast.makeText(this, "Vyplň název i obsah", Toast.LENGTH_SHORT).show()
                return@setOnClickListener
            }

            val note = Note(
                title = title,
                content = content,
                category = category,
                createdAt = now)

            // Spustí korutinu na vlákně určeném pro vstupně/výstupní operace (IO),
            // které jsou vhodné pro práci s databází, aby se nezablokovalo UI.
            CoroutineScope(Dispatchers.IO).launch {
                // Uložení poznámky do databáze na vlákně pro IO operace (nezablokuje UI)
                noteDao.insert(note)

                // Po uložení zavře tuto aktivitu a vrátí se zpět na hlavní obrazovku
                finish()
            }
        }

    }
}
```
</details>

---
---

## 19) Vyhledávání podle zadaného řetězce
- Do hlavní aktivity přidáme možnost "fultextově" vyhledávat v poznámkách podle zadaného řetězce. Prohledávat budeme jak `title`, tak i `content`.

### 19.1) Upravíme DAO (`NoteDao.kt`)

<details>
  <summary>Zdrojový kód</summary>

```kotlin
    // SEARCH - Vyhledává v titulku nebo obsahu poznámky
    @Query("""
        SELECT * 
        FROM note_table 
        WHERE title LIKE '%' || :search || '%' 
           OR content LIKE '%' || :search || '%'
        ORDER BY id DESC
    """)
    fun searchNotes(search: String): Flow<List<Note>>

    //@Query("SELECT * FROM note_table WHERE title LIKE '%' || :search || '%' OR content LIKE '%' || :search || '%' ORDER BY id DESC")
    //fun searchNotes(search: String): Flow<List<Note>>
```
</details>

---

### 19.2) Úprava layoutu hlavní aktivity (`MainActivity.xml`)
- Do layoutu přidáme **SearchView**. Umístíme nad `RecyclerView`. Nesmíme zapomenout na správné uchycené elementů v rámci constraint layoutu.

<details>
  <summary>Zdrojový kód</summary>

```xml
    <!-- SearchView přichycený pod nadpis -->
    <SearchView
        android:id="@+id/searchViewNotes"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:queryHint="Hledat poznámky..."
        app:layout_constraintTop_toBottomOf="@id/tvTitle"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        android:layout_marginBottom="16dp" />

    <!-- RecyclerView pod SearchView -->
    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recyclerViewNotes"
        android:layout_width="0dp"
        android:layout_height="0dp"
        android:scrollbars="vertical"
        app:layout_constraintTop_toBottomOf="@id/searchViewNotes"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        android:layout_marginTop="16dp"/>
```
</details>

---

### 19.3) Přidání logiky pro vyhledávání do hlavní aktivity `MainActivity.kt`
- Na začátek funkce `onCreate` přidáme následující value `searchQuery`

```kotlin
val searchQuery = MutableStateFlow("")
```
- Na konec funkce `onCreate` tzn. pod sekci označenou `// Flow` přidáme následující kód, který zajistí full textové vyhledávání

<details>
  <summary>Zdrojový kód</summary>

```kotlin
        // --- Vyhledávání v poznámkách ---
        // Listener SearchView: změna textu → změní hodnotu Flow
        binding.searchViewNotes.setOnQueryTextListener(object : android.widget.SearchView.OnQueryTextListener {
            override fun onQueryTextSubmit(query: String?): Boolean = false

            override fun onQueryTextChange(newText: String?): Boolean {
                searchQuery.value = newText ?: ""
                return true
            }
        })

        // Jeden společný collector, který reaguje na změnu textu
        lifecycleScope.launch {
            searchQuery.collectLatest { text ->
                if (text.isEmpty()) {
                    // Zobrazit všechny poznámky
                    noteDao.getAllNotes().collectLatest { notes ->
                        adapter.submitList(notes)
                    }
                } else {
                    // Zobrazit filtrované poznámky
                    noteDao.searchNotes(text).collectLatest { notes ->
                        adapter.submitList(notes)
                    }
                }
            }
        }
```
</details>

- Pro kontrolu je zde celý aktuální kód souboru `MainActivity.kt

<details>
  <summary>Zdrojový kód</summary>

```kotlin
package com.example.myapp012amynotehub

import android.content.Intent
import android.os.Bundle
import androidx.activity.enableEdgeToEdge
import androidx.appcompat.app.AppCompatActivity
import androidx.core.view.ViewCompat
import androidx.core.view.WindowInsetsCompat
import androidx.lifecycle.lifecycleScope
import androidx.recyclerview.widget.LinearLayoutManager
import com.example.myapp012amynotehub.data.Note
import com.example.myapp012amynotehub.data.NoteDao
import com.example.myapp012amynotehub.data.NoteHubDatabaseInstance
import com.example.myapp012amynotehub.databinding.ActivityMainBinding
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.collectLatest
import kotlinx.coroutines.launch

class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding
    private lateinit var noteDao: NoteDao
    private lateinit var adapter: NoteAdapter


    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // value pro vyhledávání
        val searchQuery = MutableStateFlow("")

        binding.fabAddNote.setOnClickListener {
            val intent = Intent(this, AddNoteActivity::class.java)
            startActivity(intent)
        }

        // DAO
        noteDao = NoteHubDatabaseInstance.getDatabase(applicationContext).noteDao()

        // Adapter s callbacky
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

        // RecyclerView
        binding.recyclerViewNotes.layoutManager = LinearLayoutManager(this)
        binding.recyclerViewNotes.adapter = adapter

        // Flow
        lifecycleScope.launch {
            noteDao.getAllNotes().collectLatest { notes ->
                adapter.submitList(notes)
            }
        }

        // --- Vyhledávání v poznámkách ---
        // Listener SearchView: změna textu → změní hodnotu Flow
        binding.searchViewNotes.setOnQueryTextListener(object : android.widget.SearchView.OnQueryTextListener {
            override fun onQueryTextSubmit(query: String?): Boolean = false

            override fun onQueryTextChange(newText: String?): Boolean {
                searchQuery.value = newText ?: ""
                return true
            }
        })

        // Jeden společný collector, který reaguje na změnu textu
        lifecycleScope.launch {
            searchQuery.collectLatest { text ->
                if (text.isEmpty()) {
                    // Zobrazit všechny poznámky
                    noteDao.getAllNotes().collectLatest { notes ->
                        adapter.submitList(notes)
                    }
                } else {
                    // Zobrazit filtrované poznámky
                    noteDao.searchNotes(text).collectLatest { notes ->
                        adapter.submitList(notes)
                    }
                }
            }
        }

    }

    private fun deleteNote(note: Note) {
        // spustí se asynchronní úkol na vlákně určeném pro práci s databází
        // a ukončí se automaticky, když se aktivita zničí
        lifecycleScope.launch(Dispatchers.IO) {
            noteDao.delete(note)
        }
    }
}
```
</details>

---


