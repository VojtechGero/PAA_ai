# 15. Content Provider / Resolver, UriMatcher

[← 14 - Room](14%20-%20Room.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [16 - Content Provider a datové zdroje →](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md)

## Obsah

- [Provider a Resolver](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md#provider-a-resolver)
- [Content URI](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md#content-uri)
- [Operace ContentResolveru](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md#operace-contentresolveru)
- [UriMatcher](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md#urimatcher)
- [Co UriMatcher nekontroluje](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md#co-urimatcher-nekontroluje)
- [Kontrakt a MIME typy](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md#kontrakt-a-mime-typy)
- [Otázky k procvičení](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md#zdroje)

## Provider a Resolver

- **ContentProvider** - poskytuje data přes systémové rozhraní.
- **ContentResolver** - klient, přes který aplikace tato data čte a mění.

Příklad: aplikace čte kontakty přes resolver. Nemusí znát soubor ani tabulky interní databáze kontaktů.

```text
Aplikace → ContentResolver → ContentProvider → zdroj dat
```

Přístup může být mezi procesy a podléhá oprávněním. Resolver neumožňuje libovolně číst každou cizí databázi.

## Content URI

**Adresa dat u konkrétního provideru.** Nemusí být internetová URL ani souborová cesta.

```text
content://cz.example.notes/notes/7
```

- **`content://`** - schéma.
- **`cz.example.notes`** - authority, identifikátor provideru podle manifestu.
- **`notes`** - cesta ke kolekci.
- **`7`** - ID položky.

`.../notes` může označovat všechny poznámky, `.../notes/7` jednu poznámku. Rozdíl je zásadní hlavně u update a delete.

Položkové URI lze sestavit přes `ContentUris.withAppendedId(collectionUri, 7)`. ID z URI lze získat přes `ContentUris.parseId(uri)`.

## Operace ContentResolveru

Přes `context.contentResolver` volám:

- **`query`** - získání dat.
- **`insert`** - vložení.
- **`update`** - změna.
- **`delete`** - odstranění.

Resolver podle authority najde provider a předá mu požadavek. Provider rozhodne, jakou část svého zdroje použije a zda je operace povolená.

## UriMatcher

**Rozpoznává podporované vzory URI a vrací jejich číselné kódy.** Provider podle kódu zvolí větev obsluhy.

```kotlin
private const val NOTES = 1
private const val NOTE_ID = 2

val matcher = UriMatcher(UriMatcher.NO_MATCH).apply {
    addURI("cz.example.notes", "notes", NOTES)
    addURI("cz.example.notes", "notes/#", NOTE_ID)
}
```

- **`#`** - číselný segment, například `7`.
- **`*`** - textový segment.
- **`match(uri)`** - odpovídající kód.
- **`NO_MATCH`** - žádný podporovaný vzor.

Kód NOTES může vést na dotaz celé kolekce. NOTE_ID přidá podmínku pro konkrétní ID. Pro další kolekci, například složky, přidám další vzory a kódy.

## Co UriMatcher nekontroluje

- Zda položka s daným ID skutečně existuje.
- Zda má volající oprávnění.
- Zda jsou ostatní vstupy platné.

`notes/7` může odpovídat vzoru, i když poznámka 7 neexistuje. To zjistí až dotaz. Nepodporované URI a podporované URI s prázdným výsledkem jsou různé situace.

## Kontrakt a MIME typy

**Kontrakt = dohoda provideru a klienta.** Obsahuje authority, URI, názvy sloupců a MIME typy. Konstanta se použije na obou stranách místo ručního psaní řetězců. Systémové příklady: ContactsContract, CalendarContract.

**`getType(uri)`** může vrátit:

- `vnd.android.cursor.dir/...` - kolekce.
- `vnd.android.cursor.item/...` - jedna položka.

MIME popisuje obsah, matcher rozpoznává cestu a oprávnění chrání přístup. Jsou to tři samostatné věci; samotné `content://` neznamená veřejná data.

## Otázky k procvičení

1. Co dělá ContentProvider, co ContentResolver a co označují části content URI?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>ContentProvider vystavuje data, ContentResolver je klientské rozhraní pro jejich čtení a změny. V <code>content://cz.example.notes/notes/7</code> je <code>content</code> schéma, <code>cz.example.notes</code> authority provideru, <code>notes</code> cesta ke kolekci a <code>7</code> ID položky. URI obecně není souborová cesta.</p>
   </details>

2. Co UriMatcher pozná z cesty notes/7 a co už musí ověřit provider nebo databáze?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>UriMatcher rozpozná, že <code>notes/7</code> odpovídá vzoru <code>notes/#</code>, a vrátí příslušný kód. Neověří existenci poznámky 7 ani oprávnění klienta. Provider musí zkontrolovat přístup a dotaz do datového zdroje zjistí, zda záznam existuje.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 7, str. 4–12.

[↑ Na začátek](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md#15-content-provider--resolver-urimatcher)

[← 14 - Room](14%20-%20Room.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [16 - Content Provider a datové zdroje →](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md)
