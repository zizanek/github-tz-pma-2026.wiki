## 17) Přidání dalších atributů k poznámce
- k poznámce přidáme automatické časové razítko (`createdAt`) -
- k poznámce přidáme atribut kategorie (`category`) - třeba spinner

### 17.1) Úprava `Note.kt`
- přidáme další atributy

<details>
  <summary>Zdrojový kód</summary>

```kotlin
    // nový atribut 1 — timestamp
    val createdAt: Long = System.currentTimeMillis(),

    // nový atribut 2 — kategorie
    val category: String = "General"
```
</details>



- celý aktuální kód `Note.kt`

<details>
  <summary>Zdrojový kód</summary>

```kotlin
package com.example.myapp012amynotehub.data

import androidx.room.Entity
import androidx.room.PrimaryKey

@Entity(tableName = "note_table")
data class Note(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,  // ID poznámky, automaticky generované
    val title: String, // Název poznámky
    val content: String, // Obsah poznámky

    // nový atribut 1 — timestamp
    val createdAt: Long = System.currentTimeMillis(),

    // nový atribut 2 — kategorie
    val category: String = "General"
)
```

</details>

### 17.2) Migrace DB
- úprava verze v souboru `NoteHubDatabase.kt`

<details>
  <summary>Zdrojový kód</summary>

```kotlin
@Database(
    entities = [Note::class],
    version = 2,
    exportSchema = false
)   
```

</details>

- přidáme migraci `MIGRATION_1_2` do `NoteHubDatabaseInstance.kt`

<details>
  <summary>Zdrojový kód</summary>

```kotlin
     /**
     * MIGRACE z verze 1 na 2:
     * Přidáme dva nové sloupce:
     * - createdAt (Long)
     * - category (String)
     */
    private val MIGRATION_1_2 = object : Migration(1, 2) {
        override fun migrate(db: SupportSQLiteDatabase) {
            // Přidání createdAt (Long) – nesmí být NULL, proto DEFAULT
            db.execSQL(
                "ALTER TABLE note_table ADD COLUMN createdAt INTEGER NOT NULL DEFAULT 0"
            )

            // Přidání category (String) – nesmí být NULL, proto DEFAULT
            db.execSQL(
                "ALTER TABLE note_table ADD COLUMN category TEXT NOT NULL DEFAULT 'General'"
            )
        }
    }    
```
</details>


a ve funkci `getDatabase` přidáme do builderu

```kotlin
  .addMigrations(MIGRATION_1_2)
```

- celý aktuální kód `NoteHubDatabaseInstance.kt`

<details>
  <summary>Zdrojový kód</summary>

```kotlin
package com.example.myapp012amynotehub.data

import android.content.Context
import androidx.room.Room
import androidx.room.migration.Migration
import androidx.sqlite.db.SupportSQLiteDatabase


/**
 * Objekt, který zajišťuje, že v aplikaci bude existovat
 * pouze jedna instance databáze (tzv. Singleton).
 */

object NoteHubDatabaseInstance {

    /*@Volatile znamená, že proměnná je viditelná pro všechna vlákna okamžitě. */
    /* V praxi: když se v jednom vlákně změní hodnota (např. INSTANCE databáze),
       ostatní vlákna uvidí tu novou hodnotu hned — ne až po zpoždění z cache paměti. */
    @Volatile
    private var INSTANCE: NoteHubDatabase? = null


    /**
     * MIGRACE z verze 1 na 2:
     * Přidáme dva nové sloupce:
     * - createdAt (Long)
     * - category (String)
     */
    private val MIGRATION_1_2 = object : Migration(1, 2) {
        override fun migrate(db: SupportSQLiteDatabase) {
            // Přidání createdAt (Long) – nesmí být NULL, proto DEFAULT
            db.execSQL(
                "ALTER TABLE note_table ADD COLUMN createdAt INTEGER NOT NULL DEFAULT 0"
            )

            // Přidání category (String) – nesmí být NULL, proto DEFAULT
            db.execSQL(
                "ALTER TABLE note_table ADD COLUMN category TEXT NOT NULL DEFAULT 'General'"
            )
        }
    }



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
                .addMigrations(MIGRATION_1_2)
                .build()
            INSTANCE = instance
            instance
        }
    }
}    
```
</details>

- Aplikaci nyní spustíme (!!! pozor bez odinstalace).
- V emulátoru si můžeme pomocí nástroje App Inspection ověřit verzi pomocí SQL (Run Query).
- Samozřejmě také uvidíme přidané sloupce přímo v tabulce.
```sql
PRAGMA user_version;    
```


### 17.3) Jak na další migraci ???

- V anotaci @Database:

```kotlin
@Database(…, version = 3)
```

- Vytvoříme novou migraci v `NoteHubDatabaseInstance.kt`
- např. přidáme sloupec `color`

<details>
  <summary>Zdrojový kód</summary>

```kotlin
private val MIGRATION_2_3 = object : Migration(2, 3) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL(
            "ALTER TABLE note_table ADD COLUMN color TEXT NOT NULL DEFAULT 'yellow'"
        )
    }
}    
```
</details> 


- Přidáme migraci do builderu v `NoteHubDatabaseInstance.kt`

```kotlin
.addMigrations(MIGRATION_1_2, MIGRATION_2_3)    
```

### Souhrn:
Kdykoli přidáme nový sloupec, uděláme tři věci: 
- zvýšíme verzi,
- vytvoříme migraci,
- přidáme migraci do builderu.

<details>
  <summary>Zdrojový kód</summary>

```kotlin
xxx    
```
</details> 



