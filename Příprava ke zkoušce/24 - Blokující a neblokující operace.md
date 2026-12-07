# 24. Asynchronní zpracování, blokující a neblokující operace

[← 23 - Korutiny a vlákna](23%20-%20Korutiny%20a%20vl%C3%A1kna.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [25 - Scope builder context a Flow →](25%20-%20Scope%20builder%20context%20a%20Flow.md)

**Blokující operace** zabere volající vlákno, dokud neskončí. **Neblokující operace** umožní vláknu během čekání obsloužit jinou práci. U korutin je častým mechanismem **pozastavení**: čeká konkrétní korutina, ne její vlákno.

## Obsah

- [Dva různé způsoby čekání](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md#dva-r%C5%AFzn%C3%A9-zp%C5%AFsoby-%C4%8Dek%C3%A1n%C3%AD)
- [Co znamená suspend](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md#co-znamen%C3%A1-suspend)
- [Volba podle typu práce](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md#volba-podle-typu-pr%C3%A1ce)
- [Main-safe funkce a místo přepnutí](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md#main-safe-funkce-a-m%C3%ADsto-p%C5%99epnut%C3%AD)
- [Jak číst sekvenční suspend kód](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md#jak-%C4%8D%C3%ADst-sekven%C4%8Dn%C3%AD-suspend-k%C3%B3d)
- [Otázky k procvičení](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md#zdroje)

## Dva různé způsoby čekání

```kotlin
Thread.sleep(1000) // Vlákno celou sekundu nemůže vykonávat jinou práci.
delay(1000)        // Pozastaví korutinu, její vlákno se může uvolnit.
```

`delay` se volá ze suspend prostředí. Po uplynutí času může korutina pokračovat, jakmile ji dispatcher naplánuje. Není zaručeno, že se probudí v přesném okamžiku.

## Co znamená suspend

Klíčové slovo **`suspend`** dovoluje, aby se funkce pozastavila, a omezuje místa, odkud ji lze volat. Neříká, na kterém vlákně poběží, ani nezaručuje, že její implementace neblokuje.

```kotlin
suspend fun badLoad(): String {
    Thread.sleep(1000)
    return "hotovo"
}
```

Taková funkce stále blokuje volající vlákno. Pokud skutečně používáme blokující souborové nebo síťové API, obalíme ho vhodně:

```kotlin
suspend fun loadText(file: File): String = withContext(Dispatchers.IO) {
    file.readText()
}
```

Čtení uvnitř pořád blokuje **pracovní** vlákno. Výhodou je, že nezablokuje main thread a volající korutina může při čekání na výsledek pozastavit svůj postup. Jde o přesunutí blokování, nikoli jeho odstranění z celého systému.

## Volba podle typu práce

`Dispatchers.IO` je určen pro blokující I/O, `Dispatchers.Default` pro náročné výpočty a `Dispatchers.Main` pro UI. Skutečně asynchronní suspend API, například síťové volání Retrofitu, obvykle nepotřebuje další obalení `withContext(IO)` jen kvůli čekání na síť.

`runBlocking` čeká **blokováním vlákna**, proto nepatří do obsluhy Android UI. Používá se zejména na hranici běžného a suspend kódu tam, kde je blokování záměrné.

## Main-safe funkce a místo přepnutí

**Main-safe** suspend funkce se smí zavolat z hlavního vlákna, protože případnou blokující práci přesune sama. Výhodné je zařídit to ve vrstvě, která blokující API zná, například v repository. ViewModel pak nemusí vědět, jestli implementace právě čte soubor nebo používá už asynchronní síťový klient.

Dispatcher lze předat parametrem. V aplikaci použijeme IO pro staré blokující API, při ověřování dosadíme řízený dispatcher. Přesunutí I/O zároveň neznamená, že máme na IO provádět i dlouhé třídění nebo zpracování obrazu; to je výpočetní práce pro Default.

Stejně je potřeba posuzovat **čekání na výsledek**. `Future.get()` a `Thread.join()` blokují volající vlákno, zatímco `Deferred.await()` a `Job.join()` umožňují pozastavení korutiny. Pokud si sice výpočet spustíme na pozadí, ale na main threadu hned zavoláme blokující čekání, problém zamrzlého UI jsme pouze přesunuli na jiný řádek.

## Jak číst sekvenční suspend kód

Po `val text = loadText(file)` se další řádek volající korutiny provede až po získání výsledku. Z pohledu **logického postupu této korutiny** tedy čekáme. Z pohledu **obsazení jejího původního vlákna** ale může být čekání neblokující. Právě rozlišení těchto dvou pohledů vysvětluje, proč suspend kód vypadá sekvenčně a přesto nemusí zastavit UI.

Také suspend funkce může vrátit výsledek okamžitě, například z paměťové cache. Není povinné, aby se při každém zavolání skutečně pozastavila nebo změnila vlákno. Proto se nelze při návrhu synchronizace spoléhat na to, že klíčové slovo `suspend` vždy poskytne prostor jiné úloze.

Pokud knihovna nabízí pouze blokující API, přesun na IO chrání hlavní vlákno, ale jeho zrušení nemusí automaticky přerušit již běžící nativní operaci. Je nutné znát možnosti dané knihovny, například vlastní timeout či cancel. Zrušení Jobu a fyzické zastavení každého vnějšího I/O nejsou bez propojení totožné události.

## Otázky k procvičení

Změní `withContext(IO)` blokující čtení na neblokující implementaci, nebo jen přesune jeho vykonání?

## Zdroje

Hlavní zdroj: PDF 8, str. 23, 34–36, 46–48.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md#24-asynchronn%C3%AD-zpracov%C3%A1n%C3%AD-blokuj%C3%ADc%C3%AD-a-neblokuj%C3%ADc%C3%AD-operace)

[← 23 - Korutiny a vlákna](23%20-%20Korutiny%20a%20vl%C3%A1kna.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [25 - Scope builder context a Flow →](25%20-%20Scope%20builder%20context%20a%20Flow.md)
