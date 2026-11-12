## 2) Databázová vrstva aplikace - Entity - Note.kt

- Vytvoříme složku/package `data` a v ní `Data class` soubor `Note.kt`.
- Tento soubor představuje jednu tabulku v databázi – tzv. Entity.
- Každá instance třídy Note odpovídá jednomu řádku v tabulce.
- Pomocí anotace `@Entity` Room pozná, že má podle této třídy vytvořit tabulku, a anotace `@PrimaryKey` určuje, který sloupec bude unikátní identifikátor (ID).


```kotlin
package com.example.myapp009amynotehub.data

import androidx.room3.Entity
import androidx.room3.PrimaryKey

@Entity(tableName = "note_table")
data class Note(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,  // ID poznámky, automaticky generované
    val title: String, // Název poznámky
    val content: String // Obsah poznámky
)

```

## 3) Databázová vrstva aplikace - Dao - NoteDao.kt

- Ve složce `data` vytvoříme `Interface` soubor `NoteDao.kt`.
- Jedná se o vytvoření DAO (Data Access Object) rozhraní, které nám umožní manipulaci s daty (CRUD operace) v tabulce Note.
- DAO je rozhraní, které slouží jako prostředník mezi aplikací a databází.
- V DAO definujeme metody pro práci s daty – tedy jak budeme z tabulky číst, vkládat, mazat nebo aktualizovat záznamy.
- Anotace `@Dao`: Funguje jako „objednávka“ pro Room. Říkáme jí, že tento soubor obsahuje naše požadavky na práci s databází, a Room podle nich na pozadí automaticky vygeneruje potřebný SQL kód a složitou logiku pro připojení, takže to nemusíme psát ručně.

```kotlin
package com.example.myapp009amynotehub.data

import androidx.room3.Dao
import androidx.room3.Delete
import androidx.room3.Insert
import androidx.room3.Query
import androidx.room3.Update
import kotlinx.coroutines.flow.Flow


@Dao
interface NoteDao {

    // CREATE - Vloží novou poznámku do databáze
    @Insert
    suspend fun insert(note: Note)

    // READ - Načte všechny poznámky a vrátí je jako Flow, které umožňuje pozorování změn
    @Query("SELECT * FROM note_table ORDER BY id DESC")
    fun getAllNotes(): Flow<List<Note>>

    // UPDATE - Aktualizuje existující poznámku
    @Update
    suspend fun update(note: Note)

    // DELETE - Smaže poznámku
    @Delete
    suspend fun delete(note: Note)

}
```

## 4) Databázová vrstva aplikace - Database - NoteHubDatabase.kt

- Ve složce `data` vytvoříme `class` soubor `NoteHubDatabase.kt`.
- V něm definujeme třídu, která bude představovat hlavní databázovou třídu Room – bude určovat, jaké entity (tabulky) databáze obsahuje a jaké DAO poskytuje.
- Bude se jednat o `abstract class`, protože Room automaticky vygeneruje její konkrétní implementaci při kompilaci.
- My pouze určujeme, jak má databáze vypadat, ale neimplementujeme její metody ručně.
- Zjednodušeně: třída `NoteHubDatabase` je návrh databáze, podle kterého si Room vygeneruje vlastní „skutečnou“ třídu, kterou pak aplikace používá.


```kotlin
package com.example.myapp009amynotehub.data

import androidx.room3.Database
import androidx.room3.RoomDatabase

@Database(
    entities = [Note::class],
    version = 1,
    exportSchema = false
)

abstract class NoteHubDatabase : RoomDatabase() {
    abstract fun noteDao(): NoteDao
}
```

## 5) Databázová vrstva aplikace - Správa instance databáze - NoteHubDatabaseInstance.kt

- Ve složce `data` vytvoříme `object` soubor `NoteHubDatabaseInstance.kt`.
- Jedná se o singleton, který se stará o přístup k databázi.
- Tím zajistíme, že se databáze vytvoří jen jednou (v rámci procesu aplikace používáme jednu instanci databáze) a používá se ve všech částech aplikace společně.
- _Poznámka: Singleton je návrhový vzor, který zajišťuje, že v celé aplikaci existuje právě jedna instance určité třídy - u databází je to důležité kvůli výkonu a správné synchronizaci přístupů k datům.._ 


```kotlin
package com.example.myapp009amynotehub.data

import android.content.Context
import androidx.room3.Room
import androidx.sqlite.driver.AndroidSQLiteDriver

object NoteHubDatabaseInstance {

    /*@Volatile znamená, že proměnná je viditelná pro všechna vlákna okamžitě. */
    /* V praxi: když se v jednom vlákně změní hodnota (např. INSTANCE databáze),
       ostatní vlákna uvidí tu novou hodnotu hned — ne až po zpoždění z cache paměti. */
    @Volatile
    private var INSTANCE: NoteHubDatabase? = null


    /**
     * Vrátí instanci databáze. Pokud ještě neexistuje, vytvoří ji.
     */
    fun getDatabase(context: Context): NoteHubDatabase {
        return INSTANCE ?: synchronized(this) {
            val instance = Room.databaseBuilder(
                context.applicationContext,
                NoteHubDatabase::class.java,
                "notehub_database"
            )

                //.setDriver(AndroidSQLiteDriver()) // NOVINKA V ROOM 3: Nastavení ovladače pro Android
                .build()
            INSTANCE = instance
            instance
        }
    }

}
```