# 26. Asynchronní zpracování, Job, životní cyklus, ošetření výjimek

[← 25 - Scope builder context a Flow](25%20-%20Scope%20builder%20context%20a%20Flow.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [27 - Formáty výměny dat a REST →](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md)

**Job** reprezentuje životní cyklus korutiny. Umožňuje zjistit stav, úlohu zrušit nebo počkat na dokončení. Samotný Job nenese běžný návratový výsledek; ten nabízí **Deferred**, které zároveň implementuje Job.

## Obsah

- [Stavy a řízení](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md#stavy-a-%C5%99%C3%ADzen%C3%AD)
- [Kooperativní zrušení](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md#kooperativn%C3%AD-zru%C5%A1en%C3%AD)
- [Výjimky](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md#v%C3%BDjimky)
- [Zrušení má průběh a úklid](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md#zru%C5%A1en%C3%AD-m%C3%A1-pr%C5%AFb%C4%9Bh-a-%C3%BAklid)
- [Hranice chyby a hranice zrušení](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md#hranice-chyby-a-hranice-zru%C5%A1en%C3%AD)
- [Otázky k procvičení](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md#zdroje)

## Stavy a řízení

```text
New (při lazy startu) → Active → Completing → Completed
Zrušení / selhání → Cancelling → Cancelled
```

`cancel()` žádá o zrušení, `join()` pozastaví volající korutinu do dokončení a `cancelAndJoin()` obě operace spojí. Kontrolovat lze například `isActive`, `isCompleted` a `isCancelled`.

**Structured concurrency** váže děti k rodiči: rodič čeká na jejich dokončení a jeho zrušení se šíří k potomkům. Běžné selhání dítěte může zrušit rodiče a další děti. `SupervisorJob` nebo `supervisorScope` umožní oddělit selhání sourozenců.

## Kooperativní zrušení

Suspend funkce knihovny korutin obvykle zrušení kontrolují. Dlouhá CPU smyčka musí spolupracovat přes `ensureActive()`, `isActive` nebo vhodný bod pozastavení. Prostředky uvolňujeme ve `finally` nebo přes `use`.

## Výjimky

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

`try/catch` musí obklopovat skutečně vykonávaný suspend kód. Pouhý `try { launch { ... } }` nezachytí chybu, která vznikne později uvnitř spuštěné korutiny. **CancellationException** nepohlcujeme, jinak narušíme zrušení.

`async` předá výjimku také při `await`, ale při běžném rodičovství může selhání už předtím zrušit scope. Supervisor změní šíření selhání, sám však chybu neošetří. **CoroutineExceptionHandler** slouží pro nezachycené výjimky tam, kde se uplatní; neobnoví již selhaný výpočet.

## Zrušení má průběh a úklid

`cancel()` neznamená, že už jsou prostředky uvolněné. Job nejprve přejde do **Cancelling**, provede potřebný úklid a skončí jako Cancelled. Proto se používá `cancelAndJoin`, pokud další krok smí začít až po ukončení předchozí práce. Také Completing může znamenat, že tělo už skončilo, ale rodič stále čeká na děti.

`isCancelled` je pravdivé i během rušení, zatímco `isCompleted` až po definitivním skončení, úspěšném i zrušeném. Samotný příznak zrušení proto není potvrzení, že doběhl `finally`.

`withTimeout` omezí dobu bloku a při vypršení vyvolá `TimeoutCancellationException`; `withTimeoutOrNull` místo toho vrátí `null`. Takový limit je kooperativní a není náhradou timeoutu blokujícího síťového klienta. Potřebuje-li krátký úklid ve `finally` sám pozastavující operaci, lze ho uvážlivě obalit `withContext(NonCancellable)`. Tím se má dokončit nezbytný úklid, nikoli obejít zrušení celé dlouhé úlohy.

## Hranice chyby a hranice zrušení

U dvou povinných částí jedné obrazovky může být správné, aby chyba jedné zrušila společný výsledek. U dvou nezávislých panelů naopak může dávat smysl zobrazit jeden úspěšný a druhý chybový. Tím se vysvětluje volba mezi běžným rodičovstvím a supervisorem: nejde o „lepší“ obecnou variantu, ale o vztah výsledků.

Supervisor nepromění selhanou úlohu na úspěšnou. Její výjimku stále někdo musí zpracovat a převést do příslušného stavu. Podobně `join()` čeká na konec Jobu, ale nenahrazuje `await()` pro získání hodnoty Deferred. Výsledek, konec práce a propagace chyby jsou související, přesto odlišné věci.

Při obecném `catch (Exception)` je potřeba neztratit `CancellationException`. Jinak může uživatel odejít z obrazovky, scope požádá o zrušení a kód ho omylem převede na „síťovou chybu“ nebo pokračuje v práci. Úklid má proběhnout, ale už nepotřebný výpočet se nemá pod záminkou ošetření chyby znovu rozbíhat bez jasného pravidla.

## Otázky k procvičení

Proč nestačí obalit samotné volání `launch` do `try/catch` a proč nepolykat zrušení?

## Zdroje

Hlavní zdroj: PDF 8, str. 44–45, 51–57. Doplňující upřesnění: [výjimky korutin](https://kotlinlang.org/docs/exception-handling.html).

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md#26-asynchronn%C3%AD-zpracov%C3%A1n%C3%AD-job-%C5%BEivotn%C3%AD-cyklus-o%C5%A1et%C5%99en%C3%AD-v%C3%BDjimek)

[← 25 - Scope builder context a Flow](25%20-%20Scope%20builder%20context%20a%20Flow.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [27 - Formáty výměny dat a REST →](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md)
