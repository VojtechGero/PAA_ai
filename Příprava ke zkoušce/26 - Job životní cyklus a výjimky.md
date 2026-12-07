# 26. Asynchronní zpracování, Job, životní cyklus, ošetření výjimek

[← 25 - Scope builder context a Flow](25%20-%20Scope%20builder%20context%20a%20Flow.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [27 - Formáty výměny dat a REST →](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md)

## Obsah

- [Job](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md#job)
- [Stavy Jobu](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md#stavy-jobu)
- [Structured concurrency](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md#structured-concurrency)
- [Kooperativní zrušení](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md#kooperativn%C3%AD-zru%C5%A1en%C3%AD)
- [Ošetření výjimek](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md#o%C5%A1et%C5%99en%C3%AD-v%C3%BDjimek)
- [Async a CoroutineExceptionHandler](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md#async-a-coroutineexceptionhandler)
- [Timeout](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md#timeout)
- [Otázky k procvičení](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md#zdroje)

## Job

**Objekt řídící životní cyklus korutiny.** Umožňuje ověřit stav, požádat o zrušení a počkat na konec.

- **`launch`** vrací Job.
- **Deferred** je také Job a navíc nese výsledek pro `await()`.
- **`cancel()`** - žádost o zrušení.
- **`join()`** - pozastavení volající korutiny do konce úlohy; nevrací její běžný výsledek.
- **`cancelAndJoin()`** - zrušit a počkat na skutečné dokončení.

## Stavy Jobu

```text
New (lazy start) → Active → Completing → Completed
Zrušení / selhání → Cancelling → Cancelled
```

- **Active** - práce běží.
- **Completing** - tělo může být hotové, ale čeká se na děti.
- **Cancelling** - probíhá rušení a úklid.
- **Completed / Cancelled** - definitivní konec.

`isCancelled` může být true už během rušení. `isCompleted` je true až po skončení, úspěšném i zrušeném. Samotné `cancel()` tedy nepotvrzuje, že už doběhl úklid.

## Structured concurrency

**Děti mají rodiče a společná pravidla životnosti.** Rodič čeká na dokončení dětí, jeho zrušení se šíří k potomkům.

- Běžné selhání dítěte může zrušit rodiče a sourozence.
- **SupervisorJob / supervisorScope** oddělí selhání sourozenců.
- Supervisor sám výjimku neopraví ani nepromění výsledek na úspěch.

Příklad: dvě povinné části jedné odpovědi mohou selhat společně. Dva nezávislé panely mohou potřebovat, aby chyba jednoho nezrušila druhý.

## Kooperativní zrušení

Korutina musí na zrušení reagovat. Běžné suspend operace knihovny ho kontrolují; dlouhá výpočetní smyčka potřebuje například `ensureActive()` nebo kontrolu `isActive`.

- Prostředky uvolním přes `finally` nebo `use`.
- Krátký nezbytný suspend úklid může potřebovat `withContext(NonCancellable)`.
- NonCancellable nemá sloužit k pokračování celé už zrušené dlouhé úlohy.

## Ošetření výjimek

```kotlin
viewModelScope.launch {
    try {
        val result = repository.load()
        state.value = UiState.Success(result)
    } catch (e: CancellationException) {
        throw e
    } catch (e: IOException) {
        state.value = UiState.Error("Načtení se nezdařilo")
    }
}
```

**Try/catch musí být kolem skutečně vykonávané práce.** Pouhé `try { launch { ... } }` nezachytí chybu vzniklou později uvnitř korutiny.

**CancellationException nechám pokračovat.** Obecný catch ji nesmí omylem změnit na síťovou chybu a znovu rozběhnout už nepotřebnou práci.

## Async a CoroutineExceptionHandler

- **Async** předá chybu také při await. V běžném rodičovství ale může selhání zrušit scope už dříve.
- **CoroutineExceptionHandler** obsluhuje nezachycené výjimky tam, kde se uplatní. Neobnoví už selhanou korutinu.
- Supervisor mění šíření chyby, nikoli potřebu ji zpracovat.

## Timeout

- **`withTimeout`** - při vypršení vyvolá TimeoutCancellationException.
- **`withTimeoutOrNull`** - při vlastním timeoutu vrátí null.
- Timeout je kooperativní. Nenahrazuje automaticky timeout starého blokujícího síťového API.

Při nahrazení starého hledání novým může být potřeba `cancelAndJoin`: novou práci spustím až po konci předchozí, včetně jejího úklidu.

## Otázky k procvičení

1. Proč cancel ještě neznamená dokončený úklid a kdy použiješ cancelAndJoin?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Cancel požádá o zrušení, ale Job může teprve procházet stavem Cancelling a vykonávat finally nebo čekat na děti. <code>cancelAndJoin()</code> použiju, když další krok smí začít až po úplném skončení předchozí úlohy včetně úklidu. Kooperativní práce musí na zrušení reagovat.</p>
   </details>

2. Kam umístíš try/catch v korutině a proč nesmíš spolknout CancellationException?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Try/catch umístím dovnitř korutiny kolem skutečně vykonávané práce, například suspend volání repository. Pouhé obalení volání launch nezachytí chybu vzniklou později. CancellationException nechám pokračovat, aby se zrušení neproměnilo v běžnou chybu a už nepotřebná práce nepokračovala.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 8, str. 44–45, 51–57. Doplňující upřesnění: [výjimky korutin](https://kotlinlang.org/docs/exception-handling.html).

[↑ Na začátek](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md#26-asynchronn%C3%AD-zpracov%C3%A1n%C3%AD-job-%C5%BEivotn%C3%AD-cyklus-o%C5%A1et%C5%99en%C3%AD-v%C3%BDjimek)

[← 25 - Scope builder context a Flow](25%20-%20Scope%20builder%20context%20a%20Flow.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [27 - Formáty výměny dat a REST →](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md)
