# 25. Asynchronní zpracování, scope, builder, context, Flow

[← 24 - Blokující a neblokující operace](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [26 - Job životní cyklus a výjimky →](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md)

## Obsah

- [CoroutineScope](25%20-%20Scope%20builder%20context%20a%20Flow.md#coroutinescope)
- [Builder](25%20-%20Scope%20builder%20context%20a%20Flow.md#builder)
- [CoroutineContext a dispatcher](25%20-%20Scope%20builder%20context%20a%20Flow.md#coroutinecontext-a-dispatcher)
- [Flow](25%20-%20Scope%20builder%20context%20a%20Flow.md#flow)
- [Studené a horké proudy](25%20-%20Scope%20builder%20context%20a%20Flow.md#studen%C3%A9-a-hork%C3%A9-proudy)
- [Operátory](25%20-%20Scope%20builder%20context%20a%20Flow.md#oper%C3%A1tory)
- [Sběr v Android UI](25%20-%20Scope%20builder%20context%20a%20Flow.md#sb%C4%9Br-v-android-ui)
- [callbackFlow](25%20-%20Scope%20builder%20context%20a%20Flow.md#callbackflow)
- [Otázky k procvičení](25%20-%20Scope%20builder%20context%20a%20Flow.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](25%20-%20Scope%20builder%20context%20a%20Flow.md#zdroje)

## CoroutineScope

**Vlastník skupiny korutin.** Určuje jejich společný kontext a životnost.

- **`viewModelScope`** - zruší se s ViewModelem.
- **`lifecycleScope`** - zruší se se zánikem příslušného lifecycle.
- **`viewLifecycleOwner.lifecycleScope`** - vhodný pro práci s View fragmentu.

Zánik a skrytí nejsou totéž. Samotný lifecycleScope nemusí přestat sbírat data už při skrytí obrazovky.

## Builder

**Funkce pro vytvoření korutiny.**

- **`launch`** - vrací Job. Spustí práci bez přímé návratové hodnoty.
- **`async`** - vrací Deferred<T>. Výsledek získám přes `await()`.
- **`withContext`** - provede blok v upraveném kontextu a vrátí jeho výsledek. Neoddělí práci od jejího vlastníka.

Příklad: `viewModelScope.launch(Dispatchers.IO) { ... }` - vlastníkem je ViewModel, vzniká Job a práce se plánuje na IO. Změny View ale pořád vyžadují UI kontext.

## CoroutineContext a dispatcher

**Kontext = sada vlastností korutiny.** Například Job, dispatcher, název a handler výjimek.

**Dispatcher** určuje, kde se kód vykonává:

- Main - UI.
- IO - blokující vstup/výstup.
- Default - náročné výpočty.

Často nechám vnější korutinu na Main a přesunu jen konkrétní blokující část. Repository může přesun udělat samo.

## Flow

**Proud hodnot přicházejících v čase.** Například seznam poznámek po každé změně databáze.

```kotlin
val numbers = flow {
    emit(1)
    delay(500)
    emit(2)
}
numbers.map { it * 10 }.collect { println(it) }
```

- **`emit`** - vydání hodnoty.
- **`map`** - převod hodnoty.
- **`collect`** - zahájení odběru.
- **`flowOn`** - mění kontext předchozí části proudu.

## Studené a horké proudy

**Běžné `flow { ... }` je studené:** producent začne až při sběru. Dva sběry ho spustí dvakrát, tedy mohou vytvořit i dva síťové požadavky.

**StateFlow je horký:** má aktuální hodnotu, kterou dostane nový odběratel. Vhodné pro stav UI.

**SharedFlow:** sdílí hodnoty více odběratelům podle bufferu a replay. Bez replay nemusí zpráva bez odběratele čekat na budoucí obrazovku. Není to trvalé úložiště.

**`stateIn` / `shareIn`** převedou proud na sdílený. Scope a strategie sdílení určují, jak dlouho producent běží.

## Operátory

- **`debounce`** - omezení příliš rychlých změn, například při psaní hledaného textu.
- **`distinctUntilChanged`** - odfiltrování opakované stejné hodnoty.
- **`combine`** - skládání aktuálních hodnot více proudů.
- **`catch`** - chyby části před sebou. Výjimku až v collect musím ošetřit kolem sběru.

## Sběr v Android UI

- **`repeatOnLifecycle(STARTED)`** - při skrytí sběr zruší, při návratu spustí znovu.
- **`collectAsStateWithLifecycle`** - sběr do stavu v Compose s ohledem na životní cyklus.
- U studeného Flow může nový sběr znovu spustit skutečnou práci. StateFlow může dodat již existující stav.

## callbackFlow

Převod callbackového API, například senzoru nebo receiveru:

1. Při sběru zaregistrovat listener.
2. V callbacku předávat hodnoty přes `trySend`.
3. V `awaitClose` listener odregistrovat.

Životnost sběru tak řídí i skutečný odběr hardwaru a spotřebu baterie.

## Otázky k procvičení

1. Co určuje scope, builder a context při spuštění korutiny a co vrací launch a async?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Scope určuje vlastníka a životnost korutin. Builder je vytváří: launch vrací Job, async vrací Deferred s výsledkem dostupným přes await. Context je sada vlastností, například Job a dispatcher; dispatcher určuje, kde se kód vykonává.</p>
   </details>

2. Kdy se spustí studené Flow a jak se jeho nový odběr liší od připojení ke StateFlow?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Producent běžného studeného Flow se spustí při collect a každý nový sběr ho může spustit znovu, včetně skutečné práce uvnitř. StateFlow je horký proud s aktuální hodnotou, kterou dostane nový odběratel. Přihlášení k němu tedy není automaticky nové vytvoření studeného producenta.</p>
   </details>

## Zdroje

Hlavní zdroje: PDF 8, str. 30–39, 49–50, 58–65; PDF 6, str. 60–62; PDF 11, str. 41. Doplňující upřesnění: [sdílení Flow přes stateIn](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/state-in.html).

[↑ Na začátek](25%20-%20Scope%20builder%20context%20a%20Flow.md#25-asynchronn%C3%AD-zpracov%C3%A1n%C3%AD-scope-builder-context-flow)

[← 24 - Blokující a neblokující operace](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [26 - Job životní cyklus a výjimky →](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md)
