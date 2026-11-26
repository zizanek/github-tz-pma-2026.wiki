# 1) Vytvoření Firebase projektu

Přihlásíme se ke Google účtu.

Zadáme adresu: https://console.firebase.google.com/

Přidáme nový projekt.

Zadáme jeho název např. `MyApp010aSharedTaskList` (pozn: já použiji `MyApp010aSharedTaskList2026`).

Zadáním názvu se nám vytvoří se nám také project ID - to případně můžeme upravit.

V dalším kroku můžeme přidat možnosti Google Analytics - ale pro naše účely nepotřebujeme, takže toto vypneme. Je s tím totiž spojené další zbytečné nastavovaní (souhlasy apod.)

Pokračujeme až k tlačítku Create project - projekt se následně chvíli připravuje.

# 2) Propojení Android Studia s Firebase projektem

Připojíme aplikaci k Firebase, aby se nám automaticky stáhl google-services.json a upravil Gradle.

1. Otevřeme/vytvoříme projekt **myapp010asharedtasklist** v Android Studiu.
2. V horním menu klikneme na **Tools → Firebase**.
3. V pravém panelu zvolíme **Cloud Firestore → Get started with Cloud Firestore**.
4. V sekci **Connect your app to Firebase** klikneme na tlačítko **Connect to Firebase**.
5. Vybereme náš vytvořený Firebase projekt.
6. Potvrdíme připojení a počkáme na dokončení.

<img width="651" height="326" alt="image" src="https://github.com/user-attachments/assets/46408ea3-0a33-4a40-8864-5711eb3226f3" />

Po úspěšném připojení Android Studio automaticky:
- stáhne soubor **google-services.json** do složky `app/`,

https://firebase.google.com/docs/firestore/quickstart#android

## 2.1) Vytvoření databáze ve Firestore
- Otevřeme Firebase Console (https://console.firebase.google.com/)
- Vybereme svůj projekt.
- Povolíme Firestore
  - Na levém panelu klikneme na **Build > Firestore Database**
  - Klikneme na **Create Database** a vybereme **Start in test mode** (testovací režim, povolené čtení i zápis).

Pokud vybereme **Start in production mode**, bude potřeba upravit **rules**

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```
## 2.2) Úprava Gradle

### Projektový Gradle


```
id("com.google.gms.google-services") version "4.6.0" apply false
```

#### Co dělá řádek `id("com.google.gms.google-services") version "4.6.0" apply false`?

Tento řádek v projektovém `build.gradle.kts` plní dvě důležité funkce:

* **Načítá `google-services.json`:** Plugin `google-services` při každém sestavení aplikace přečte konfigurační soubor `google-services.json` (který jsme stáhli z Firebase) a automaticky z něj vygeneruje nastavení (ID projektu, API klíč apod.), aby aplikace věděla, ke kterému Firebase projektu se má připojit. Bez něj by Firestore vůbec nevěděl, kam data posílat.
* **Část `apply false`:** Říká Gradle: *„Stáhni si tento plugin ve verzi 4.6.0 a měj ho připravený pro projekt, ale nespouštěj ho tady na kořenové úrovni.“* Skutečně ho pak zapneme až v souboru `build.gradle.kts (Module :app)` řádkem `id("com.google.gms.google-services")` (tam už bez verze a bez `apply false`).

> **Přirovnání:** V projektovém Gradle si jen „koupíte nářadí a položíte ho do dílny“ (`apply false`), a v modulovém Gradle ho teprve vezmete do ruky a použijete na konkrétní aplikaci.


### Modulový Gradle
- do části `plugins` přidáme
```kotlin
id("com.google.gms.google-services")
```
#### Co dělá řádek `id("com.google.gms.google-services")` v modulovém Gradle?

Tento řádek v souboru `build.gradle.kts (Module :app)` plugin **skutečně zapne a použije** pro naši konkrétní aplikaci (zde už bez čísla verze, protože tu jsme určili v projektovém Gradle).

Při každém sestavení (buildu) aplikace pak udělá následující:

* **Přečte soubor `app/google-services.json`**, který jsme stáhli z Firebase.
* **Vygeneruje z něj interní nastavení** (API klíče, ID projektu, ID aplikace) do pomocných XML zdrojů ve složce `build/`.
* **Propojí kód s cloudem:** Díky těmto vygenerovaným údajům se knihovna Firestore (řádek `Firebase.firestore`) při spuštění aplikace sama automaticky přihlásí ke správnému Firebase projektu, aniž bychom museli v Kotlinu ručně zadávat jakákoliv hesla nebo adresy.

> **Bez tohoto řádku** by soubor `google-services.json` v projektu jen ležel a aplikace by při startu spadla s chybou, že Firebase nebyl inicializován.



- do části `dependencies` přidáme
```kotlin
    // Import the BoM for the Firebase platform
    implementation(platform("com.google.firebase:firebase-bom:35.2.0"))

    // Declare the dependency for the Cloud Firestore library
    // When using the BoM, you don't specify versions in Firebase library dependencies
    implementation("com.google.firebase:firebase-firestore")
```


```kotlin
buildFeatures {
    viewBinding = true
}
```

# 3) Vytvoření Layoutu (`activity_main.xml`)

Vytvoříme jednoduché rozložení s následujícími prvky:
- textové pole pro zadání úkolu,
- tlačítko pro přidání úkolu,
- seznam (RecyclerView) pro zobrazení úkolů.

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <EditText
        android:id="@+id/inputTask"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Nový úkol..."
        android:padding="12dp"
        android:layout_marginTop="32dp" />

    <Button
        android:id="@+id/buttonAdd"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Přidat"
        android:layout_marginTop="12dp" />

    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recyclerViewTasks"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_marginTop="16dp"
        android:layout_weight="1" />

</LinearLayout>
```

# 4) Datový model (`Task.kt`)

Vytvoříme jednoduchou datovou třídu (Data class), která bude představovat jeden úkol.

Třída bude obsahovat pouze dva atributy:
- `title` – text úkolu,
- `completed` – označení, zda je úkol splněný.

```kotlin
package com.example.myapp010asharedtasklist

data class Task(
    val title: String = "",
    val completed: Boolean = false
)

```

# 5) Vytvoření RecyclerView adapteru

Adapter bude mít jednoduché zobrazení:
- Text úkolu,
- Checkbox pro označení splněno,
- Ikonu pro smazání úkolu.

## 5.1) Vytvoření layoutu pro jednu položku seznamu (`item_task.xml`)

Vytvoříme soubor `app/src/main/res/layout/item_task.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal"
    android:padding="12dp"
    android:gravity="center_vertical">

    <CheckBox
        android:id="@+id/checkCompleted"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content" />

    <TextView
        android:id="@+id/textTitle"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_weight="1"
        android:layout_marginStart="12dp"
        android:textSize="16sp" />

    <ImageView
        android:id="@+id/imageDelete"
        android:layout_width="32dp"
        android:layout_height="32dp"
        android:padding="4dp"
        android:src="@drawable/baseline_delete_24"/>
</LinearLayout>
```

## 5.2) Vytvoření adapteru (`TaskAdapter.kt`)
Adapter bude mít dvě callback funkce:
- `onChecked(task)` – když student klikne na checkbox
- `onDelete(task)` – když klikne na smazání úkolu

Tyto akce později napojíme na Firestore.

```kotlin
package com.example.myapp010asharedtasklist

import androidx.recyclerview.widget.RecyclerView
import android.view.LayoutInflater
import android.view.ViewGroup
import com.example.myapp010asharedtasklist.databinding.ItemTaskBinding

// Adapter obsluhuje zobrazení seznamu úkolů v RecyclerView.
// Přijímá list úkolů a callbacky pro změnu stavu a smazání.
class TaskAdapter(
    private var tasks: List<Task>,
    private val onChecked: (Task) -> Unit,  // zavolá se při kliknutí na checkbox
    private val onDelete: (Task) -> Unit     // zavolá se při kliknutí na ikonu smazání
) : RecyclerView.Adapter<TaskAdapter.TaskViewHolder>() {

    // ViewHolder drží jeden řádek seznamu (item_task.xml) a jeho view binding.
    inner class TaskViewHolder(val binding: ItemTaskBinding) :
        RecyclerView.ViewHolder(binding.root)

    // Vytvoření nového ViewHolderu – vytvoří se layout jednoho řádku.
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): TaskViewHolder {
        val binding = ItemTaskBinding.inflate(
            LayoutInflater.from(parent.context), parent, false
        )
        return TaskViewHolder(binding)
    }

    // Naplnění dat pro jeden řádek – nastavíme text, checkbox a tlačítko delete.
    override fun onBindViewHolder(holder: TaskViewHolder, position: Int) {
        val task = tasks[position]

        // Nastaví text úkolu
        holder.binding.textTitle.text = task.title

        // 1. Nejprve odpojíme starý listener, aby se nespustil při programové změně
        holder.binding.checkCompleted.setOnCheckedChangeListener(null)

        // 2. Nastaví zaškrtnutí checkboxu podle hodnoty v objektu
        holder.binding.checkCompleted.isChecked = task.completed

        // 3. Teprve teď připojíme listener pro změnu stavu checkboxu uživatelem
        holder.binding.checkCompleted.setOnCheckedChangeListener { _, _ ->
            onChecked(task)
        }

        // Listener pro smazání úkolu
        holder.binding.imageDelete.setOnClickListener {
            onDelete(task)
        }
    }

    // Počet položek v seznamu
    override fun getItemCount() = tasks.size

    // Aktualizace seznamu – nahradí starý list novým a překreslí RecyclerView
    fun submitList(newList: List<Task>) {
        tasks = newList
        notifyDataSetChanged()
    }
}


```

# 6) Propojení RecyclerView a Firestore v MainActivity
Nyní připravíme `MainActivity.kt`, kde:
- inicializujeme ViewBinding,
- vytvoříme adapter a nastavíme ho do RecyclerView,
- připojíme se na Firestore,
- zapneme realtime posluchač změn (READ),
- implementujeme přidání úkolu (CREATE),
- implementujeme změnu stavu (UPDATE),
- implementujeme mazání (DELETE).


```kotlin
package com.example.myapp010asharedtasklist

import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import androidx.recyclerview.widget.LinearLayoutManager
import com.example.myapp010asharedtasklist.databinding.ActivityMainBinding
import com.google.firebase.Firebase
import com.google.firebase.firestore.FirebaseFirestore
import com.google.firebase.firestore.firestore

class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding
    private lateinit var db: FirebaseFirestore
    private lateinit var adapter: TaskAdapter

    private val collectionName = "tasks_2026"

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        db = Firebase.firestore

        // Nastavení adapteru
        adapter = TaskAdapter(
            tasks = emptyList(),
            onChecked = { task -> toggleCompleted(task) },
            onDelete = { task -> deleteTask(task) }
        )

        binding.recyclerViewTasks.adapter = adapter
        binding.recyclerViewTasks.layoutManager = LinearLayoutManager(this)

        // Přidání úkolu
        binding.buttonAdd.setOnClickListener {
            val title = binding.inputTask.text.toString().trim()
            if (title.isNotEmpty()) {
                addTask(title)
                binding.inputTask.text.clear()
            }
        }

        // Realtime sledování Firestore
        listenForTasks()
    }

    private fun addTask(title: String) {
        val task = Task(title = title, completed = false)
        db.collection(collectionName).add(task)
    }

    private fun toggleCompleted(task: Task) {
        // Vyhledá v databázi všechny dokumenty, které mají stejné title jako kliknutý úkol
        db.collection(collectionName)
            .whereEqualTo("title", task.title)
            .get()
            .addOnSuccessListener { docs ->
                // Pro každý nalezený dokument změní hodnotu "completed" na opačnou
                for (doc in docs) {
                    db.collection(collectionName)
                        .document(doc.id)
                        .update("completed", !task.completed)
                }
            }
    }

    private fun deleteTask(task: Task) {
        db.collection(collectionName)
            .whereEqualTo("title", task.title)
            .get()
            .addOnSuccessListener { docs ->
                for (doc in docs) {
                    db.collection(collectionName)
                        .document(doc.id)
                        .delete()
                }
            }
    }

    private fun listenForTasks() {
        db.collection(collectionName)
            // Sleduje kolekci v reálném čase
            .addSnapshotListener { snapshots, _ ->
                // Převede dokumenty z Firestore na seznam objektů Task
                val taskList = snapshots?.toObjects(Task::class.java) ?: emptyList()
                // Aktualizuje RecyclerView novým seznamem úkolů
                adapter.submitList(taskList)
            }
    }
}
```

# Relační databáze (SQL) vs. Cloud Firestore (NoSQL)

Tento přehled shrnuje hlavní rozdíly mezi klasickou relační databází a cloudovou dokumentovou databází **Firebase Firestore**, včetně vysvětlení automaticky generovaných identifikátorů dokumentů.

---

## Co jsou ty 20znakové řetězce ve Firestore?

Řetězce jako `ElXS6593Kpw5H4Y70gV3` nebo `VZmjHvOptmLlhuM0Cl5h` jsou **automaticky vygenerovaná ID dokumentů (Document ID)**. V relační databázi by tomu odpovídal **primární klíč (`id`)** s `AUTO_INCREMENT`.

### Proč jsou to náhodné znaky a ne `1, 2, 3`?

1. **Offline režim bez kolizí:**  
   Když dva uživatelé bez internetu (offline) přidají nový úkol, u klasického číslování `1, 2, 3` by oba vytvořili záznam s `id = 5` a po připojení by nastal konflikt. Náhodný 20znakový řetězec si vygeneruje rovnou klientské zařízení a pravděpodobnost kolize je prakticky nulová.
2. **Škálování a rozložení zátěže:**  
   Firestore ukládá data distribuovaně na tisíce serverů seřazená podle ID. Kdyby ID rostla postupně (`1, 2, 3...`), všechny nové zápisy by neustále zatěžovaly jeden a ten samý server. Náhodná ID rozprostřou zátěž rovnoměrně.
3. **Souvislost s kódem v Androidu:**  
   Náhodná ID vznikají díky metodě `.add(task)`:
   ```kotlin
   db.collection("tasks_2026").add(task)
   ```
   Pokud bychom si chtěli určit vlastní ID dokumentu, použili bychom `.document("moje_id").set(task)`.

---

## Srovnání: Relační DB (SQL) vs. Firestore (NoSQL)

| Koncept | Relační databáze (MySQL, PostgreSQL, SQLite) | Firestore (NoSQL – dokumentová) |
| :--- | :--- | :--- |
| **Struktura** | Tabulka (`Table`) | Kolekce (`Collection`, např. `tasks_2026`) |
| **Jeden záznam** | Řádek (`Row`) | Dokument (`Document`) – vypadá jako JSON objekt |
| **Atribut** | Sloupec (`Column`) | Pole (`Field`, např. `title`, `completed`) |
| **Identifikátor** | Primární klíč (`id = 1, 2, 3...`) | Document ID (`ElXS6593Kpw5H4Y70gV3`) |
| **Schéma (struktura)** | **Pevné** – každý řádek musí mít stejné sloupce. | **Volné (schemaless)** – jeden dokument může mít 2 pole, jiný ve stejné kolekci klidně 5. |
| **Vztahy mezi daty** | Cizí klíče a spojování tabulek (`JOIN`). | Data se často duplikují nebo vnořují (podkolekce uvnitř dokumentu). |
| **Aktualizace v aplikaci** | Aplikace se musí sama zeptat (`SELECT`), jestli je něco nového. | **Real-time** – databáze sama odešle změnu do aplikace (`addSnapshotListener`). |

---

## Tip

Volnost schématu (*schemaless*) lze názorně ukázat přímo ve **Firebase Console**:
- Otevřete libovolný jeden dokument v kolekci `tasks_2026`.
- Klikněte na **+ Add field** a přidejte nové pole (např. `priority: 1`).
- Ostatní dokumenty v kolekci zůstanou beze změny a není potřeba provádět žádnou migraci ani `ALTER TABLE`, jako tomu bývá u SQL databází.