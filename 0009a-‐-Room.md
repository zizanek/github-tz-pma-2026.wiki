# Úvod do Room Database (Android)

- Room je **součást Android Jetpacku**, která zjednodušuje práci s databází **SQLite**.  
- Umožňuje ukládat data přímo do zařízení (offline), ale místo psaní SQL dotazů se pracuje s **objekty (entity)** a **rozhraními (DAO)**.
- Funguje jako abstraktní vrstva nad SQLite, která vývojářům ulehčuje práci s databází.
---

## Základní princip

Room má tři hlavní části:

### 1. Entity (tabulka)
- Třída s anotací `@Entity`
- Každý objekt = jeden řádek v tabulce

```kotlin
@Entity
data class Note(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val title: String,
    val content: String
)
```

### 2. DAO (Data Access Object)
- Rozhraní s metodami pro práci s daty
- Používá se `@Insert`, `@Update`, `@Delete`, `@Query`

```kotlin
@Dao
interface NoteDao {
    @Insert
    suspend fun insert(note: Note)

    @Query("SELECT * FROM Note")
    suspend fun getAll(): List<Note>
}
```

### 3. Database
- Abstraktní třída s anotací `@Database`
- Spojuje entity a DAO

```kotlin
@Database(entities = [Note::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
    abstract fun noteDao(): NoteDao
}
```

---

## Použití v aplikaci

```kotlin
val db = Room.databaseBuilder(
    context,
    AppDatabase::class.java, "notes.db"
).build()

val noteDao = db.noteDao()
```

---

## Shrnutí

| Pojem | Význam |
|-------|--------|
| **Room** | Objektová vrstva nad SQLite |
| **Entity** | Tabulka v databázi |
| **DAO** | Operace nad daty (insert, select, delete…) |
| **Database** | Spojuje entity a DAO |
| **Výhoda** | Bezpečnější, přehlednější, méně chyb než čisté SQL |

---

> Room = jednoduchý způsob, jak uložit a načíst data v Android aplikaci pomocí objektů místo SQL dotazů.

---
---

## Je Room lepší než klasické SQL dotazy?

Ve většině případů **ano**. Room přináší několik klíčových výhod oproti přímému používání SQLite:

---

### Výhody Room

1. **Bezpečnost a kontrola chyb**  
   - Room kontroluje SQL dotazy už při **kompilaci**, ne až za běhu.  
   - Pokud uděláme chybu v SQL (např. špatný název sloupce), Android Studio ji hned zvýrazní.

2. **Jednodušší práce s objekty**  
   - Místo práce s `Cursor` objekty používáme přímo **datové třídy (Entity)**.  
   - Data se mapují automaticky mezi objektem a tabulkou.

3. **Podpora Coroutines a LiveData / Flow**  
   - Lze snadno sledovat změny v databázi.  
   - Perfektní pro **reaktivní aplikace** (např. poznámky, úkoly, statistiky).

4. **Méně boilerplate kódu**  
   - Stačí pár anotací (`@Insert`, `@Query`, `@Update`…) místo dlouhého kódu s SQL.

---

## Nevýhoda Room

- Je to **další vrstva navíc**, takže u **velmi složitých nebo speciálních SQL dotazů** může být přímé SQLite o něco rychlejší.  
- Nicméně rozdíl je pro běžné aplikace zanedbatelný.

---

## Shrnutí

| Aspekt | Room | Klasické SQL |
|--------|------|---------------|
| Bezpečnost | ✅ kontrola při kompilaci | ❌ chyba až za běhu |
| Čitelnost | ✅ vysoká | ⚠️ nízká |
| Práce s objekty | ✅ automatická | ❌ ruční |
| Rychlost | ⚠️ o něco pomalejší | ✅ mírně rychlejší |
| Doporučení | ✅ ideální pro běžné aplikace | ⚠️ pro speciální případy |

---

> Pro studentské a běžné aplikace je **Room jasná volba** – přehlednější, bezpečnější a moderní.


