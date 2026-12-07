# 13. Persistentní ukládání dat, SQLite, klady a zápory

[← 12 - Soubory a úložiště](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [14 - Room →](14%20-%20Room.md)

**SQLite** je vestavěná relační databáze. Běží uvnitř aplikace a nepotřebuje samostatný databázový server. Data ukládá do tabulek; SQL umožňuje vkládání, výběr, změny, mazání a propojení souvisejících záznamů.

## Obsah

- [Základní práce v Androidu](13%20-%20SQLite.md#z%C3%A1kladn%C3%AD-pr%C3%A1ce-v-androidu)
- [Transakce a migrace](13%20-%20SQLite.md#transakce-a-migrace)
- [Klady a zápory](13%20-%20SQLite.md#klady-a-z%C3%A1pory)
- [Typy dat a průchod výsledkem](13%20-%20SQLite.md#typy-dat-a-pr%C5%AFchod-v%C3%BDsledkem)
- [Relační model a bezpečná změna záznamu](13%20-%20SQLite.md#rela%C4%8Dn%C3%AD-model-a-bezpe%C4%8Dn%C3%A1-zm%C4%9Bna-z%C3%A1znamu)
- [Otázky k procvičení](13%20-%20SQLite.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](13%20-%20SQLite.md#zdroje)

## Základní práce v Androidu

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

## Transakce a migrace

**Transakce** zajistí, že se související operace potvrdí jako celek, nebo se vrátí zpět. Například převod mezi dvěma záznamy nesmí skončit jen provedením první změny. Indexy urychlují určité dotazy, ale zabírají místo a zvyšují práci při zápisu.

**Migrace** mění schéma při nové verzi aplikace, například přidá sloupec bez ztráty starých záznamů. Smazat databázi a vytvořit novou není obecně přijatelná migrace uživatelských dat.

## Klady a zápory

**Klady:** lokální práce offline, transakce, relační dotazy a efektivní filtrování větších dat. Data není potřeba při každé změně přepisovat jako celý textový soubor.

**Nevýhody přímého API:** ruční psaní SQL, mapování Cursoru na objekty, správa migrací a část chyb zjištěných až za běhu. SQLite sama neřeší cloudovou synchronizaci ani přístup více zařízení k jedné databázi. Abstrakční vrstva Room omezuje část této ruční práce.

## Typy dat a průchod výsledkem

SQLite používá úložné třídy **NULL, INTEGER, REAL, TEXT a BLOB**. Boolean lze ukládat jako 0/1 a čas například jako celé číslo nebo text v dohodnutém formátu. Velký obrázek je obvykle vhodnější v souboru s odkazem z tabulky. Typové afinity SQLite nejsou totožné s přísným typovým systémem Kotlinu.

Cursor po vytvoření stojí **před prvním řádkem**. U seznamu výsledků se běžně používá `while (cursor.moveToNext())`; teprve po úspěšném posunu čteme hodnoty sloupců. `getColumnIndexOrThrow` odhalí nesoulad názvu sloupce a očekávaného výsledku.

Transakce podporují vlastnosti **ACID**: atomický celek, zachování deklarovaných pravidel konzistence, izolaci souběžných operací a trvalost potvrzených změn. V přímém API se používá `beginTransaction`, `setTransactionSuccessful` a vždy `endTransaction` ve `finally`. Hromadný import v jedné transakci chrání konzistenci a může výrazně omezit režii jednotlivých zápisů. Cizí klíče navíc potřebují správnou konfiguraci jejich vynucování.

## Relační model a bezpečná změna záznamu

Poznámky můžeme uložit do tabulky `notes(id, title, folder_id)` a složky do `folders(id, name)`. Primární klíč odlišuje záznamy i tehdy, když mají stejný název. Cizí klíč vyjadřuje, ke které existující složce poznámka patří, a pravidlo při smazání může například zabránit smazání používané složky nebo odstranit související položky.

Při aktualizaci je nutné správně omezit **WHERE**. Změna `title` bez podmínky neznamená úpravu právě otevřené poznámky, ale může zasáhnout všechny řádky. Parametrizace chrání interpretaci hodnot, ale neochrání před logicky chybně zvolenou nebo chybějící podmínkou. Počet změněných řádků proto pomáhá ověřit očekávaný výsledek.

Index se vyplatí na často filtrovaném či spojovaném sloupci. Nevytváří se však bez nákladů: každý insert nebo update musí příslušné indexy udržovat. Databáze je vhodná, když chceme dotaz „posledních dvacet poznámek z této složky“, aniž bychom načítali a parsovali celý exportní JSON soubor.

## Otázky k procvičení

Proč použít transakci a jaký problém vznikne při změně tabulky bez migrace?

## Zdroje

Hlavní zdroj: PDF 6, str. 40–50.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](13%20-%20SQLite.md#13-persistentn%C3%AD-ukl%C3%A1d%C3%A1n%C3%AD-dat-sqlite-klady-a-z%C3%A1pory)

[← 12 - Soubory a úložiště](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [14 - Room →](14%20-%20Room.md)
