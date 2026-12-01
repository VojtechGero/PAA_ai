# Otázky 13–15

[← Otázky 10–12](10-12%20-%20Intenty%2C%20preferences%2C%20soubory.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 16–18 →](16-18%20-%20Integrace%20provideru%2C%20Service.md)

Každá otázka má vlastní výklad. Čísla odpovídají pořadí ve zkouškovém zadání. Ukázky jsou zkrácené a vynechávají importy nebo okolní projekt.

- [13. Persistentní ukládání dat, SQLite, klady a zápory](13-15%20-%20SQLite%2C%20Room%2C%20UriMatcher.md#ot%C3%A1zka-13-persistentn%C3%AD-ukl%C3%A1d%C3%A1n%C3%AD-dat-sqlite-klady-a-z%C3%A1pory)
- [14. Persistentní ukládání dat, framework Room](13-15%20-%20SQLite%2C%20Room%2C%20UriMatcher.md#ot%C3%A1zka-14-persistentn%C3%AD-ukl%C3%A1d%C3%A1n%C3%AD-dat-framework-room)
- [15. Content Provider / Resolver, UriMatcher](13-15%20-%20SQLite%2C%20Room%2C%20UriMatcher.md#ot%C3%A1zka-15-content-provider--resolver-urimatcher)

---

## Otázka 13: Persistentní ukládání dat, SQLite, klady a zápory

**SQLite** je vestavěná relační databáze. Běží uvnitř aplikace a nepotřebuje samostatný databázový server. Data ukládá do tabulek; SQL umožňuje vkládání, výběr, změny, mazání a propojení souvisejících záznamů.

### Základní práce v Androidu

`SQLiteOpenHelper` spravuje vytvoření a verzi schématu. `onCreate` vytvoří tabulky, `onUpgrade` převádí starší schéma na nové. Objekt `SQLiteDatabase` provádí operace; `ContentValues` nese zapisované hodnoty a **Cursor** zpřístupňuje řádky výsledku dotazu.

```kotlin
val cursor = db.rawQuery(
    "SELECT id, title FROM notes WHERE id = ?",
    arrayOf(noteId.toString())
)
cursor.use {
    if (it.moveToFirst()) {
        val title = it.getString(it.getColumnIndexOrThrow("title"))
    }
}
```

Hodnoty předáváme parametry přes `?`, nevkládáme uživatelský vstup přímo do SQL řetězce. Cursor je potřeba uzavřít. Databázové operace nesmějí dlouho blokovat UI.

### Transakce a migrace

**Transakce** zajistí, že se související operace potvrdí jako celek, nebo se vrátí zpět. Například převod mezi dvěma záznamy nesmí skončit jen provedením první změny. Indexy urychlují určité dotazy, ale zabírají místo a zvyšují práci při zápisu.

**Migrace** mění schéma při nové verzi aplikace, například přidá sloupec bez ztráty starých záznamů. Smazat databázi a vytvořit novou není obecně přijatelná migrace uživatelských dat.

### Klady a zápory

**Klady:** lokální práce offline, transakce, relační dotazy a efektivní filtrování větších dat. Data není potřeba při každé změně přepisovat jako celý textový soubor.

**Nevýhody přímého API:** ruční psaní SQL, mapování Cursoru na objekty, správa migrací a část chyb zjištěných až za běhu. SQLite sama neřeší cloudovou synchronizaci ani přístup více zařízení k jedné databázi. Abstrakční vrstva Room omezuje část této ruční práce.

### Typy dat a průchod výsledkem

SQLite používá úložné třídy **NULL, INTEGER, REAL, TEXT a BLOB**. Boolean lze ukládat jako 0/1 a čas například jako celé číslo nebo text v dohodnutém formátu. Velký obrázek je obvykle vhodnější v souboru s odkazem z tabulky. Typové afinity SQLite nejsou totožné s přísným typovým systémem Kotlinu.

Cursor po vytvoření stojí **před prvním řádkem**. U seznamu výsledků se běžně používá `while (cursor.moveToNext())`; teprve po úspěšném posunu čteme hodnoty sloupců. `getColumnIndexOrThrow` odhalí nesoulad názvu sloupce a očekávaného výsledku.

Transakce podporují vlastnosti **ACID**: atomický celek, zachování deklarovaných pravidel konzistence, izolaci souběžných operací a trvalost potvrzených změn. V přímém API se používá `beginTransaction`, `setTransactionSuccessful` a vždy `endTransaction` ve `finally`. Hromadný import v jedné transakci chrání konzistenci a může výrazně omezit režii jednotlivých zápisů. Cizí klíče navíc potřebují správnou konfiguraci jejich vynucování.

**Zkus si odpovědět:** Proč použít transakci a jaký problém vznikne při změně tabulky bez migrace?

*Hlavní zdroj: PDF 6, str. 40–50.*

[↑ Obsah tohoto souboru](13-15%20-%20SQLite%2C%20Room%2C%20UriMatcher.md#ot%C3%A1zky-1315)

---

## Otázka 14: Persistentní ukládání dat, framework Room

**Room** je knihovna poskytující vrstvu nad SQLite. Databáze zůstává relační a lokální, ale místo ručního převádění každého Cursoru pracujeme s Kotlin/Java objekty a anotovanými metodami. Room kontroluje podporované SQL dotazy při překladu a generuje obslužný kód.

### Tři hlavní části

1. **Entity** popisuje tabulku a její sloupce; `@PrimaryKey` určuje identitu řádku.
2. **DAO** definuje přístup k datům přes `@Query`, `@Insert`, `@Update` a `@Delete`.
3. **Database** deklaruje entity, verzi schématu a poskytuje DAO.

```kotlin
@Entity(tableName = "notes")
data class Note(
    @PrimaryKey val id: Long,
    val title: String
)

@Dao
interface NoteDao {
    @Query("SELECT * FROM notes ORDER BY title")
    fun observeNotes(): Flow<List<Note>>

    @Insert
    suspend fun insert(note: Note)
}

@Database(entities = [Note::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
    abstract fun noteDao(): NoteDao
}
```

Jde o zkrácený příklad bez importů a sestavení databáze. Konkrétní konfigurace builderu a závislostí závisí na použité verzi Room.

### Čtení, zápis a pozorování

`suspend` DAO metoda umožňuje asynchronní volání. **Flow** je vhodné pro sledování výsledku, který se má aktualizovat při změně databáze. UI obvykle přistupuje k DAO přes repository a ViewModel. Databázovou instanci zbytečně nevytváříme pro každý dotaz.

### Schéma a složitější data

Změna schématu vyžaduje zvýšení verze a odpovídající **migraci**, případně podporovanou automatickou migraci. Destruktivní obnova smaže uložená data. `@TypeConverter` převádí typ, který nelze uložit přímo, například vlastní objekt na řetězec. `@Relation` pomáhá sestavit související objekty; není náhradou správně navržených klíčů a vazeb. Pro více operací, které mají tvořit celek, používáme transakci.

Room zmenšuje množství rutinního kódu, ale návrh tabulek, indexů a migrační strategie zůstává odpovědností vývojáře.

### Co se stane od zápisu až po nové UI

DAO uloží poznámku, SQLite potvrdí změnu a Room zjistí změnu sledované tabulky. **InvalidationTracker** vyvolá nové vyhodnocení souvisejícího Flow dotazu. ViewModel převezme nový seznam a UI ho zobrazí přes `submitList` nebo Compose stav. Změnu tedy může vyvolat i jiná obrazovka nebo synchronizace; aktuální obrazovka nemusí ručně přidávat druhou kopii záznamu.

Je důležité rozlišit `suspend fun findById(...): Note?`, která vrátí jeden výsledek, a `fun observeAll(): Flow<List<Note>>`, která umožní průběžný odběr. Samotné vrácení Flow obvykle nevyžaduje `suspend` na DAO metodě; pozastavující je následný sběr.

Pro vztah **1:N** lze načíst složku s poznámkami pomocí `@Relation`, pro **M:N** slouží spojovací tabulka. Složení více souvisejících dotazů může potřebovat `@Transaction`. Cizí klíč zajišťuje integritu, `@Relation` sestavení výsledných objektů. Při migraci například přidáme nový sloupec s výchozí hodnotou, aby staré řádky zůstaly platné.

**Zkus si odpovědět:** Jak spolu souvisejí Entity, DAO a Database a co přinese návratový typ Flow?

*Hlavní zdroj: PDF 6, str. 54–71, 76. Doplňující upřesnění: [dokumentace Room](https://developer.android.com/training/data-storage/room).*

[↑ Obsah tohoto souboru](13-15%20-%20SQLite%2C%20Room%2C%20UriMatcher.md#ot%C3%A1zky-1315)

---

## Otázka 15: Content Provider / Resolver, UriMatcher

**ContentProvider** poskytuje data přes jednotné systémové rozhraní. **ContentResolver** je klientská část, kterou aplikace používá k jejich čtení a změně. Díky tomu může například číst kontakty, aniž by znala soukromou databázi aplikace kontaktů.

### Adresování pomocí content URI

```text
content://cz.example.notes/notes/7
│         │                │    └─ ID konkrétního záznamu
│         │                └────── kolekce / cesta
│         └─────────────────────── authority provideru
└───────────────────────────────── schéma
```

**Authority** identifikuje provider a musí odpovídat jeho deklaraci v manifestu. URI není internetová URL ani nutně cesta k souboru. `.../notes` může označovat všechny poznámky a `.../notes/7` jednu položku.

Klient přes `context.contentResolver` volá `query`, `insert`, `update` a `delete`. Resolver vyhledá příslušný provider a předá mu požadavek. Přístup může být lokální i mezireprocesový a podléhá oprávněním.

### UriMatcher

**UriMatcher** mapuje podporované podoby URI na číselné kódy. Provider podle kódu vybere operaci nebo sestaví podmínku pro konkrétní řádek.

```kotlin
private const val NOTES = 1
private const val NOTE_ID = 2

val matcher = UriMatcher(UriMatcher.NO_MATCH).apply {
    addURI("cz.example.notes", "notes", NOTES)
    addURI("cz.example.notes", "notes/#", NOTE_ID)
}
```

`#` zastupuje číselný segment, `*` textový segment. `matcher.match(uri)` vrátí odpovídající kód nebo `NO_MATCH`. Samotné získání ID se řeší například přes `ContentUris.parseId(uri)`.

Provider musí odmítnout nepodporované URI a hlídat oprávnění. Matcher pouze rozpoznává cestu, neověřuje důvěryhodnost volajícího. `getType(uri)` může vrátit MIME typ odlišující kolekci a jednotlivý záznam.

### Kontrakt je dohoda mezi providerem a klientem

Sdílená kontraktní třída může obsahovat authority, kolekční URI, názvy sloupců a MIME typy. Klient pak místo ručně psaných řetězců používá stejné konstanty jako provider. Příkladem této myšlenky v systému jsou **ContactsContract** a **CalendarContract**.

URI kolekce `content://cz.example.notes/notes` a položky s ID 7 nesmějí být zaměněny: stejná operace `delete` by mohla znamenat odstranění celé kolekce nebo jednoho řádku. Cílové URI bezpečně skládáme například `ContentUris.withAppendedId(collectionUri, 7)` a provider musí pro každý rozpoznaný vzor určit povolené operace.

`getType` používá pro tabulková data tvar **`vnd.android.cursor.dir/...`** pro kolekci a **`vnd.android.cursor.item/...`** pro položku. MIME typ popisuje druh obsahu, zatímco UriMatcher vybírá obslužnou větev. Ani jeden mechanismus sám neříká, zda má volající oprávnění nebo zda záznam s daným ID skutečně existuje.

**Zkus si odpovědět:** Co dělá provider, co resolver a proč `notes/#` neznamená všechny položky?

*Hlavní zdroj: PDF 7, str. 4–12.*

[↑ Obsah tohoto souboru](13-15%20-%20SQLite%2C%20Room%2C%20UriMatcher.md#ot%C3%A1zky-1315)

---

[← Otázky 10–12](10-12%20-%20Intenty%2C%20preferences%2C%20soubory.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 16–18 →](16-18%20-%20Integrace%20provideru%2C%20Service.md)
