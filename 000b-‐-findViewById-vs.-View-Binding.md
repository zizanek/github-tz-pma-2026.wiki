# Propojení XML layoutu s Kotlinem: findViewById vs. View Binding

Při tvorbě uživatelského rozhraní pomocí XML layoutů existují dva základní způsoby, jak přistupovat k vizuálním prvkům (tlačítkům, textovým polím apod.) z kódu v jazyce Kotlin: starší přístup pomocí `findViewById` a moderní doporučený přístup pomocí **View Binding**.

---

## 1. Starší přístup: `findViewById`

Při tomto přístupu je nutné každý prvek z XML vyhledat v hierarchii zobrazení ručně podle jeho identifikačního názvu (`R.id.<nazev>`).

### Příklad zápisu:

    class MainActivity : AppCompatActivity() {

        override fun onCreate(savedInstanceState: Bundle?) {
            super.onCreate(savedInstanceState)
            setContentView(R.layout.activity_main)

            // Každý prvek se musí ručně navázat a přetypovat
            val textTitle = findViewById<TextView>(R.id.textTitle)
            val editGuess = findViewById<EditText>(R.id.editGuess)
            val btnSubmit = findViewById<Button>(R.id.btnSubmit)

            btnSubmit.setOnClickListener {
                textTitle.text = editGuess.text.toString()
            }
        }
    }

### Nevýhody `findViewById`:
* **Riziko pádu aplikace (Null Safety):** Pokud je zadáno neexistující ID nebo ID z jiného layoutu, aplikace při běhu spadne s chybou `NullPointerException`.
* **Typová nebezpečnost (Type Safety):** Pokud je v kódu uveden nesprávný typ (např. `findViewById<Button>(R.id.textTitle)` u textového pole), kód se zkompiluje, ale aplikace spadne za běhu na `ClassCastException`.
* **Pomalost a nepřehlednost:** Při desítkách prvků na obrazovce vznikají desítky řádků opakujícího se kódu („boilerplate“).

---

## 2. Moderní přístup: View Binding

**View Binding** je nástroj, který pro každý XML layout automaticky vygeneruje odpovídající vazební třídu (tzv. *binding class*). 
Název této třídy vznikne převedením názvu XML souboru do velbloudí notace s příponou `Binding`:
* `activity_main.xml` ➔ vygeneruje třídu `ActivityMainBinding`
* `item_bike.xml` ➔ vygeneruje třídu `ItemBikeBinding`

Všechny prvky, které mají v XML přiřazené `android:id`, jsou v této třídě přímo dostupné jako silně typované proměnné.

---

## 3. Postup aktivace View Bindingu v projektu

### Krok 1: Povolení v `build.gradle.kts` (Module :app)
Uvnitř konfiguračního bloku `android { ... }` se zapne funkce `viewBinding`:

    android {
        ...
        buildFeatures {
            viewBinding = true
        }
    }

Po úpravě souboru se provede synchronizace kliknutím na **Sync Now** vpravo nahoře.

---

### Krok 2: Použití v `MainActivity.kt`

    class MainActivity : AppCompatActivity() {

        // 1. Deklarace binding objektu s odloženou inicializací
        private lateinit var binding: ActivityMainBinding

        override fun onCreate(savedInstanceState: Bundle?) {
            super.onCreate(savedInstanceState)

            // 2. Nafouknutí (inflate) layoutu do binding instance
            binding = ActivityMainBinding.inflate(layoutInflater)

            // 3. Nastavení kořenového pohledu (root) do okna aktivity
            setContentView(binding.root)

            // 4. Přímý a bezpečný přístup k prvkům přes 'binding.<id>'
            binding.btnSubmit.setOnClickListener {
                binding.textTitle.text = binding.editGuess.text.toString()
            }
        }
    }

### Co znamená odložená inicializace (`lateinit var`)

V jazyce Kotlin každá běžná proměnná na úrovni třídy musí mít okamžitě přiřazenou výchozí hodnotu, nebo musí být označena jako povoleně prázdná (`null`), např. `var binding: ActivityMainBinding? = null`.

U aktivit v Androidu však nastává specifický problém:
* Instance třídy `MainActivity` je vytvářena samotným systémem ještě předtím, než je připraveno okno aplikace a nafouknuto grafické rozhraní.
* Pomocný objekt `layoutInflater`, který je nutný pro vytvoření `ActivityMainBinding`, je k dispozici až uvnitř metody životního cyklu `onCreate()`.
* Proměnnou `binding` je nutné deklarovat na úrovni třídy (jako členskou proměnnou), aby byla přístupná nejen v `onCreate()`, ale i v jakékoli další metodě či obsluze událostí.

Klíčové slovo **`lateinit`** (zkratka pro *late initialization* – pozdní/odložená inicializace) říká překladači Kotlinu:
1. *„Tato proměnná v okamžiku vzniku třídy ještě nemá hodnotu, ale slibuji, že jí platnou hodnotu přiřadím dříve, než ji kdekoli poprvé použiji.“*
2. Umožňuje vyhnout se neustálému ověřování na hodnotu null (`binding?.` nebo `binding!!`) v celém dalším kódu.
3. Pokud by byla hodnota z proměnné čtena před jejím přiřazením v `onCreate()`, aplikace selže na jasně definovanou výjimku `UninitializedPropertyAccessException`.

---

## 4. Porovnání obou přístupů

| Vlastnost | `findViewById` | `View Binding` |
|---|---|---|
| **Způsob získání reference** | Ruční volání funkce pro každý prvek zvlášť. | Automaticky generované vlastnosti přes objekt `binding`. |
| **Typová bezpečnost (Type Safety)** | **Ne** – hrozí pád při záměně typu (`Button` místo `TextView`). | **Ano** – typ prvku je pevně určen z XML v době kompilace. |
| **Bezpečnost proti pádu (Null Safety)** | **Ne** – hrozí pád při překlepu v ID prvku. | **Ano** – pokud prvek v layoutu neexistuje, kód se vůbec nezkompiluje. |
| **Rychlost sestavení projektu** | Bez vlivu na kompilaci. | Minimální dopad na délku sestavování (pouze se vygenerují třídy). |
| **Množství kódu (Boilerplate)** | Velké – desítky řádků definic proměnných. | Malé – stačí pouze inicializace objektu `binding`. |

---

## 5. Shrnutí pro výuku

Pro začátečníky je vhodné začít ukázkou `findViewById`, na které lze jednoduše vysvětlit samotnou podstatu propojování XML rozhraní s logickým kódem. 

Jakmile jsou základy pochopeny, je doporučeno přejít na **View Binding**, protože eliminuje časté překlepy v názvech ID a představuje průmyslový standard pro práci s XML layouty v moderním Androidu.