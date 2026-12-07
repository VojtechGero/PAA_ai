# 15. Content Provider / Resolver, UriMatcher

[← 14 - Room](14%20-%20Room.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [16 - Content Provider a datové zdroje →](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md)

**ContentProvider** poskytuje data přes jednotné systémové rozhraní. **ContentResolver** je klientská část, kterou aplikace používá k jejich čtení a změně. Díky tomu může například číst kontakty, aniž by znala soukromou databázi aplikace kontaktů.

## Obsah

- [Adresování pomocí content URI](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md#adresov%C3%A1n%C3%AD-pomoc%C3%AD-content-uri)
- [UriMatcher](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md#urimatcher)
- [Kontrakt je dohoda mezi providerem a klientem](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md#kontrakt-je-dohoda-mezi-providerem-a-klientem)
- [Rozpoznaná cesta nemusí označovat existující data](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md#rozpoznan%C3%A1-cesta-nemus%C3%AD-ozna%C4%8Dovat-existuj%C3%ADc%C3%AD-data)
- [Otázky k procvičení](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md#zdroje)

## Adresování pomocí content URI

```text
content://cz.example.notes/notes/7
│         │                │    └─ ID konkrétního záznamu
│         │                └────── kolekce / cesta
│         └─────────────────────── authority provideru
└───────────────────────────────── schéma
```

**Authority** identifikuje provider a musí odpovídat jeho deklaraci v manifestu. URI není internetová URL ani nutně cesta k souboru. `.../notes` může označovat všechny poznámky a `.../notes/7` jednu položku.

Klient přes `context.contentResolver` volá `query`, `insert`, `update` a `delete`. Resolver vyhledá příslušný provider a předá mu požadavek. Přístup může být lokální i mezireprocesový a podléhá oprávněním.

## UriMatcher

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

## Kontrakt je dohoda mezi providerem a klientem

Sdílená kontraktní třída může obsahovat authority, kolekční URI, názvy sloupců a MIME typy. Klient pak místo ručně psaných řetězců používá stejné konstanty jako provider. Příkladem této myšlenky v systému jsou **ContactsContract** a **CalendarContract**.

URI kolekce `content://cz.example.notes/notes` a položky s ID 7 nesmějí být zaměněny: stejná operace `delete` by mohla znamenat odstranění celé kolekce nebo jednoho řádku. Cílové URI bezpečně skládáme například `ContentUris.withAppendedId(collectionUri, 7)` a provider musí pro každý rozpoznaný vzor určit povolené operace.

`getType` používá pro tabulková data tvar **`vnd.android.cursor.dir/...`** pro kolekci a **`vnd.android.cursor.item/...`** pro položku. MIME typ popisuje druh obsahu, zatímco UriMatcher vybírá obslužnou větev. Ani jeden mechanismus sám neříká, zda má volající oprávnění nebo zda záznam s daným ID skutečně existuje.

## Rozpoznaná cesta nemusí označovat existující data

UriMatcher rozpozná `notes/7` jako syntakticky platný požadavek na jednu položku. Nezjišťuje ale, zda poznámka 7 skutečně existuje. To zjistí až dotaz do zdroje. Je proto rozdíl mezi **nepodporovaným URI**, které neodpovídá kontraktu, a **podporovaným URI bez výsledného řádku**.

Provider může stejně obsluhovat více kolekcí, například `notes` a `folders`. Každá dvojice kolekce/položka dostane vlastní kódy matcheru. Klient pak potřebuje znát veřejný kontrakt, nikoli název souboru SQLite nebo vnitřní pomocnou třídu provideru. Změna interní implementace nemusí znamenat změnu tohoto veřejného rozhraní.

ContentResolver neposkytuje obecný přístup k jakékoli cizí databázi. Přístup vzniká pouze přes konkrétní vystavený provider a jeho pravidla. Ani prefix `content://` tedy sám o sobě neznamená, že data jsou veřejná. U jednoho provideru může být čtení povolené, zápis omezený a určitá část cest dostupná jen na základě dočasného grantu.

## Otázky k procvičení

Co dělá provider, co resolver a proč `notes/#` neznamená všechny položky?

## Zdroje

Hlavní zdroj: PDF 7, str. 4–12.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md#15-content-provider--resolver-urimatcher)

[← 14 - Room](14%20-%20Room.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [16 - Content Provider a datové zdroje →](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md)
