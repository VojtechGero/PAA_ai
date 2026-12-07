# 16. Content Provider / Resolver, integrace s datovými zdroji

[← 15 - Content Provider Resolver a UriMatcher](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [17 - Service princip a životní cyklus →](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md)

## Obsah

- [Provider jako rozhraní ke zdroji](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md#provider-jako-rozhran%C3%AD-ke-zdroji)
- [Metody ContentProvideru](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md#metody-contentprovideru)
- [Parametry dotazu](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md#parametry-dotazu)
- [Klientský dotaz](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md#klientsk%C3%BD-dotaz)
- [Deklarace a ochrana přístupu](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md#deklarace-a-ochrana-p%C5%99%C3%ADstupu)
- [Oznámení změny](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md#ozn%C3%A1men%C3%AD-zm%C4%9Bny)
- [Souběžné požadavky](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md#soub%C4%9B%C5%BEn%C3%A9-po%C5%BEadavky)
- [Otázky k procvičení](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md#zdroje)

## Provider jako rozhraní ke zdroji

**Klient zná URI a operace, provider zná skutečné uložení.** Uvnitř může být SQLite, Room, soubory nebo jiný zdroj.

```text
Klient → ContentResolver → ContentProvider → úložiště
Klient ← Cursor / URI / počet změněných řádků
```

Změna interní databáze nemusí změnit veřejné rozhraní provideru. Klient se dál řídí stejným kontraktem.

## Metody ContentProvideru

- **`onCreate`** - inicializace; nemá dlouho blokovat hlavní vlákno.
- **`query`** - čtení, vrací Cursor.
- **`insert`** - vložení, při úspěchu vrací URI nové položky.
- **`update` / `delete`** - vrací počet změněných nebo smazaných řádků.
- **`getType`** - MIME typ adresovaných dat.

Nula změněných řádků nemusí znamenat technickou chybu. Položka už například neexistuje.

## Parametry dotazu

- **URI** - kolekce nebo konkrétní položka.
- **Projection** - které sloupce chci vrátit.
- **Selection** - podmínka, například `title = ?`.
- **SelectionArgs** - hodnoty parametrů podmínky.
- **Sort order** - řazení výsledku.

Provider rozpozná URI, vybere zdroj a sestaví operaci. U položkového URI přidá omezení podle ID. Zapisované hodnoty přebírá přes ContentValues a mapuje je na povolené sloupce.

Pokud uvnitř používá Room, musí výsledek přizpůsobit rozhraní provideru - klient očekává Cursor, nikoli libovolný Kotlin objekt.

## Klientský dotaz

Pro seznam názvů stačí v projection sloupce `_id` a `title`. Není potřeba přenášet všechny velké sloupce.

Postup:

1. Získat ContentResolver a provést query mimo UI vlákno.
2. Ověřit výsledek a projít Cursor přes `moveToNext`.
3. Převést hodnoty na objekty pro další vrstvy.
4. Cursor uzavřít, například přes `use`.
5. Předat data do ViewModelu a zobrazit.

Meziprocesová komunikace sama neudělá volání asynchronním. Čekání na provider nebo disk může blokovat volající vlákno.

## Deklarace a ochrana přístupu

```xml
<provider
    android:name=".NotesProvider"
    android:authorities="cz.example.notes"
    android:exported="false" />
```

- Authority musí odpovídat URI.
- Přístup jiných aplikací řeším exportem, oprávněními a případně dočasnými URI granty.
- Právo číst nemusí znamenat právo zapisovat.
- Provider ověřuje URI, sloupce, hodnoty a povolené operace.
- Kontrola pouze v tlačítku vlastní Activity neochrání veřejné rozhraní.

## Oznámení změny

Po úspěšném zápisu zavolá provider **`contentResolver.notifyChange(uri, null)`**.

- Klient sleduje URI přes **ContentObserver**.
- Cursor může mít nastavené notifikační URI.
- Oznámení říká „data se mohla změnit“. Obvykle neposílá celý nový seznam.
- Klient proto znovu provede dotaz.
- Observer odregistruju, když už sledování nepotřebuju.

Příklad: jiná aplikace přidá kontakt → provider oznámí změnu → naše aplikace znovu načte kontakty. Není potřeba znát, jaká databáze je uvnitř.

## Souběžné požadavky

Provider může obsluhovat více klientů současně. Datové operace a transakce proto řeším u zdroje, nikoli jen v jedné obrazovce. U více souvisejících změn musí návrh zabránit tomu, aby klient viděl neúplný výsledek.

## Otázky k procvičení

1. Co znamenají projection, selection a selectionArgs při query a jaký výsledek klient dostane?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Projection vybírá vracené sloupce, selection určuje podmínku a selectionArgs obsahuje její parametrické hodnoty. Provider je přeloží na operaci nad svým zdrojem. Query vrací Cursor, který klient projde a po použití uzavře.</p>
   </details>

2. Jak se klient dozví o zápisu jiného klienta a proč po notifyChange potřebuje znovu načíst data?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Klient sleduje příslušné URI přes ContentObserver. Provider po zápisu zavolá <code>notifyChange</code>, čímž oznámí možnou změnu dat. Oznámení obvykle neobsahuje nový seznam, proto klient znovu provede query a zobrazí aktuální výsledek.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 7, str. 13–19.

[↑ Na začátek](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md#16-content-provider--resolver-integrace-s-datov%C3%BDmi-zdroji)

[← 15 - Content Provider Resolver a UriMatcher](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [17 - Service princip a životní cyklus →](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md)
