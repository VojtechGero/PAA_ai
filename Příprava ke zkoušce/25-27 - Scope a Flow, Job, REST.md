# Otázky 25–27

[← Otázky 22–24](22-24%20-%20Asynchronnost%2C%20korutiny%2C%20blokov%C3%A1n%C3%AD.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 28–30 →](28-30%20-%20Retrofit%2C%20senzory%2C%20widgety.md)

Každá otázka má vlastní výklad. Čísla odpovídají pořadí ve zkouškovém zadání. Ukázky jsou zkrácené a vynechávají importy nebo okolní projekt.

- [25. Asynchronní zpracování, scope, builder, context, Flow](25-27%20-%20Scope%20a%20Flow%2C%20Job%2C%20REST.md#ot%C3%A1zka-25-asynchronn%C3%AD-zpracov%C3%A1n%C3%AD-scope-builder-context-flow)
- [26. Asynchronní zpracování, Job, životní cyklus, ošetření výjimek](25-27%20-%20Scope%20a%20Flow%2C%20Job%2C%20REST.md#ot%C3%A1zka-26-asynchronn%C3%AD-zpracov%C3%A1n%C3%AD-job-%C5%BEivotn%C3%AD-cyklus-o%C5%A1et%C5%99en%C3%AD-v%C3%BDjimek)
- [27. Výměna dat, doporučené formáty, REST a další technologie](25-27%20-%20Scope%20a%20Flow%2C%20Job%2C%20REST.md#ot%C3%A1zka-27-v%C3%BDm%C4%9Bna-dat-doporu%C4%8Den%C3%A9-form%C3%A1ty-rest-a-dal%C5%A1%C3%AD-technologie)

---

## Otázka 25: Asynchronní zpracování, scope, builder, context, Flow

Při spuštění korutiny řešíme **kdo ji vlastní**, **jak vznikne** a **v jakém prostředí poběží**. Tyto otázky odpovídají pojmům scope, builder a context. Flow navíc umožňuje zpracovávat více hodnot přicházejících v čase.

### Scope, builder a context

| Pojem | Význam |
| --- | --- |
| **CoroutineScope** | Vlastník korutin s určitým kontextem a životností. |
| **Builder** | Funkce vytvářející korutinu, zejména `launch` a `async`. |
| **CoroutineContext** | Sada prvků, například Job, dispatcher, název a handler výjimek. |
| **Dispatcher** | Určuje, kde se kód vykonává: Main, IO nebo Default. |

`launch` vrací **Job** pro řízení úlohy. `async` vrací **Deferred<T>**, jehož výsledek převezmeme přes `await()`. `withContext` provede blok v upraveném kontextu a vrátí jeho výsledek; nevytváří nezávislou práci bez vlastníka.

V Androidu `viewModelScope` končí se zrušením ViewModelu. `lifecycleScope` končí se zánikem odpovídajícího lifecycle; pro fragmentové UI používáme `viewLifecycleOwner.lifecycleScope`. To samo o sobě nemusí zastavit sběr už při pouhém skrytí obrazovky, proto je důležité i řízení podle viditelnosti.

### Flow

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

### Studený proud, sdílený stav a operátory

Dva odběratelé běžného `flow { ... }` spustí producenta dvakrát. Jestliže uvnitř volá síť, mohou vzniknout dva požadavky. Potřebujeme-li proud sdílet nebo uchovávat aktuální stav, zvažujeme například `shareIn` a `stateIn` se scope a zvolenou strategií sdílení. Tím zároveň rozhodujeme, jak dlouho producent běží.

U vyhledávání lze `debounce` použít pro omezení rychlých změn a `distinctUntilChanged` pro odfiltrování stejné hodnoty. `combine` skládá aktuální hodnoty více proudů. **`catch` obsluhuje chyby části před sebou**, nikoli výjimku vzniklou až v kódu `collect`; tu lze zachytit okolo sběru.

Ve `repeatOnLifecycle(STARTED)` se sběr při skrytí ukončí a při návratu spustí znovu. Proto záleží, zda znovu připojujeme studený producent, nebo se přihlašujeme ke StateFlow s již existujícím stavem. Scope určuje vlastníka, ale samostatně neříká, při jakém stavu viditelnosti se práce pozastaví nebo znovu vytvoří.

**Zkus si odpovědět:** Co dostaneš z `launch`, co z `async` a kdy se spustí producent studeného Flow?

*Hlavní zdroje: PDF 8, str. 30–39, 49–50, 58–65; PDF 6, str. 60–62. Doplňující upřesnění: [sdílení Flow přes stateIn](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/state-in.html).*

[↑ Obsah tohoto souboru](25-27%20-%20Scope%20a%20Flow%2C%20Job%2C%20REST.md#ot%C3%A1zky-2527)

---

## Otázka 26: Asynchronní zpracování, Job, životní cyklus, ošetření výjimek

**Job** reprezentuje životní cyklus korutiny. Umožňuje zjistit stav, úlohu zrušit nebo počkat na dokončení. Samotný Job nenese běžný návratový výsledek; ten nabízí **Deferred**, které zároveň implementuje Job.

### Stavy a řízení

```text
New (při lazy startu) → Active → Completing → Completed
Zrušení / selhání → Cancelling → Cancelled
```

`cancel()` žádá o zrušení, `join()` pozastaví volající korutinu do dokončení a `cancelAndJoin()` obě operace spojí. Kontrolovat lze například `isActive`, `isCompleted` a `isCancelled`.

**Structured concurrency** váže děti k rodiči: rodič čeká na jejich dokončení a jeho zrušení se šíří k potomkům. Běžné selhání dítěte může zrušit rodiče a další děti. `SupervisorJob` nebo `supervisorScope` umožní oddělit selhání sourozenců.

### Kooperativní zrušení

Suspend funkce knihovny korutin obvykle zrušení kontrolují. Dlouhá CPU smyčka musí spolupracovat přes `ensureActive()`, `isActive` nebo vhodný bod pozastavení. Prostředky uvolňujeme ve `finally` nebo přes `use`.

### Výjimky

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

### Zrušení má průběh a úklid

`cancel()` neznamená, že už jsou prostředky uvolněné. Job nejprve přejde do **Cancelling**, provede potřebný úklid a skončí jako Cancelled. Proto se používá `cancelAndJoin`, pokud další krok smí začít až po ukončení předchozí práce. Také Completing může znamenat, že tělo už skončilo, ale rodič stále čeká na děti.

`isCancelled` je pravdivé i během rušení, zatímco `isCompleted` až po definitivním skončení, úspěšném i zrušeném. Samotný příznak zrušení proto není potvrzení, že doběhl `finally`.

`withTimeout` omezí dobu bloku a při vypršení vyvolá `TimeoutCancellationException`; `withTimeoutOrNull` místo toho vrátí `null`. Takový limit je kooperativní a není náhradou timeoutu blokujícího síťového klienta. Potřebuje-li krátký úklid ve `finally` sám pozastavující operaci, lze ho uvážlivě obalit `withContext(NonCancellable)`. Tím se má dokončit nezbytný úklid, nikoli obejít zrušení celé dlouhé úlohy.

**Zkus si odpovědět:** Proč nestačí obalit samotné volání `launch` do `try/catch` a proč nepolykat zrušení?

*Hlavní zdroj: PDF 8, str. 44–45, 51–57. Doplňující upřesnění: [výjimky korutin](https://kotlinlang.org/docs/exception-handling.html).*

[↑ Obsah tohoto souboru](25-27%20-%20Scope%20a%20Flow%2C%20Job%2C%20REST.md#ot%C3%A1zky-2527)

---

## Otázka 27: Výměna dat, doporučené formáty, REST a další technologie

Při výměně dat se klient a server domlouvají na **významu zpráv, formátu a přenosu**. Serializace převádí objekt na přenositelnou podobu a deserializace ho sestavuje zpět. Volba JSON sama o sobě ještě neurčuje architekturu API.

### Formáty

**JSON** je běžný pro mobilní API: používá objekty, pole a jednoduché hodnoty. Datum potřebuje dohodnutou reprezentaci, například řetězec. **XML** používá elementy a atributy, podporuje jmenné prostory a schémata. **CSV** se hodí pro tabulkové exporty; **Protocol Buffers** nabízí binární formát se schématem.

Objekty na JSON mapují například kotlinx.serialization, Moshi nebo Gson. XML lze zpracovat jako celý strom přes **DOM**, událostmi přes **SAX** nebo postupným čtením přes **XmlPullParser**. Formát vybíráme podle protistrany, velikosti dat a potřebného schématu.

### HTTP a REST

HTTP používá požadavek a odpověď: metodu, URI, hlavičky, stavový kód a případné tělo. HTTPS přidává ochranu přenosu. **REST** je architektonický styl s prostředky identifikovanými URI, například `/notes/7`.

Principy REST zahrnují klient–server, bezstavovost požadavků, cacheovatelnost, jednotné rozhraní a vrstvy; doručování kódu je volitelné. Bezstavovost neznamená, že server nemá databázi, ale že požadavek nemá potřebovat zapamatovaný kontext předchozího požadavku.

| Metoda | Typický význam |
| --- | --- |
| GET | Načtení prostředku. |
| POST | Vytvoření nebo spuštění akce. |
| PUT | Nahrazení reprezentace prostředku. |
| PATCH | Částečná změna. |
| DELETE | Odstranění. |

**Idempotentní** operace má při opakování stejný zamýšlený efekt: například PUT a DELETE; odpověď přitom nemusí být pokaždé stejná. POST obecně idempotentní není.

Kódy `200`, `201` a `204` vyjadřují úspěch; `400` chybný požadavek, `401` chybějící či neplatnou autentizaci, `403` odmítnutý přístup, `404` nenalezený prostředek a `5xx` chybu serveru. `Content-Type` popisuje tělo, `Accept` požadovaný formát odpovědi.

### Další technologie

**SOAP** používá strukturované XML zprávy, **GraphQL** umožňuje výběr požadovaných dat, **gRPC** vzdálená volání často nad Protobuf a **WebSocket** obousměrnou komunikaci přes otevřené spojení.

### Bezpečnost metody, cache a opakování požadavků

**Bezpečná HTTP metoda** má mít čtecí význam bez požadované změny stavu prostředku; například GET. **Idempotence** říká něco jiného: PUT může stav změnit, ale opakované stejné nahrazení má stejný zamýšlený efekt. Při výpadku po odeslání POST nemusí klient vědět, zda server už záznam vytvořil. Slepé opakování proto může vytvořit duplicitu.

Pro cache server může vrátit **ETag**. Klient při dalším dotazu pošle `If-None-Match`; odpověď `304 Not Modified` dovolí použít uloženou reprezentaci bez opětovného přenosu těla. To šetří data i energii telefonu.

Větší kolekce vyžadují stránkování a chyby mají mít strojově čitelný význam. Kód `429` například znamená omezení četnosti volání a může doprovázet `Retry-After`. Při změnách JSON schématu musí klient rozlišit povinná a nepovinná pole; serializátor může využít výchozí hodnoty nebo tolerovat neznámé položky, pokud to odpovídá kontraktu API.

**Zkus si odpovědět:** Proč REST není synonymum pro JSON a proč lze opakovat DELETE, i když druhá odpověď bude jiná?

*Hlavní zdroj: PDF 10, str. 4–32.*

[↑ Obsah tohoto souboru](25-27%20-%20Scope%20a%20Flow%2C%20Job%2C%20REST.md#ot%C3%A1zky-2527)

---

[← Otázky 22–24](22-24%20-%20Asynchronnost%2C%20korutiny%2C%20blokov%C3%A1n%C3%AD.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 28–30 →](28-30%20-%20Retrofit%2C%20senzory%2C%20widgety.md)
