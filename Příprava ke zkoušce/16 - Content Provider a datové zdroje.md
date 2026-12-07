# 16. Content Provider / Resolver, integrace s datovými zdroji

[← 15 - Content Provider Resolver a UriMatcher](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [17 - Service princip a životní cyklus →](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md)

ContentProvider odděluje **veřejné rozhraní dat** od jejich vnitřního uložení. Klient používá content URI a operace resolveru, zatímco provider může uvnitř pracovat se SQLite, Room, soubory nebo jiným zdrojem.

## Obsah

- [Cesta požadavku](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md#cesta-po%C5%BEadavku)
- [Manifest a ochrana přístupu](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md#manifest-a-ochrana-p%C5%99%C3%ADstupu)
- [Oznámení změn](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md#ozn%C3%A1men%C3%AD-zm%C4%9Bn)
- [Jak přeložit požadavek na databázovou operaci](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md#jak-p%C5%99elo%C5%BEit-po%C5%BEadavek-na-datab%C3%A1zovou-operaci)
- [Klientský dotaz na konkrétním příkladu](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md#klientsk%C3%BD-dotaz-na-konkr%C3%A9tn%C3%ADm-p%C5%99%C3%ADkladu)
- [Otázky k procvičení](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md#zdroje)

## Cesta požadavku

```text
Klient → ContentResolver → ContentProvider → konkrétní úložiště
Klient ← Cursor / URI / počet změněných řádků ← Provider
```

Provider dědí z `ContentProvider` a implementuje základní metody:

| Metoda | Úloha a výsledek |
| --- | --- |
| `onCreate` | Inicializace provideru. |
| `query` | Výběr dat; vrací Cursor. |
| `insert` | Vložení; při úspěchu vrací URI nového záznamu. |
| `update`, `delete` | Změna nebo odstranění; vrací počet ovlivněných řádků. |
| `getType` | MIME typ dat adresovaných URI. |

`query` může přijmout **projection** pro výběr sloupců, podmínku s argumenty a řazení. Například položkové URI přeloží provider na dotaz s podmínkou podle ID. Pokud uvnitř používá Room, musí jeho objekty či dotazy přizpůsobit rozhraní provideru; klient stále očekává Cursor.

## Manifest a ochrana přístupu

```xml
<provider
    android:name=".NotesProvider"
    android:authorities="cz.example.notes"
    android:exported="false" />
```

Zpřístupnění jiným aplikacím vyžaduje vědomě nastavit export, oprávnění nebo dočasné granty pro URI. Provider ověřuje i vstupní data, sloupce a povolené operace. Kdo smí číst, nemusí automaticky smět zapisovat.

## Oznámení změn

Po zápisu může provider zavolat `contentResolver.notifyChange(uri, null)`. Klient si přes **ContentObserver** zaregistruje zájem o změny a data znovu načte. U Cursoru lze nastavit notifikační URI, aby sledování odpovídalo konkrétním datům.

Dotazy mohou být pomalé, proto je klient nemá provádět na UI vlákně. Cursor musí po použití zavřít. Provider musí počítat se souběžnými požadavky a nesmí dlouho inicializovat své prostředky na hlavním vlákně.

## Jak přeložit požadavek na databázovou operaci

Při `query` kolekce provider vybere tabulku, povolené sloupce, podmínku a řazení. Při položkovém URI přidá omezení podle ID. **Projection** je seznam vracených sloupců, **selection** podmínka a **selectionArgs** její parametry. Pokud klient potřebuje jen názvy, nemusí provider vracet všechny velké sloupce.

Po úspěšném zápisu vzniká dvojice kroků: uložit změnu a **oznámit změněné URI**. Dotazovaný Cursor může mít nastavené notifikační URI a klientův ContentObserver díky tomu ví, co znovu načíst. Observer však obvykle nepřenáší celý nový seznam; oznámení znamená, že dříve načtený stav může být neaktuální.

Implementace musí zvládat souběžná volání, například dva klienty měnící stejnou kolekci. Nestačí chránit jen obrazovku, ze které zápis vzniká. Systémová komunikace také automaticky neudělá klientovo volání asynchronním: čekání na IPC a disk stále může blokovat volající vlákno. Registraci observeru proto vážeme na životní cyklus a dotaz přesouváme mimo UI.

## Klientský dotaz na konkrétním příkladu

Klient pro seznam potřebuje třeba jen sloupce `_id` a `title`, proto je uvede v projection. Při procházení Cursoru ověří, že dotaz vrátil výsledek, posouvá se pomocí `moveToNext` a zdroje zavře přes `use`. Hodnoty může převést na vlastní datové objekty a ty předat ViewModelu. UI tak nemusí držet otevřený Cursor po celou dobu své existence.

Při zápisu se `ContentValues` mapují na konkrétní sloupce zdroje. `insert` vrací URI nové položky, nikoli hotový objekt všech jejích dat. `update` a `delete` vracejí počet ovlivněných záznamů; nula nemusí být technické selhání, může znamenat, že daná položka už neexistovala.

Přístupová práva a validace musí být u provideru, protože se mohou ozvat různí klienti. Kontrola pouze v tlačítku vlastní Activity nechrání veřejné datové rozhraní. Stejně je potřeba počítat se změnou dat mimo právě otevřenou obrazovku: jiný klient provede zápis, provider oznámí změnu a observer vyvolá nové načtení.

## Otázky k procvičení

Jak se klient dozví, že se data změnila, aniž by znal použitou databázi?

## Zdroje

Hlavní zdroj: PDF 7, str. 13–19.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md#16-content-provider--resolver-integrace-s-datov%C3%BDmi-zdroji)

[← 15 - Content Provider Resolver a UriMatcher](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [17 - Service princip a životní cyklus →](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md)
