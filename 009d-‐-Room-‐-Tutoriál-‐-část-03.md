## 6) Vytvoření Layoutu - Layout pro seznam poznámek - activity_main.xml

- V tomto kroku vytvoříme hlavní layout aplikace, který bude sloužit k zobrazení seznamu poznámek.
- Soubor `activity_main.xml` bude představovat uživatelské rozhraní hlavní obrazovky – zde se budou zobrazovat uložené poznámky a také tlačítko pro přidání nové poznámky.

### Varianta 1 - Lineární layout s klasickým tlačítkem
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity"
    android:orientation="vertical"
    android:padding="16dp">

    <!-- Nadpis aplikace -->
    <TextView
        android:id="@+id/tvTitle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Moje poznámky"
        android:textSize="24sp"
        android:textStyle="bold"
        android:layout_marginBottom="12dp" />

    <!-- RecyclerView pro seznam poznámek -->
    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recyclerViewNotes"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"
        android:scrollbars="vertical" />

    <!-- Tlačítko pro přidání nové poznámky -->
    <Button
        android:id="@+id/btnAddNote"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Přidat poznámku"
        android:layout_marginTop="12dp" />

</LinearLayout>
```


### Varianta 2 - Constraint layout s plovoucím tlačítkem (FAB)

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp"
    tools:context=".MainActivity">

    <!-- Nadpis aplikace -->
    <TextView
        android:id="@+id/tvTitle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Moje poznámky"
        android:textSize="24sp"
        android:textStyle="bold"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintBottom_toTopOf="@id/recyclerViewNotes"
        android:layout_marginBottom="8dp" />

    <!-- RecyclerView pro seznam poznámek -->
    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recyclerViewNotes"
        android:layout_width="0dp"
        android:layout_height="0dp"
        android:scrollbars="vertical"
        app:layout_constraintTop_toBottomOf="@id/tvTitle"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

    <!-- FAB pro přidání nové poznámky -->
    <com.google.android.material.floatingactionbutton.FloatingActionButton
        android:id="@+id/fabAddNote"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:contentDescription="Přidat poznámku"
        android:src="@drawable/baseline_add_24"
        app:backgroundTint="@android:color/system_inverse_primary_dark"
        app:tint="@color/white"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        android:layout_margin="16dp" />

</androidx.constraintlayout.widget.ConstraintLayout>

```

## 7) Vytvoření Layoutu - Layout pro přidání poznámky - activity_add_note.xml

- V tomto kroku vytvoříme layout pro obrazovku, kde uživatel může přidat novou poznámku (`activity_add_note.xml`).
- Tento layout bude obsahovat textová pole pro název a obsah poznámky a tlačítko pro její uložení.
- Tato obrazovka se otevře po kliknutí na plovoucí tlačítko (FAB) z hlavní obrazovky případně na klasické tlačítko pokud zvolíme lineární layout.
- `ScrollView` umožní posouvání obsahu (užitečné při delších poznámkách)

 

```xml
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp"
    tools:context=".AddNoteActivity">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical">

        <!-- Název poznámky -->
        <EditText
            android:id="@+id/editTextTitle"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Název poznámky"
            android:inputType="textCapSentences"
            android:layout_marginBottom="12dp" />

        <!-- Obsah poznámky -->
        <EditText
            android:id="@+id/editTextContent"
            android:layout_width="match_parent"
            android:layout_height="200dp"
            android:gravity="top"
            android:hint="Obsah poznámky"
            android:inputType="textMultiLine"
            android:layout_marginBottom="20dp" />

        <!-- Tlačítko pro uložení -->
        <Button
            android:id="@+id/btnSaveNote"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Uložit poznámku" />
    </LinearLayout>
</ScrollView>

```


## 8) Vytvoření logiky pro přidání poznámky - AddNoteActivity.kt

```kotlin
package com.example.myapp012amynotehub

import android.os.Bundle
import android.widget.Toast
import androidx.activity.enableEdgeToEdge
import androidx.appcompat.app.AppCompatActivity
import androidx.core.view.ViewCompat
import androidx.core.view.WindowInsetsCompat
import com.example.myapp009amynotehub.data.Note
import com.example.myapp009amynotehub.data.NoteHubDatabaseInstance
import com.example.myapp009amynotehub.databinding.ActivityAddNoteBinding
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch

class AddNoteActivity : AppCompatActivity() {

    private lateinit var binding: ActivityAddNoteBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        binding = ActivityAddNoteBinding.inflate(layoutInflater)
        setContentView(binding.root)

        val db = NoteHubDatabaseInstance.getDatabase(this)
        val noteDao = db.noteDao()

        binding.btnSaveNote.setOnClickListener {
            val title = binding.editTextTitle.text.toString()
            val content = binding.editTextContent.text.toString()

            if (title.isEmpty() || content.isEmpty()) {
                Toast.makeText(this, "Vyplň název i obsah", Toast.LENGTH_SHORT).show()
                return@setOnClickListener
            }

            val note = Note(title = title, content = content)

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


## 9) Úprava MainActivity.kt
Nastavíme, aby se po kliknutí na FAB v hlavní aktivitě se otevřela AddNoteActivity.

```kotlin
// Po kliknutí na FAB otevře AddNoteActivity
binding.fabAddNote.setOnClickListener {
 val intent = Intent(this, AddNoteActivity::class.java)
            startActivity(intent)
}
```

## 10) Postup, jak zobrazit databázi v Android Studiu (AS)
- Spustíme aplikaci na emulátoru nebo telefonu.
- V AS otevřeme **View → Tool Windows → App Inspection**.
- V App Inspection vybereme **Databases**.
- Databáze se objeví až poté, co proběhne první inicializace Room a hlavně vytvoříme alespoň 1 záznam.
- V App Inspection můžeme:
  - prohlížet data
  - editovat řádky
  - spouštět SQL dotazy


