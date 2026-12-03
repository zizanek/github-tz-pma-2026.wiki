# Praktická ukázka: MyApp013aNavigationDemo

Vytvořte nový projekt (**Empty Views Activity**) s názvem `MyApp013aNavigationDemo` (package name `com.example.myapp013anavigationdemo`).

## 1. Gradle (`build.gradle.kts` – Module :app)

Do sekce `dependencies` přidejte knihovny pro Navigation Component:

```kotlin
implementation("androidx.navigation:navigation-fragment-ktx:2.10.2")
implementation("androidx.navigation:navigation-ui-ktx:2.10.2")
```

Do sekce `android` zapněte **ViewBinding**:

```kotlin
buildFeatures {
    viewBinding = true
}
```

Po úpravě klikněte na **Sync Now**.

---

## 2. Vytvoření fragmentů

V balíčku `com.example.myapp013anavigationdemo` vytvořte podbalíček `ui` (`New` → `Package` → `ui`).

Uvnitř balíčku `ui` vytvořte 4 fragmenty přes `New` → `Fragment` → `Fragment (Blank)`:
1. `HomeFragment`
2. `ProfileFragment`
3. `SettingsFragment`
4. `AboutFragment`

V jejich XML layoutech (např. `fragment_home.xml`) upravte text, aby bylo při přepínání hned vidět, na jaké obrazovce se nacházíte:

```xml
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".ui.HomeFragment">

    <TextView
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:gravity="center"
        android:text="HOME FRAGMENT"
        android:textSize="24sp" />

</FrameLayout>
```

*(Obdobně upravte text i v `fragment_profile.xml`, `fragment_settings.xml` a `fragment_about.xml`.)*

---

## 3. Navigační mapa: `nav_graph.xml`

Konfigurační soubor pro Navigation Component slouží jako **mapa navigace** – obsahuje všechny obrazovky (fragmenty) a jejich názvy (`android:label`), které se automaticky propisují do horní lišty.

Vytvoříme přes:
- `res` → `New` → `Android Resource File`
- File name: `nav_graph`
- Resource type: `Navigation`

```xml
<?xml version="1.0" encoding="utf-8"?>
<navigation xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/nav_graph"
    app:startDestination="@id/homeFragment">

    <fragment
        android:id="@+id/homeFragment"
        android:name="com.example.myapp013anavigationdemo.ui.HomeFragment"
        android:label="Home" />

    <fragment
        android:id="@+id/profileFragment"
        android:name="com.example.myapp013anavigationdemo.ui.ProfileFragment"
        android:label="Profile" />

    <fragment
        android:id="@+id/settingsFragment"
        android:name="com.example.myapp013anavigationdemo.ui.SettingsFragment"
        android:label="Settings" />

    <fragment
        android:id="@+id/aboutFragment"
        android:name="com.example.myapp013anavigationdemo.ui.AboutFragment"
        android:label="About" />

</navigation>
```

---

## 4. Vytvoření menu: `bottom_menu.xml` a `drawer_menu.xml`

Soubory ve složce `res/menu` definují **seznam klikatelných položek** (jejich název, ikonu a ID), které se zobrazí v jednotlivých navigačních prvcích:

- **`bottom_menu.xml`** – položky pro **spodní navigační lištu (`BottomNavigationView`)**, která je na obrazovce stále viditelná. Každá položka má proto vlastní ikonu (`android:icon`) a krátký popisek (`android:title`).
- **`drawer_menu.xml`** – položky pro **vysouvací boční menu (`NavigationView`)**, které se otevírá kliknutím na hamburger ikonu nebo potažením z levého okraje.

> **Co rozhoduje o tom, jaké to bude menu?**  
> Samotné názvy souborů (`bottom_menu.xml`, `drawer_menu.xml`) jsou **libovolné** (musí obsahovat jen malá písmena, čísla a podtržítka). O tom, kde se které menu zobrazí, rozhoduje až propojení přes atribut `app:menu` v souboru `activity_main.xml`:
> - `BottomNavigationView` načte menu zadané ve svém `app:menu="@menu/bottom_menu"`
> - `NavigationView` (boční panel) načte menu zadané ve svém `app:menu="@menu/drawer_menu"`
>
> *(V této ukázce mají obě menu stejné 4 položky, takže by teoreticky šel použít i jeden společný soubor. Oddělené soubory se ale používají proto, že v reálných aplikacích bývá jejich obsah odlišný – spodní lišta drží jen 3–5 hlavních sekcí, zatímco boční menu obsahuje i doplňkové položky jako Nápověda, O aplikaci nebo Odhlášení.)*

> **Důležité:** Hodnoty `android:id` u jednotlivých položek menu se musí **přesně shodovat** s `android:id` fragmentů v `nav_graph.xml`. Díky tomu Navigation Component automaticky pozná, jaký fragment má po kliknutí otevřít.

Vytvoříme přes:
- `res` → `New` → `Android Resource File`
- Resource type: `Menu`

**`res/menu/bottom_menu.xml`**
```xml
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android">
    <item
        android:id="@+id/homeFragment"
        android:title="Home"
        android:icon="@android:drawable/ic_menu_view" />

    <item
        android:id="@+id/profileFragment"
        android:title="Profile"
        android:icon="@android:drawable/ic_menu_myplaces" />

    <item
        android:id="@+id/settingsFragment"
        android:title="Settings"
        android:icon="@android:drawable/ic_menu_preferences" />

    <item
        android:id="@+id/aboutFragment"
        android:title="About"
        android:icon="@android:drawable/ic_menu_agenda" />
</menu>
```

**`res/menu/drawer_menu.xml`**
```xml
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android">
    <item
        android:id="@+id/homeFragment"
        android:title="Home" />

    <item
        android:id="@+id/profileFragment"
        android:title="Profile" />

    <item
        android:id="@+id/settingsFragment"
        android:title="Settings" />

    <item
        android:id="@+id/aboutFragment"
        android:title="About" />
</menu>
```

---

## 5. Layout `activity_main.xml`

Kořenový `DrawerLayout` obaluje jak hlavní obsah obrazovky (`LinearLayout`), tak vysouvací boční menu (`NavigationView`). Právě zde se pomocí atributů `app:menu` přiřazují vytvořené soubory k jednotlivým navigačním prvkům. Atribut `fitsSystemWindows="true"` zajistí, že horní lišta ani spodní navigace nezajedou pod systémové lišty telefonu.

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.drawerlayout.widget.DrawerLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:id="@+id/drawerLayout"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:fitsSystemWindows="true">

    <LinearLayout
        android:orientation="vertical"
        android:layout_width="match_parent"
        android:layout_height="match_parent">

        <com.google.android.material.appbar.MaterialToolbar
            android:id="@+id/toolbar"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:background="?attr/colorPrimary"
            app:titleTextColor="@android:color/white" />

        <androidx.fragment.app.FragmentContainerView
            android:id="@+id/nav_host_fragment"
            android:name="androidx.navigation.fragment.NavHostFragment"
            android:layout_width="match_parent"
            android:layout_height="0dp"
            android:layout_weight="1"
            app:navGraph="@navigation/nav_graph"
            app:defaultNavHost="true" />

        <com.google.android.material.bottomnavigation.BottomNavigationView
            android:id="@+id/bottomNav"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            app:menu="@menu/bottom_menu" />
    </LinearLayout>

    <com.google.android.material.navigation.NavigationView
        android:id="@+id/drawerNav"
        android:layout_width="wrap_content"
        android:layout_height="match_parent"
        android:layout_gravity="start"
        app:menu="@menu/drawer_menu" />

</androidx.drawerlayout.widget.DrawerLayout>
```

---

## 6. Propojení navigace: `MainActivity.kt`

V `MainActivity` propojíme `NavController` s horní lištou (`Toolbar`), spodní navigací (`BottomNavigationView`) i vysouvacím menu (`NavigationView`). Díky `AppBarConfiguration` a metodě `onSupportNavigateUp()` bude vlevo nahoře správně fungovat hamburger ikona pro otevření Draweru.

```kotlin
package com.example.myapp013anavigationdemo

import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import androidx.navigation.NavController
import androidx.navigation.fragment.NavHostFragment
import androidx.navigation.ui.AppBarConfiguration
import androidx.navigation.ui.navigateUp
import androidx.navigation.ui.setupActionBarWithNavController
import androidx.navigation.ui.setupWithNavController
import com.example.myapp013anavigationdemo.databinding.ActivityMainBinding

class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding
    private lateinit var navController: NavController
    private lateinit var appBarConfiguration: AppBarConfiguration

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        val navHost = supportFragmentManager
            .findFragmentById(R.id.nav_host_fragment) as NavHostFragment
        navController = navHost.navController

        // Nastavíme Toolbar jako ActionBar
        setSupportActionBar(binding.toolbar)

        // Definujeme hlavní obrazovky a propojíme je s DrawerLayoutem (zobrazí hamburger ikonu)
        appBarConfiguration = AppBarConfiguration(
            setOf(
                R.id.homeFragment,
                R.id.profileFragment,
                R.id.settingsFragment,
                R.id.aboutFragment
            ),
            binding.drawerLayout
        )

        // Propojení Toolbaru, Bottom Navigation a Draweru s NavControllerem
        setupActionBarWithNavController(navController, appBarConfiguration)
        binding.bottomNav.setupWithNavController(navController)
        binding.drawerNav.setupWithNavController(navController)
    }

    // Zajišťuje reakci na kliknutí na hamburger ikonu / šipku zpět v Toolbaru
    override fun onSupportNavigateUp(): Boolean {
        return navController.navigateUp(appBarConfiguration) || super.onSupportNavigateUp()
    }
}
```