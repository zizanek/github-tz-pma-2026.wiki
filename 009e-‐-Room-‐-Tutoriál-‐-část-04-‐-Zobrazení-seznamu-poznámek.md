# 11) RecyclerView – Zobrazení seznamu poznámek

- RecyclerView je moderní komponenta Androidu pro zobrazování seznamů. Používá se vždy, když chceme zobrazit více položek pod sebou.
- Recykluje zobrazení jednotlivých řádků.
- Nevytváří nové a nové view pro každý řádek (to by bylo pomalé), ale:
  - vytvoří jen několik zobrazení (view),
  - a když položka zmizí ze stránky, znovu použije její view pro novou položku.
- Díky tomu je rychlý, úsporný a stabilní, i když máme stovky nebo tisíce položek.

Dílčí části:
- layout pro jednu položku (jednu poznámku) → item_note.xml
- NoteAdapter.kt – adaptér pro RecyclerView
- úprava MainActivity, aby načítala data z Room přes Flow a zobrazovala je
- připojení adaptéru k RecyclerView


Poznámka: 
#### **coroutine** = způsob, jak spouštět úlohy na pozadí, aniž by se blokovalo UI.
Je to speciální způsob práce s asynchronním kódem, který:
- nezatěžuje hlavní vlákno (UI thread)
- nezpůsobuje zamrznutí aplikace
- je přehlednější než callbacky
- umí čekat (suspend) bez blokování

## 11.1) Vytvoření layoutu pro jednu poznámku - `item_note.xml`
- Každá položka v RecyclerView musí mít vlastní layout, který určuje, jak bude jedna poznámka v seznamu vypadat.
- **New → Layout Resource File** (File name: `item_note`; Root element: `LinearLayout`)

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    android:padding="12dp"
    android:background="@android:color/white"
    android:foreground="?attr/selectableItemBackground"
    android:elevation="2dp"
    android:layout_marginBottom="8dp">

    <!-- Název poznámky -->
    <TextView
        android:id="@+id/tvNoteTitle"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Název poznámky"
        android:textSize="18sp"
        android:textStyle="bold"
        android:layout_marginBottom="4dp"/>

    <!-- Obsah poznámky -->
    <TextView
        android:id="@+id/tvNoteContent"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Ukázkový obsah..."
        android:textSize="14sp"/>

</LinearLayout>
```


### 11.2) Vytvoření `NoteAdapter.kt` (RecyclerView.Adapter)
- New → Kotlin Class/File
- `NoteAdapter.kt` je třída, která propojuje data z databáze (seznam poznámek) s grafickým zobrazením v `RecyclerView`.
- RecyclerView sám neumí zobrazit jednotlivé položky. Má jen informaci, že má zobrazit nějaký seznam.
- Adaptér zajistí:
  - kolik položek má ukázat,
  - jak každá položka vypadá (layout),
  - jaké konkrétní údaje se do ní mají vložit (title, content),
  - jak reagovat na kliknutí na tlačítka v každé položce (mazání, editace). 

Můžete si to představit tak, že RecyclerView je „prázdná tabulka“ a **Adapter je nástroj, který ji umí vyplnit daty**.

```kotlin
package com.example.myapp009amynotehub

import android.view.LayoutInflater
import android.view.ViewGroup
import androidx.recyclerview.widget.RecyclerView
import com.example.myapp009amynotehub.data.Note
import com.example.myapp009amynotehub.databinding.ItemNoteBinding

class NoteAdapter : RecyclerView.Adapter<NoteAdapter.NoteViewHolder>() {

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

### 11.3) Úprava `MainActivit.kt` - načítání dat z Room a zobrazování v RecyclerView

```kotlin

        /* Zobrazování poznámek */

        // 1) Vytvoření adaptéru
        val adapter = NoteAdapter()

        // 2) Nastavení RecyclerView
        binding.recyclerViewNotes.layoutManager = LinearLayoutManager(this)
        binding.recyclerViewNotes.adapter = adapter

        // 3) Získání DAO
        val noteDao = NoteHubDatabaseInstance.getDatabase(applicationContext).noteDao()

        // 4) Pozorování dat pomocí Flow z Room
        // Spustí korutinu v rámci životního cyklu aktivity.
        // Když se aktivita zničí, korutina se automaticky ukončí.
        lifecycleScope.launch {
            // Sleduje Flow. Kdykoli se změní data v DB → seznam se okamžitě obnoví.
            noteDao.getAllNotes().collectLatest { notes ->
                //Pošle nová data do adapteru, aby se překreslil RecyclerView.
                adapter.submitList(notes)
            }
        }
```

Celý aktuální kód `MainActivit.kt`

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
import com.example.myapp012amynotehub.data.NoteHubDatabaseInstance
import com.example.myapp012amynotehub.databinding.ActivityMainBinding
import kotlinx.coroutines.flow.collectLatest
import kotlinx.coroutines.launch

class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        //setContentView(R.layout.activity_main)

        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Po kliknutí na FAB otevře AddNoteActivity
        binding.fabAddNote.setOnClickListener {
            val intent = Intent(this, AddNoteActivity::class.java)
            startActivity(intent)
        }


        /* Zobrazování poznámek */

        // 1) Vytvoření adaptéru
        val adapter = NoteAdapter()

        // 2) Nastavení RecyclerView
        binding.recyclerViewNotes.layoutManager = LinearLayoutManager(this)
        binding.recyclerViewNotes.adapter = adapter

        // 3) Získání DAO
        val noteDao = NoteHubDatabaseInstance.getDatabase(applicationContext).noteDao()

        // 4) Pozorování dat pomocí Flow z Room
        // Spustí korutinu v rámci životního cyklu aktivity.
        // Když se aktivita zničí, korutina se automaticky ukončí.
        lifecycleScope.launch {
            // Sleduje Flow. Kdykoli se změní data v DB → seznam se okamžitě obnoví.
            noteDao.getAllNotes().collectLatest { notes ->
                //Pošle nová data do adapteru, aby se překreslil RecyclerView.
                adapter.submitList(notes)
            }
        }
    }
}
```

### 12) Zkouška funkčnosti s využitím nástroje App Inspection
- Spustíme aplikaci, zkusíme editovat nějakou poznámku a sledujeme, zda se poznámka v **RecyclerView** aktualizuje.

