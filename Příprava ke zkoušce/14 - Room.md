# 14. Persistentní ukládání dat, framework Room

[← 13 - SQLite](13%20-%20SQLite.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [15 - Content Provider Resolver a UriMatcher →](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md)

## Obsah

- [Room](14%20-%20Room.md#room)
- [Entity, DAO, Database](14%20-%20Room.md#entity-dao-database)
- [Operace DAO](14%20-%20Room.md#operace-dao)
- [Suspend a Flow](14%20-%20Room.md#suspend-a-flow)
- [Vztahy a převody typů](14%20-%20Room.md#vztahy-a-p%C5%99evody-typ%C5%AF)
- [Verze a migrace](14%20-%20Room.md#verze-a-migrace)
- [Entity, DTO, UI model](14%20-%20Room.md#entity-dto-ui-model)
- [Otázky k procvičení](14%20-%20Room.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](14%20-%20Room.md#zdroje)

## Room

**Knihovna nad SQLite.** Databáze je pořád relační a lokální, Room k ní generuje přístupový kód.

Výhody: méně ruční práce s Cursorem, kontrola podporovaných SQL dotazů při překladu, zapojení korutin a Flow. Návrh tabulek a migrace musí vývojář pořád řešit.

## Entity, DAO, Database

- **Entity** - popis tabulky; vlastnosti odpovídají sloupcům.
- **`@PrimaryKey`** - identita řádku.
- **DAO** (Data Access Object) - rozhraní operací nad daty.
- **Database** - seznam entit, verze schématu, přístup k DAO.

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

Ukázka vynechává importy, závislosti a vytvoření databáze builderem. Instanci databáze sdílím; nevytvářím novou při každém dotazu.

## Operace DAO

- **`@Query`** - vlastní SQL.
- **`@Insert`** - vložení.
- **`@Update`** - změna.
- **`@Delete`** - odstranění.
- **Parametr `:id`** v SQL - hodnota parametru metody.
- **`@Transaction`** - více operací, které mají tvořit celek.

Room může odhalit překlep ve sloupci nebo nesoulad výsledku s návratovým typem. Neodhalí ale každý logický omyl, například smazání jiné složky kvůli špatnému ID.

## Suspend a Flow

- **`suspend fun findById(...): Note?`** - asynchronně získám jeden výsledek.
- **`fun observeNotes(): Flow<List<Note>>`** - sleduju výsledky průběžně.
- Metoda vracející Flow běžně nemusí být `suspend`; pozastavující je následný sběr.
- UI typicky přistupuje přes **repository → ViewModel → stav obrazovky**.

Po zápisu Room zjistí změnu sledované tabulky přes **InvalidationTracker**, znovu provede související Flow dotaz a odběratel dostane nový výsledek. Změnu tedy může vyvolat i jiná obrazovka.

## Vztahy a převody typů

- **1:N** - například složka a její poznámky.
- **M:N** - například poznámky a štítky; potřebuju spojovací tabulku.
- **Cizí klíč** - hlídá vazbu a integritu dat.
- **`@Relation`** - pomáhá sestavit související objekty; nenahrazuje cizí klíč.
- **`@TypeConverter`** - převod typu na uložitelnou hodnotu, například času na Long.

Seznam vztahových objektů není vhodné automaticky uložit jako JSON do jednoho sloupce - ztíží to filtrování a vazby.

## Verze a migrace

Změna schématu → zvýšit verzi → připravit migraci, případně podporovanou automatickou migraci.

Například nový povinný sloupec musí dostat hodnotu i u starých řádků. Destruktivní obnova vytvoří prázdnou databázi a stará data smaže. Migraci ověřuju nad starou databází.

## Entity, DTO, UI model

- **Entity** - struktura lokální databáze, klíče a vztahy.
- **DTO** - data podle serverového API.
- **UI model** - data vhodná pro zobrazení, například formátovaný text.

Mohou být oddělené. Změna názvu na serveru pak nemusí rovnou měnit databázové schéma a všechny obrazovky.

## Otázky k procvičení

1. Jak spolu souvisejí Entity, DAO a Database v Room?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Entity popisuje tabulku a její sloupce, DAO definuje operace nad daty a Database deklaruje entity, verzi a poskytuje DAO. Room z těchto deklarací generuje přístupový kód nad SQLite. Návrh klíčů, vztahů a migrací zůstává na vývojáři.</p>
   </details>

2. Jak se liší jednorázová suspend DAO metoda od dotazu vracejícího Flow a jak se změna dat dostane do UI?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Suspend metoda vrátí jeden výsledek daného volání. Flow umožní průběžně odebírat výsledky: po změně sledované tabulky Room znovu vyhodnotí dotaz a vydá nový výsledek. ViewModel ho převezme a UI zobrazí aktualizovaný stav.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 6, str. 54–71, 76. Doplňující upřesnění: [dokumentace Room](https://developer.android.com/training/data-storage/room).

[↑ Na začátek](14%20-%20Room.md#14-persistentn%C3%AD-ukl%C3%A1d%C3%A1n%C3%AD-dat-framework-room)

[← 13 - SQLite](13%20-%20SQLite.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [15 - Content Provider Resolver a UriMatcher →](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md)
