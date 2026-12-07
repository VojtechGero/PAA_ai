# 13. Persistentní ukládání dat, SQLite, klady a zápory

[← 12 - Soubory a úložiště](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [14 - Room →](14%20-%20Room.md)

## Obsah

- [SQLite](13%20-%20SQLite.md#sqlite)
- [Tabulky a klíče](13%20-%20SQLite.md#tabulky-a-kl%C3%AD%C4%8De)
- [Přímé API Androidu](13%20-%20SQLite.md#p%C5%99%C3%ADm%C3%A9-api-androidu)
- [Parametry a Cursor](13%20-%20SQLite.md#parametry-a-cursor)
- [Transakce a ACID](13%20-%20SQLite.md#transakce-a-acid)
- [Migrace](13%20-%20SQLite.md#migrace)
- [Klady a zápory](13%20-%20SQLite.md#klady-a-z%C3%A1pory)
- [Otázky k procvičení](13%20-%20SQLite.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](13%20-%20SQLite.md#zdroje)

## SQLite

**Lokální relační databáze přímo v aplikaci.** Nepotřebuje vlastní databázový server. Data ukládá do tabulek a pracuje s nimi přes SQL.

- `SELECT` - čtení.
- `INSERT` - vložení.
- `UPDATE` - změna.
- `DELETE` - odstranění.
- `JOIN` - propojení souvisejících tabulek.

Hodí se například pro dotaz „posledních dvacet poznámek z této složky“. Nemusím načíst a prohledat celý exportní soubor.

## Tabulky a klíče

Příklad: `notes(id, title, folder_id)` a `folders(id, name)`.

- **Primární klíč** - jednoznačné ID řádku. Dvě poznámky mohou mít stejný název a různé ID.
- **Cizí klíč** - odkaz na jiný záznam, například složku poznámky.
- Při smazání lze definovat chování souvisejících dat. Vynucování cizích klíčů musí být správně nastavené.
- **Index** - urychlí některé dotazy, ale zabírá místo a musí se upravovat při zápisu.

Úložné třídy: **NULL, INTEGER, REAL, TEXT, BLOB**. Boolean lze ukládat jako 0/1, čas jako číslo nebo text v dohodnutém formátu. Velký obrázek bývá vhodnější v souboru, v tabulce je odkaz.

## Přímé API Androidu

- **SQLiteOpenHelper** - vytvoření databáze a správa verze.
- **`onCreate`** - vytvoření tabulek.
- **`onUpgrade`** - převod starého schématu na nové.
- **SQLiteDatabase** - provádění operací.
- **ContentValues** - zapisované hodnoty podle názvů sloupců.
- **Cursor** - procházení výsledných řádků.

## Parametry a Cursor

```kotlin
db.rawQuery(
    "SELECT id, title FROM notes WHERE id = ?",
    arrayOf(noteId.toString())
).use { cursor ->
    if (cursor.moveToFirst()) {
        val title = cursor.getString(cursor.getColumnIndexOrThrow("title"))
    }
}
```

- Uživatelské hodnoty předávám přes parametry `?`; neslepuju je do SQL.
- Cursor začíná **před prvním řádkem**. Nejprve posun, potom čtení.
- Více výsledků: `while (cursor.moveToNext())`.
- Cursor uzavřu, například přes `use`.
- Databázové operace nesmějí dlouho blokovat UI.

U update/delete hlídám **WHERE**. Bez něj můžu změnit nebo smazat všechny řádky. Parametrizace sama neochrání před chybně zvolenou podmínkou.

## Transakce a ACID

**Transakce = několik operací jako jeden celek.** Buď se potvrdí všechny, nebo se vrátí zpět.

- **Atomicity** - vše, nebo nic.
- **Consistency** - zachování deklarovaných pravidel dat.
- **Isolation** - oddělení souběžných operací.
- **Durability** - potvrzené změny jsou trvalé.

V přímém API: `beginTransaction` → operace → `setTransactionSuccessful` → vždy `endTransaction` ve `finally`.

Příklad: převod částky nesmí provést jen odečtení bez přičtení. Hromadný import v transakci navíc omezí režii jednotlivých zápisů.

## Migrace

**Změna schématu se zachováním starých dat.** Například přidání sloupce při nové verzi aplikace.

Smazání a vytvoření prázdné databáze znamená ztrátu dat. Migraci ověřuju i na databázi ze starší verze.

## Klady a zápory

**Klady:** práce offline, transakce, vztahy, SQL dotazy, efektivní filtrování.

**Zápory přímého API:** ruční SQL, převod Cursoru na objekty, migrace a chyby zjištěné až za běhu. Část práce zjednodušuje Room. SQLite sama neřeší synchronizaci mezi zařízeními.

## Otázky k procvičení

1. Kdy potřebuješ transakci a co by se mohlo stát při převodu částky bez ní?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Transakci potřebuji, když má několik změn platit jako celek. U převodu musí společně proběhnout odečtení i přičtení. Pokud by jedna část selhala bez transakce, data by mohla zůstat v neúplném stavu; transakce umožní celek potvrdit nebo vrátit zpět.</p>
   </details>

2. Co je migrace databáze a proč smazání staré databáze obvykle není vhodné řešení změny schématu?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Migrace převádí staré schéma na nové při zachování dat, například přidá sloupec a doplní hodnoty starým řádkům. Smazání databáze odstraní uživatelská data místo jejich převodu. Migraci proto ověřím i nad databází ze starší verze.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 6, str. 40–50.

[↑ Na začátek](13%20-%20SQLite.md#13-persistentn%C3%AD-ukl%C3%A1d%C3%A1n%C3%AD-dat-sqlite-klady-a-z%C3%A1pory)

[← 12 - Soubory a úložiště](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [14 - Room →](14%20-%20Room.md)
