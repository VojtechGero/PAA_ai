# 25. Asynchronní zpracování, scope, builder, context, Flow

[← 24 - Blokující a neblokující operace](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [26 - Job životní cyklus a výjimky →](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md)

Při spuštění korutiny řešíme **kdo ji vlastní**, **jak vznikne** a **v jakém prostředí poběží**. Tyto otázky odpovídají pojmům scope, builder a context. Flow navíc umožňuje zpracovávat více hodnot přicházejících v čase.

## Obsah

- [Scope, builder a context](25%20-%20Scope%20builder%20context%20a%20Flow.md#scope-builder-a-context)
- [Flow](25%20-%20Scope%20builder%20context%20a%20Flow.md#flow)
- [Studený proud, sdílený stav a operátory](25%20-%20Scope%20builder%20context%20a%20Flow.md#studen%C3%BD-proud-sd%C3%ADlen%C3%BD-stav-a-oper%C3%A1tory)
- [Čtení jednoho zápisu korutiny a proudu dat](25%20-%20Scope%20builder%20context%20a%20Flow.md#%C4%8Dten%C3%AD-jednoho-z%C3%A1pisu-korutiny-a-proudu-dat)
- [Otázky k procvičení](25%20-%20Scope%20builder%20context%20a%20Flow.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](25%20-%20Scope%20builder%20context%20a%20Flow.md#zdroje)

## Scope, builder a context

| Pojem | Význam |
| --- | --- |
| **CoroutineScope** | Vlastník korutin s určitým kontextem a životností. |
| **Builder** | Funkce vytvářející korutinu, zejména `launch` a `async`. |
| **CoroutineContext** | Sada prvků, například Job, dispatcher, název a handler výjimek. |
| **Dispatcher** | Určuje, kde se kód vykonává: Main, IO nebo Default. |

`launch` vrací **Job** pro řízení úlohy. `async` vrací **Deferred<T>**, jehož výsledek převezmeme přes `await()`. `withContext` provede blok v upraveném kontextu a vrátí jeho výsledek; nevytváří nezávislou práci bez vlastníka.

V Androidu `viewModelScope` končí se zrušením ViewModelu. `lifecycleScope` končí se zánikem odpovídajícího lifecycle; pro fragmentové UI používáme `viewLifecycleOwner.lifecycleScope`. To samo o sobě nemusí zastavit sběr už při pouhém skrytí obrazovky, proto je důležité i řízení podle viditelnosti.

## Flow

**Flow** reprezentuje proud hodnot, například výsledek databázového dotazu při každé změně dat. Běžné `flow { ... }` je **studené**: jeho producent se spustí pro konkrétní sběr přes `collect`.

```kotlin
val numbers = flow {
    emit(1)
    delay(500)
    emit(2)
}
numbers.map { it * 10 }.collect { value -> println(value) }
```

`emit` vydává hodnotu, `map` ji převádí a `collect` odebírá. `flowOn` mění kontext předchozí části proudu, nikoli libovolně všeho za sebou.

**StateFlow** je horký proud s aktuální hodnotou, vhodný pro stav UI. **SharedFlow** sdílí hodnoty více odběratelům podle nastavení bufferu a replay. Samotný SharedFlow není trvalé úložiště událostí.

V UI sbíráme data například přes `repeatOnLifecycle(STARTED)` nebo v Compose přes `collectAsStateWithLifecycle`, aby práce respektovala život obrazovky.

## Studený proud, sdílený stav a operátory

Dva odběratelé běžného `flow { ... }` spustí producenta dvakrát. Jestliže uvnitř volá síť, mohou vzniknout dva požadavky. Potřebujeme-li proud sdílet nebo uchovávat aktuální stav, zvažujeme například `shareIn` a `stateIn` se scope a zvolenou strategií sdílení. Tím zároveň rozhodujeme, jak dlouho producent běží.

U vyhledávání lze `debounce` použít pro omezení rychlých změn a `distinctUntilChanged` pro odfiltrování stejné hodnoty. `combine` skládá aktuální hodnoty více proudů. **`catch` obsluhuje chyby části před sebou**, nikoli výjimku vzniklou až v kódu `collect`; tu lze zachytit okolo sběru.

Ve `repeatOnLifecycle(STARTED)` se sběr při skrytí ukončí a při návratu spustí znovu. Proto záleží, zda znovu připojujeme studený producent, nebo se přihlašujeme ke StateFlow s již existujícím stavem. Scope určuje vlastníka, ale samostatně neříká, při jakém stavu viditelnosti se práce pozastaví nebo znovu vytvoří.

## Čtení jednoho zápisu korutiny a proudu dat

Zápis `viewModelScope.launch(Dispatchers.IO) { ... }` říká: vlastníkem je ViewModel, builder vytváří úlohu bez přímého výsledku a její vykonávání se plánuje na IO. Když uvnitř potřebujeme měnit View, musíme použít správný UI kontext. Často je přehlednější nechat vnější UI korutinu na Main a přesouvat pouze blokující části do datové vrstvy.

Při práci s Flow odlišujeme **jednorázový dotaz**, **proud změn** a **aktuální sdílený stav**. `suspend fun load()` vrátí jednu odpověď. Studené Flow popisuje výrobu více hodnot při sběru. StateFlow už má aktuální hodnotu, kterou nový odběratel obdrží. SharedFlow může rozesílat události podle konfigurace, ale událost bez replay a bez odběratele nemusí čekat na budoucí obrazovku.

U senzorů lze callback převést na `callbackFlow`: registrace vznikne při sběru a zanikne v `awaitClose`. Je to konkrétní příklad, kdy správná životnost scope a sběru šetří hardware i baterii. Zvolená abstrakce tedy ovlivňuje také to, kdy skutečná práce začíná a končí.

## Otázky k procvičení

Co dostaneš z `launch`, co z `async` a kdy se spustí producent studeného Flow?

## Zdroje

Hlavní zdroje: PDF 8, str. 30–39, 49–50, 58–65; PDF 6, str. 60–62; PDF 11, str. 41. Doplňující upřesnění: [sdílení Flow přes stateIn](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/state-in.html).

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](25%20-%20Scope%20builder%20context%20a%20Flow.md#25-asynchronn%C3%AD-zpracov%C3%A1n%C3%AD-scope-builder-context-flow)

[← 24 - Blokující a neblokující operace](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [26 - Job životní cyklus a výjimky →](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md)
