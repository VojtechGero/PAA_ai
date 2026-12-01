# Asynchronní zpracování, korutiny a Flow

[← Předchozí téma](07%20-%20Broadcast%20a%20widgety.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [Úvod repozitáře](../README.md) · [Další téma →](09%20-%20V%C3%BDm%C4%9Bna%20dat%20REST%20a%20Retrofit.md)

**Okruhy 22–26** · přibližně 2 minuty

Zdroj: PDF 8, str. 4–68.

## Proč asynchronní zpracování

Hlavní vlákno obsluhuje UI. Pokud na něm čekám na síť nebo počítám něco dlouhého, aplikace se seká, případně vznikne **ANR — aplikace neodpovídá**. Asynchronně zahájím práci a výsledek převezmu později, UI mezitím reaguje.

**Souběžnost** = úlohy se časově překrývají, třeba střídáním. **Paralelismus** = skutečně běží současně na více jádrech.

## Korutiny versus vlákna

**Vlákno** je prostředek vykonávání spravovaný OS. **Korutina** je lehký pozastavitelný výpočet běžící na nějakém vlákně; mnoho korutin může sdílet několik vláken.

**Preempce:** OS přeruší vlákno podle plánování. Korutiny spolupracují **kooperativně**: pozastaví se či uvolní řízení ve vhodných bodech. Dlouhá smyčka musí sama kontrolovat zrušení. Ani korutiny automaticky neřeší souběžné změny sdílených dat.

## Blokování pozastavení a suspend

- `Thread.sleep`: **blokuje vlákno**, které nemůže dělat jinou práci.
- `delay`: **pozastaví korutinu**, vlákno může obsloužit jinou úlohu.
- `suspend`: funkce se **smí pozastavit**. Neznamená automaticky nové vlákno ani neblokující implementaci.

## Scope builder a context

| Pojem | Otázka / význam |
| --- | --- |
| Scope | Kdo úlohy vlastní a kdy se zruší? |
| Builder | Jak je spustím? `launch` → Job, `async` → Deferred s výsledkem přes `await` |
| Context | Nastavení: Job, dispatcher, jméno, případně exception handler |
| Dispatcher | Kde běžím? Main = UI, IO = blokující I/O, Default = náročný výpočet |

`viewModelScope` žije s ViewModelem, `lifecycleScope` s životním cyklem. Ve fragmentu pro UI používám `viewLifecycleOwner.lifecycleScope`. `withContext` dočasně změní kontext a počká na blok; není to samostatná nezávislá úloha. `runBlocking` blokuje vlákno, na UI nepatří.

## Job a zrušení

Job umožňuje `cancel`, `join` a `cancelAndJoin`. `join` čeká pozastavením, neblokuje vlákno.

```text
New (při lazy startu) → Active → Completing → Completed
Zrušení / selhání → Cancelling → Cancelled
```

**Structured concurrency:** rodič čeká na děti, zrušení rodiče ruší potomky. Zrušení je kooperativní; CPU smyčka používá například `ensureActive`. Prostředky uvolním ve `finally`.

## Ošetření výjimek

`try/catch` patří **dovnitř `launch`**, případně kolem `coroutineScope`. `async` předá chybu také přes `await`, ale jeho selhání může už dřív zrušit běžného rodiče. **SupervisorJob/supervisorScope** odděluje selhání sourozenců; chyby přesto musím ošetřit. `CancellationException` nepolykám. Exception handler je poslední obsluha nezachycené chyby, nikoli obnovení výpočtu. [Upřesnění výjimek](https://kotlinlang.org/docs/exception-handling.html).

## Flow StateFlow a SharedFlow

**Flow** je proud hodnot v čase, například seznam po změnách databáze. `flow { emit(...) }` je studený producent: běží až při `collect`. `map` transformuje, `flowOn` mění kontext předchozí části proudu.

**StateFlow** drží aktuální stav a předá jej novému odběrateli. **SharedFlow** sdílí události podle nastavení replay; s replay 0 staré neopakuje. V UI sbírám přes `repeatOnLifecycle` nebo `collectAsStateWithLifecycle`, aby sběr respektoval viditelnost.

---

[← Předchozí téma](07%20-%20Broadcast%20a%20widgety.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [Úvod repozitáře](../README.md) · [Další téma →](09%20-%20V%C3%BDm%C4%9Bna%20dat%20REST%20a%20Retrofit.md)
