## 13) Mazání poznámky přímo v aplikaci
- upravit `item_note.xml` → přidáme ikonu koše
- upravit `NoteAdapter.kt` → zajistit kliknutí na koš
- upravit `MainActivity.kt` → zavolat delete(note)

### 13.1) Úprava `item_note.xml`
- Upravíme layout `item_note.xml`.
- Přidáme ikonku koše (mazání) a tužky (editace).

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:orientation="horizontal"
    android:padding="12dp"
    android:background="@android:color/white"
    android:foreground="?attr/selectableItemBackground"
    android:elevation="2dp"
    android:layout_marginBottom="8dp">

    <!-- Texty vlevo -->
    <LinearLayout
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_weight="1"
        android:orientation="vertical">

        <TextView
            android:id="@+id/tvNoteTitle"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Název poznámky"
            android:textSize="18sp"
            android:textStyle="bold"
            android:layout_marginBottom="4dp"/>

        <TextView
            android:id="@+id/tvNoteContent"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Ukázkový obsah..."
            android:textSize="14sp"/>
    </LinearLayout>

    <!-- EDIT icon -->
    <ImageView
        android:id="@+id/ivEdit"
        android:layout_width="32dp"
        android:layout_height="32dp"
        android:padding="6dp"
        android:src="@drawable/outline_edit_24"
        android:contentDescription="Upravit poznámku"
        android:layout_marginEnd="12dp"/>

    <!-- DELETE icon -->
    <ImageView
        android:id="@+id/ivDelete"
        android:layout_width="32dp"
        android:layout_height="32dp"
        android:padding="6dp"
        android:src="@drawable/baseline_delete_24"
        app:tint="#F44336"
        android:contentDescription="Smazat poznámku" />

</LinearLayout>

```

### 13.2) Úprava `NoteAdapter.kt`
- Přidáme dva callbacky do konstruktoru Adapteru.
- To nám umožní reagovat na kliknutí na ikonku EDIT a DELETE mimo adapter, například v `MainActivity`.
- Adapter tedy nezajišťuje mazání ani editaci. Pouze předá informaci do `MainActivity`, kde se vše vyřeší.

```kotlin
class NoteAdapter(
    private val onEditClick: (Note) -> Unit,
    private val onDeleteClick: (Note) -> Unit
)
```

- V `onBindViewHolder` přidáme obsluhu kliků na ikonky

```kotlin
holder.binding.ivEdit.setOnClickListener {
    onEditClick(currentNote)
}

holder.binding.ivDelete.setOnClickListener {
    onDeleteClick(currentNote)
}
```


Nová aktuální upravená verze `NoteAdapter.kt`:

```kotlin
package com.example.myapp012amynotehub

import android.view.LayoutInflater
import android.view.ViewGroup
import androidx.recyclerview.widget.RecyclerView
import com.example.myapp012amynotehub.data.Note
import com.example.myapp012amynotehub.databinding.ItemNoteBinding

// DOPLNĚNO: callbacky pro editaci a mazání
class NoteAdapter(
    private val onEditClick: (Note) -> Unit,
    private val onDeleteClick: (Note) -> Unit
) : RecyclerView.Adapter<NoteAdapter.NoteViewHolder>() {

    // Seznam poznámek, které se mají zobrazit
    private var notes: List<Note> = emptyList()

    // ViewHolder drží binding jednoho itemu (jedné poznámky)
    class NoteViewHolder(val binding: ItemNoteBinding) :
        RecyclerView.ViewHolder(binding.root)

    // Vytvoří nový ViewHolder – tedy grafiku jedné položky v seznamu
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): NoteViewHolder {
        val binding = ItemNoteBinding.inflate(
            LayoutInflater.from(parent.context), parent, false
        )
        return NoteViewHolder(binding)
    }

    // Naplní jednu položku daty z konkrétní poznámky (title + content)
    override fun onBindViewHolder(holder: NoteViewHolder, position: Int) {
        val currentNote = notes[position]

        holder.binding.tvNoteTitle.text = currentNote.title
        holder.binding.tvNoteContent.text = currentNote.content

        // DOPLNĚNO: Kliknutí na EDIT ikonu
        holder.binding.ivEdit.setOnClickListener {
            onEditClick(currentNote)
        }

        // DOPLNĚNO: Kliknutí na DELETE ikonu
        holder.binding.ivDelete.setOnClickListener {
            onDeleteClick(currentNote)
        }
    }

    // Vrátí počet poznámek → RecyclerView ví, kolik řádků má vykreslit
    override fun getItemCount(): Int = notes.size

    // Aktualizuje seznam poznámek a obnoví zobrazení
    fun submitList(newNotes: List<Note>) {
        notes = newNotes
        notifyDataSetChanged() // oznámí RecyclerView, že má překreslit data
    }
}

```

### 13.3) Úprava `MainActivity.kt`
- Přidáme dvě nové proměnné nahoru do třídy - aby adapter i DAO byly dostupné v celé aktivitě
```kotlin
private lateinit var noteDao: NoteDao
private lateinit var adapter: NoteAdapter
```

- Adapter už není bez parametrů – nyní má callbacky
- Adapter nyní předává kliknutí do MainActivity, kde se řeší mazání / editace.

Původní:
```kotlin
val adapter = NoteAdapter()
```
**NOVÉ — doplněny callbacky:**
```kotlin
adapter = NoteAdapter(
    onEditClick = { note ->
        // editace bude později
    },
    onDeleteClick = { note ->
        deleteNote(note)
    }
)
```

- DAO se nyní ukládá do proměnné, ne do lokálního `val`

Původní:
```kotlin
val noteDao = NoteHubDatabaseInstance.getDatabase(this).noteDao()
```

**NOVÉ:**
```kotlin
noteDao = NoteHubDatabaseInstance.getDatabase(this).noteDao()
```

- Přidáme funkci pro mazání poznámky
```kotlin
private fun deleteNote(note: Note) {
    // spustí se asynchronní úkol na vlákně určeném pro práci s databází
    // a ukončí se automaticky, když se aktivita zničí
    lifecycleScope.launch(Dispatchers.IO) {
        noteDao.delete(note)
    }
}
```

Nová aktuální upravená verze `MainActivity.kt`:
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

        binding.fabAddNote.setOnClickListener {
            val intent = Intent(this, AddNoteActivity::class.java)
            startActivity(intent)
        }

        // DAO
        noteDao = NoteHubDatabaseInstance.getDatabase(applicationContext).noteDao()

        // Adapter s callbacky
        adapter = NoteAdapter(
            onEditClick = { note ->
                // sem později doplníme editaci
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


```kotlin
xxxx
```
