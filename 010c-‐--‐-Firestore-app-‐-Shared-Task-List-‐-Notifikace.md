# 7) Notifikace


## 7.1) Vytvoření Notification Channel 


V `MainActivity`:
```kotlin
private fun createNotificationChannel() {
    val channel = NotificationChannel(
        "tasks_channel",
        "Task Notifications",
        NotificationManager.IMPORTANCE_DEFAULT
    )

    val manager = getSystemService(NotificationManager::class.java)
    manager.createNotificationChannel(channel)
}
```
**Tato upravené verze funkce `createNotificationChannel()` funguje i na API 24**
```kotlin
private fun createNotificationChannel() {

    // NotificationChannel existuje až od Androidu O (API 26)
    if (android.os.Build.VERSION.SDK_INT >= android.os.Build.VERSION_CODES.O) {

        val channel = NotificationChannel(
            "tasks_channel",
            "Task Notifications",
            NotificationManager.IMPORTANCE_DEFAULT
        )

        val manager = getSystemService(NotificationManager::class.java)
        manager.createNotificationChannel(channel)
    }
}
```

V `onCreate()` přidáme:

```kotlin
createNotificationChannel()
```

---
## 7.2) Funkce pro zobrazení notifikace


```kotlin
   private fun showNotification(title: String, message: String) {

        val builder = NotificationCompat.Builder(this, "tasks_channel")
            .setSmallIcon(R.drawable.ic_launcher_foreground)  // můžeš dát i vlastní ikonu
            .setContentTitle(title)
            .setContentText(message)
            .setPriority(NotificationCompat.PRIORITY_DEFAULT)

        with(NotificationManagerCompat.from(this)) {
            notify(System.currentTimeMillis().toInt(), builder.build())
        }
    }
```

Pokud následující řádek

`notify(System.currentTimeMillis().toInt(), builder.build())`

identifikuje varování typu

_Call requires permission which may be rejected by user: code should explicitly check to see if permission is available (with checkPermission) or explicitly handle a potential `SecurityExceptio`_

**je nutné přidat do Manifestu následující řádek:**
```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
```

A je nyní potřeba i upravit i funkce `showNotification` na tuto variantu
```kotlin
private fun showNotification(title: String, message: String) {

    // Kontrola povolení pro notifikace (API 33+)
    if (Build.VERSION.SDK_INT >= 33) {
        if (ActivityCompat.checkSelfPermission(
                this,
                android.Manifest.permission.POST_NOTIFICATIONS
            ) != PackageManager.PERMISSION_GRANTED
        ) {
            return  // povolení není -> notifikaci nezobrazíme
        }
    }

    val builder = NotificationCompat.Builder(this, "tasks_channel")
        .setSmallIcon(R.drawable.ic_launcher_foreground)
        .setContentTitle(title)
        .setContentText(message)
        .setPriority(NotificationCompat.PRIORITY_DEFAULT)

    with(NotificationManagerCompat.from(this)) {
        notify(System.currentTimeMillis().toInt(), builder.build())
    }
}
```
---

a přidáme do `onCreate()` přidáme volání funkce
```kotlin
requestNotificationPermission()
```

A funkci `requestNotificationPermission()` vytvoříme na konci souboru:
- Tato funkce žádá uživatele o povolení zobrazovat notifikace, pokud to jeho zařízení vyžaduje.
- Od Androidu 13 (API 33) musí aplikace požádat o povolení pro notifikace, stejně jako o kameru nebo mikrofon.
- Starší Androidy (API 32 a méně) povolení nepotřebují.
- Tato funkce:
  - zkontroluje verzi Androidu, 
  - ověří, zda povolení už není uděleno, 
  - pokud chybí → zobrazí systémový dialog („Povolit této aplikaci zobrazovat oznámení?“)

```kotlin
private fun requestNotificationPermission() {
        if (Build.VERSION.SDK_INT >= 33) {
            if (ActivityCompat.checkSelfPermission(
                    this,
                    android.Manifest.permission.POST_NOTIFICATIONS
                ) != PackageManager.PERMISSION_GRANTED
            ) {
                ActivityCompat.requestPermissions(
                    this,
                    arrayOf(android.Manifest.permission.POST_NOTIFICATIONS),
                    1001
                )
            }
        }
    }
```

## 7.3) Volání notifikace přímo v `listenForTasks()`

- Mezi ostatní variables dáme: 
```kotlin
//proměnná pro uchování předchozího stavu seznamu
private var previousTasks: List<Task> = emptyList()
```


- Upravíme listener:
```kotlin
private fun listenForTasks() {
    db.collection("tasks")
        // Sleduje kolekci tasks v reálném čase
        .addSnapshotListener { snapshots, _ ->

            // Převede dokumenty z Firestore na seznam objektů Task
            val taskList = snapshots?.toObjects(Task::class.java) ?: emptyList()

            // Porovná starý a nový seznam (detekce změn)
            detectChanges(previousTasks, taskList)

            // Uložíme aktuální stav jako "předchozí"
            previousTasks = taskList

            // Aktualizuje RecyclerView novým seznamem úkolů
            adapter.submitList(taskList)
        }
}
```



---

## 7.4) Volání notifikace přímo v `detectChanges()`

```kotlin
// Porovná starý a nový seznam úkolů a zjistí, zda některý nebyl nově dokončen
private fun detectChanges(oldList: List<Task>, newList: List<Task>) {

    newList.forEach { newTask ->

        // Najdeme odpovídající úkol ve starém seznamu
        val oldTask = oldList.find { it.title == newTask.title }

        // Pokud dříve nebyl dokončený, ale teď je → zobrazíme notifikaci
        if (oldTask != null && !oldTask.completed && newTask.completed) {
            showNotification(
                "Úkol dokončen",
                "Úkol „${newTask.title}“ byl označen jako hotový."
            )
        }
    }
}
```



---

```xml

```