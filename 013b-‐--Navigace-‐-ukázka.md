## Gradle

```kotlin
implementation("androidx.navigation:navigation-fragment-ktx:2.9.6")
implementation("androidx.navigation:navigation-ui-ktx:2.9.6")
```


```kotlin
buildFeatures {
        viewBinding = true
    }
```
---
## Layout `activity_main.xml`

```xml
<androidx.drawerlayout.widget.DrawerLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <LinearLayout
        android:orientation="vertical"
        android:layout_width="match_parent"
        android:layout_height="match_parent">

        <com.google.android.material.appbar.MaterialToolbar
            android:id="@+id/toolbar"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:background="?attr/colorPrimary"
            android:title="Navigation Demo"/>

        <fragment
            android:id="@+id/nav_host_fragment"
            android:name="androidx.navigation.fragment.NavHostFragment"
            android:layout_width="match_parent"
            android:layout_height="0dp"
            android:layout_weight="1"
            app:navGraph="@navigation/nav_graph"
            app:defaultNavHost="true"/>

        <com.google.android.material.bottomnavigation.BottomNavigationView
            android:id="@+id/bottomNav"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            app:menu="@menu/bottom_menu"/>
    </LinearLayout>

    <com.google.android.material.navigation.NavigationView
        android:id="@+id/drawerNav"
        android:layout_width="wrap_content"
        android:layout_height="match_parent"
        android:layout_gravity="start"
        app:menu="@menu/drawer_menu"/>

</androidx.drawerlayout.widget.DrawerLayout>
```
---
## Navigační mapa: `nav_graph.xml`
- Konfigurační soubor pro Navigation Component – oficiální systém od Googlu pro práci s navigací ve fragmentové aplikaci.
- Slouží jako **mapa navigace**
  - Obsahuje všechny obrazovky (fragmenty) a možné přechody mezi nimi. 
Vytvoříme přes:
- `Res` → `New` →`Android Resource File`
- Resource type: `Navigation` 


```xml
<?xml version="1.0" encoding="utf-8"?>
<navigation xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/nav_graph"
    app:startDestination="@id/homeFragment">
    
    <fragment
        android:id="@+id/homeFragment"
        android:name="com.example.myapp016anavigationdemo.ui.HomeFragment"/>

    <fragment
        android:id="@+id/profileFragment"
        android:name="com.example.myapp016anavigationdemo.ui.ProfileFragment"/>

    <fragment
        android:id="@+id/settingsFragment"
        android:name="com.example.myapp016anavigationdemo.ui.SettingsFragment"/>

    <fragment
        android:id="@+id/aboutFragment"
        android:name="com.example.myapp016anavigationdemo.ui.AboutFragment"/>

</navigation>
```

---
## Vytvoření menu `bottom_menu.xml` a `drawer_menu.xml`

Vytvoříme přes:
- `Res` → `New` →`Android Resource File`
- Resource type: `Menu` 


**bottom_menu.xml**
```xml
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android">
    <item
        android:id="@+id/homeFragment"
        android:title="Home"
        android:icon="@android:drawable/ic_menu_view"/>

    <item
        android:id="@+id/profileFragment"
        android:title="Profile"
        android:icon="@android:drawable/ic_menu_myplaces"/>

    <item
        android:id="@+id/settingsFragment"
        android:title="Settings"
        android:icon="@android:drawable/ic_menu_preferences"/>

    <item
        android:id="@+id/aboutFragment"
        android:title="About"
        android:icon="@android:drawable/ic_menu_agenda""/>
</menu>
```

**drawer_menu.xml**
```xml
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android">

    <item
        android:id="@+id/homeFragment"
        android:title="Home"/>

    <item
        android:id="@+id/profileFragment"
        android:title="Profile"/>

    <item
        android:id="@+id/settingsFragment"
        android:title="Settings"/>

    <item
        android:id="@+id/aboutFragment"
        android:title="About"/>
</menu>

```


---
## Propojení navigace: `MainActivity.kt`

```kotlin
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import androidx.core.view.WindowInsetsCompat
import androidx.navigation.NavController
import androidx.navigation.fragment.NavHostFragment
import androidx.navigation.ui.setupActionBarWithNavController
import androidx.navigation.ui.setupWithNavController
import com.google.android.material.appbar.MaterialToolbar
import com.google.android.material.bottomnavigation.BottomNavigationView
import com.google.android.material.navigation.NavigationView

class MainActivity : AppCompatActivity() {

    private lateinit var navController: NavController

    override fun onCreate(savedInstanceState: Bundle?) {

        super.onCreate(savedInstanceState)

        setContentView(R.layout.activity_main)

        val navHost = supportFragmentManager
            .findFragmentById(R.id.nav_host_fragment) as NavHostFragment
        navController = navHost.navController

        // Najdeme toolbar
        val toolbar = findViewById<MaterialToolbar>(R.id.toolbar)

        // Nastavíme ho jako ActionBar
        setSupportActionBar(toolbar)

        // Až teď může NavigationUI pracovat s ActionBarem
        setupActionBarWithNavController(navController)

        findViewById<BottomNavigationView>(R.id.bottomNav)
            .setupWithNavController(navController)

        findViewById<NavigationView>(R.id.drawerNav)
            .setupWithNavController(navController)
    }
}

```

---
## Vytvoření fragmentů
- vytvoříme si package `ui`
- `New` → `Fragment` → `Fragment (Blank)`
- název fragmentu: `HomeFragment`

```xml
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".ui.HomeFragment">

    <!-- TODO: Update blank fragment layout -->
    <TextView
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:text="HOME FRAGMENT" />

</FrameLayout>
```

- název fragmentu: `ProfileFragment`
- název fragmentu: `SettingsFragment`
- název fragmentu: `AboutFragment`