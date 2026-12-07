# 14. Persistentní ukládání dat, framework Room

[← 13 - SQLite](13%20-%20SQLite.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [15 - Content Provider Resolver a UriMatcher →](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md)

**Room** je knihovna poskytující vrstvu nad SQLite. Databáze zůstává relační a lokální, ale místo ručního převádění každého Cursoru pracujeme s Kotlin/Java objekty a anotovanými metodami. Room kontroluje podporované SQL dotazy při překladu a generuje obslužný kód.

## Obsah

- [Tři hlavní části](14%20-%20Room.md#t%C5%99i-hlavn%C3%AD-%C4%8D%C3%A1sti)
- [Čtení, zápis a pozorování](14%20-%20Room.md#%C4%8Dten%C3%AD-z%C3%A1pis-a-pozorov%C3%A1n%C3%AD)
- [Schéma a složitější data](14%20-%20Room.md#sch%C3%A9ma-a-slo%C5%BEit%C4%9Bj%C5%A1%C3%AD-data)
- [Co se stane od zápisu až po nové UI](14%20-%20Room.md#co-se-stane-od-z%C3%A1pisu-a%C5%BE-po-nov%C3%A9-ui)
- [Co Room kontroluje a co musí hlídat aplikace](14%20-%20Room.md#co-room-kontroluje-a-co-mus%C3%AD-hl%C3%ADdat-aplikace)
- [Otázky k procvičení](14%20-%20Room.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](14%20-%20Room.md#zdroje)

## Tři hlavní části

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

## Čtení, zápis a pozorování

`suspend` DAO metoda umožňuje asynchronní volání. **Flow** je vhodné pro sledování výsledku, který se má aktualizovat při změně databáze. UI obvykle přistupuje k DAO přes repository a ViewModel. Databázovou instanci zbytečně nevytváříme pro každý dotaz.

## Schéma a složitější data

Změna schématu vyžaduje zvýšení verze a odpovídající **migraci**, případně podporovanou automatickou migraci. Destruktivní obnova smaže uložená data. `@TypeConverter` převádí typ, který nelze uložit přímo, například vlastní objekt na řetězec. `@Relation` pomáhá sestavit související objekty; není náhradou správně navržených klíčů a vazeb. Pro více operací, které mají tvořit celek, používáme transakci.

Room zmenšuje množství rutinního kódu, ale návrh tabulek, indexů a migrační strategie zůstává odpovědností vývojáře.

## Co se stane od zápisu až po nové UI

DAO uloží poznámku, SQLite potvrdí změnu a Room zjistí změnu sledované tabulky. **InvalidationTracker** vyvolá nové vyhodnocení souvisejícího Flow dotazu. ViewModel převezme nový seznam a UI ho zobrazí přes `submitList` nebo Compose stav. Změnu tedy může vyvolat i jiná obrazovka nebo synchronizace; aktuální obrazovka nemusí ručně přidávat druhou kopii záznamu.

Je důležité rozlišit `suspend fun findById(...): Note?`, která vrátí jeden výsledek, a `fun observeAll(): Flow<List<Note>>`, která umožní průběžný odběr. Samotné vrácení Flow obvykle nevyžaduje `suspend` na DAO metodě; pozastavující je následný sběr.

Pro vztah **1:N** lze načíst složku s poznámkami pomocí `@Relation`, pro **M:N** slouží spojovací tabulka. Složení více souvisejících dotazů může potřebovat `@Transaction`. Cizí klíč zajišťuje integritu, `@Relation` sestavení výsledných objektů. Při migraci například přidáme nový sloupec s výchozí hodnotou, aby staré řádky zůstaly platné.

## Co Room kontroluje a co musí hlídat aplikace

Dotaz `@Query("SELECT * FROM notes WHERE id = :id")` váže parametr metody na hodnotu v SQL. Překlep v názvu sloupce nebo nesoulad výsledku s návratovým typem může odhalit generování kódu při sestavení. Room ale nepozná, že vývojář omylem vybral jiného uživatele nebo zapomněl omezit mazání na správnou složku. Syntakticky a typově správný dotaz může být stále věcně chybný.

Databázová **Entity**, síťové **DTO** a model pro **UI** mohou mít jiné vlastnosti. Entita obsahuje klíče a vztahy, DTO názvy podle serverového API a UI například formátovaný text. Jejich oddělení zabraňuje tomu, aby změna serverového názvu okamžitě vyžadovala změnu lokálního schématu.

`@TypeConverter` může například převést časový objekt na Long. Není to náhrada vztahu více tabulek: zapsat celý seznam štítků do jednoho JSON sloupce ztíží jejich filtrování a vazby. Pro skutečné vztahy používáme tabulky, klíče a odpovídající dotazy. Migraci ověřujeme nad starými daty, ne pouze vytvořením prázdné nové databáze.

## Otázky k procvičení

Jak spolu souvisejí Entity, DAO a Database a co přinese návratový typ Flow?

## Zdroje

Hlavní zdroj: PDF 6, str. 54–71, 76. Doplňující upřesnění: [dokumentace Room](https://developer.android.com/training/data-storage/room).

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](14%20-%20Room.md#14-persistentn%C3%AD-ukl%C3%A1d%C3%A1n%C3%AD-dat-framework-room)

[← 13 - SQLite](13%20-%20SQLite.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [15 - Content Provider Resolver a UriMatcher →](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md)
