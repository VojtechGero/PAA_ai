# Otázky 22–24

[← Otázky 19–21](19-21%20-%20Notifikace%2C%20Broadcast%2C%20BroadcastReceiver.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 25–27 →](25-27%20-%20Scope%20a%20Flow%2C%20Job%2C%20REST.md)

Každá otázka má vlastní výklad. Čísla odpovídají pořadí ve zkouškovém zadání. Ukázky jsou zkrácené a vynechávají importy nebo okolní projekt.

- [22. Asynchronní zpracování, princip, důvody, preempce](22-24%20-%20Asynchronnost%2C%20korutiny%2C%20blokov%C3%A1n%C3%AD.md#ot%C3%A1zka-22-asynchronn%C3%AD-zpracov%C3%A1n%C3%AD-princip-d%C5%AFvody-preempce)
- [23. Asynchronní zpracování, korutiny, srovnání s vlákny](22-24%20-%20Asynchronnost%2C%20korutiny%2C%20blokov%C3%A1n%C3%AD.md#ot%C3%A1zka-23-asynchronn%C3%AD-zpracov%C3%A1n%C3%AD-korutiny-srovn%C3%A1n%C3%AD-s-vl%C3%A1kny)
- [24. Asynchronní zpracování, blokující a neblokující operace](22-24%20-%20Asynchronnost%2C%20korutiny%2C%20blokov%C3%A1n%C3%AD.md#ot%C3%A1zka-24-asynchronn%C3%AD-zpracov%C3%A1n%C3%AD-blokuj%C3%ADc%C3%AD-a-neblokuj%C3%ADc%C3%AD-operace)

---

## Otázka 22: Asynchronní zpracování, princip, důvody, preempce

**Asynchronní zpracování** znamená, že zahájíme operaci a její výsledek převezmeme později. Volající nemusí po celou dobu nečinně čekat. V mobilní aplikaci je hlavním důvodem udržet odezvu UI během síťové komunikace, práce s diskem nebo dlouhého výpočtu.

### Proč je důležité hlavní vlákno

**Main thread** zpracovává události a vykreslování. Pokud ho dlouho zaměstnáme nebo zablokujeme, aplikace přestane reagovat na dotyky a může vzniknout **ANR — Application Not Responding**. I když požadavek na server nakonec uspěje, čekání na hlavním vlákně je pro uživatele problém.

```text
UI:       zahájit načtení → dál reagovat → zobrazit výsledek
Operace:                   čekání / práce → dokončení
```

Výsledek může dorazit přes callback, Future, suspend funkci nebo proud hodnot. UI musí současně umět zobrazit načítání, chybu a zrušení. Pokud uživatel obrazovku opustí, je potřeba určit, zda má práce pokračovat.

### Souběžnost a paralelismus

**Souběžnost** znamená, že se více úloh časově překrývá. Mohou se střídat i na jediném jádře. **Paralelismus** znamená, že se skutečně vykonávají ve stejný okamžik, například na různých jádrech. Asynchronní API samo nezaručuje paralelní výpočet.

### Preempce a kooperace

**Preempce** je odebrání procesoru běžícímu vláknu plánovačem operačního systému, aby mohlo běžet jiné vlákno. Vlákno nemusí samo dobrovolně předat řízení.

Kotlin korutiny používají pro pozastavení a zrušení převážně **kooperativní** mechanismy: uvolní své vlákno při pozastavení a kontrolují zrušení ve vhodných bodech. Vlákno, na kterém korutina běží, však stále podléhá preemptivnímu plánování OS.

Asynchronnost navíc přináší sdílený stav, možné závody a nutnost správné synchronizace. Přesun operace z UI vlákna sám o sobě nezaručí správné pořadí dvou současných zápisů.

### Tři důsledky špatně naplánované práce

Prvním projevem dlouhé práce bývá **jank**, tedy zahozené snímky. Delší blokování přinese viditelné zamrznutí a až další hranicí může být ANR. Přesná hranice ANR závisí na typu události a verzi systému, takže cílem není pouze stihnout několikasekundový limit: běžná odezva UI má být mnohem rychlejší.

Rozlišujeme **I/O-bound** úlohu, která hlavně čeká na disk nebo síť, a **CPU-bound** úlohu, která skutečně počítá. Čekání lze často překrýt jinou prací; náročný výpočet potřebuje výpočetní kapacitu a vhodný dispatcher. Vytvoření dalších úloh samo nezrychlí jediný sériový výpočet.

Historicky se používaly Thread, Handler, Executor nebo AsyncTask. Například Executor znovu využívá fond vláken, ale `Future.get()` může volajícího zablokovat. Vedle způsobu spuštění je vždy potřeba řešit návrat výsledku, chybu a zánik vlastníka; jinak výsledek doběhne do obrazovky, kterou uživatel mezitím opustil.

**Zkus si odpovědět:** Může aplikace pracovat asynchronně i bez paralelního běhu na dvou jádrech?

*Hlavní zdroj: PDF 8, str. 4–15, 21.*

[↑ Obsah tohoto souboru](22-24%20-%20Asynchronnost%2C%20korutiny%2C%20blokov%C3%A1n%C3%AD.md#ot%C3%A1zky-2224)

---

## Otázka 23: Asynchronní zpracování, korutiny, srovnání s vlákny

**Vlákno** je prostředek vykonávání kódu plánovaný operačním systémem. **Korutina** je pozastavitelný výpočet, který běží na vlákně, ale při čekání ho může uvolnit pro jinou práci. Mnoho korutin tak může využívat menší počet vláken.

### Srovnání

| Vlastnost | Vlákno | Korutina |
| --- | --- | --- |
| Kdo řídí vykonávání | Plánovač OS. | Knihovna korutin ve spolupráci s dispatchery a vlákny. |
| Čekání | Blokující operace obsadí vlákno. | Pozastavující operace může vlákno uvolnit. |
| Náklady na mnoho úloh | Samostatná vlákna bývají nákladnější. | Pozastavené korutiny jsou lehčí. |
| Zrušení | Záleží na API a reakci na přerušení. | Standardně kooperativní přes Job a body kontroly. |

Korutina není proces ani automaticky nové vlákno. Na vícevláknovém dispatcheru může po pozastavení pokračovat na jiném vlákně, zatímco `Dispatchers.Main` ji vrací do UI kontextu.

### Jak vypadá sekvenční asynchronní kód

```kotlin
viewModelScope.launch {
    val note = api.getNote(7)  // suspend síťové API
    val title = withContext(Dispatchers.Default) {
        expensiveFormat(note)
    }
    state.value = title
}
```

Kód se čte shora dolů, ale během pozastavení může hlavní vlákno obsluhovat UI. Přesný způsob vykonání určuje implementace API a dispatcher. Blokující knihovní funkce se nezmění na neblokující jen tím, že ji zavoláme uvnitř `launch`.

### Vlastnictví a sdílená data

Korutiny se mají spouštět ve scope odpovídajícím životnosti práce. Zrušení vlastníka může zrušit i jeho podúlohy. Dlouhá výpočetní smyčka musí sama kontrolovat zrušení, například `ensureActive()`.

Korutiny automaticky neřeší souběžné přístupy ke sdíleným proměnným. Dvě korutiny měnící stejnou hodnotu mohou potřebovat `Mutex`, atomickou operaci nebo řízení přístupu jedním vlastníkem stavu.

### Co si korutina pamatuje při pozastavení

Kompilátor může suspend kód převést na **stavový automat**. Uloží potřebné lokální hodnoty a místo, na kterém má výpočet pokračovat. Objekt **Continuation** představuje pokračování; po dokončení čekané operace se korutina obnoví a pokračuje dalším krokem. Není potřeba držet jedno celé zablokované vlákno pro každé čekání.

Sekvenční zápis přesto zůstává sekvenční: `val user = loadUser(); val posts = loadPosts(user.id)` nejprve získá uživatele a až potom načte jeho příspěvky. To je správně, pokud druhá operace závisí na první. **Suspend neznamená automaticky souběh** jednotlivých řádků.

Pro nezávislé operace lze spustit dvě `async` před prvním `await` a výsledky potom spojit. Když ale za každým `async` okamžitě zavoláme `await`, často si souběh zbytečně zrušíme. Přínos korutin tedy spočívá i v řízení závislostí úloh, nikoli jen v menší režii oproti vláknům.

**Zkus si odpovědět:** Proč tisíc čekajících korutin nemusí vyžadovat tisíc vláken?

*Hlavní zdroj: PDF 8, str. 17–27, 43. Doplňující upřesnění: [základy korutin](https://kotlinlang.org/docs/coroutines-basics.html).*

[↑ Obsah tohoto souboru](22-24%20-%20Asynchronnost%2C%20korutiny%2C%20blokov%C3%A1n%C3%AD.md#ot%C3%A1zky-2224)

---

## Otázka 24: Asynchronní zpracování, blokující a neblokující operace

**Blokující operace** zabere volající vlákno, dokud neskončí. **Neblokující operace** umožní vláknu během čekání obsloužit jinou práci. U korutin je častým mechanismem **pozastavení**: čeká konkrétní korutina, ne její vlákno.

### Dva různé způsoby čekání

```kotlin
Thread.sleep(1000) // Vlákno celou sekundu nemůže vykonávat jinou práci.
delay(1000)        // Pozastaví korutinu, její vlákno se může uvolnit.
```

`delay` se volá ze suspend prostředí. Po uplynutí času může korutina pokračovat, jakmile ji dispatcher naplánuje. Není zaručeno, že se probudí v přesném okamžiku.

### Co znamená suspend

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

### Volba podle typu práce

`Dispatchers.IO` je určen pro blokující I/O, `Dispatchers.Default` pro náročné výpočty a `Dispatchers.Main` pro UI. Skutečně asynchronní suspend API, například síťové volání Retrofitu, obvykle nepotřebuje další obalení `withContext(IO)` jen kvůli čekání na síť.

`runBlocking` čeká **blokováním vlákna**, proto nepatří do obsluhy Android UI. Používá se zejména na hranici běžného a suspend kódu tam, kde je blokování záměrné.

### Main-safe funkce a místo přepnutí

**Main-safe** suspend funkce se smí zavolat z hlavního vlákna, protože případnou blokující práci přesune sama. Výhodné je zařídit to ve vrstvě, která blokující API zná, například v repository. ViewModel pak nemusí vědět, jestli implementace právě čte soubor nebo používá už asynchronní síťový klient.

Dispatcher lze předat parametrem. V aplikaci použijeme IO pro staré blokující API, při ověřování dosadíme řízený dispatcher. Přesunutí I/O zároveň neznamená, že máme na IO provádět i dlouhé třídění nebo zpracování obrazu; to je výpočetní práce pro Default.

Stejně je potřeba posuzovat **čekání na výsledek**. `Future.get()` a `Thread.join()` blokují volající vlákno, zatímco `Deferred.await()` a `Job.join()` umožňují pozastavení korutiny. Pokud si sice výpočet spustíme na pozadí, ale na main threadu hned zavoláme blokující čekání, problém zamrzlého UI jsme pouze přesunuli na jiný řádek.

**Zkus si odpovědět:** Změní `withContext(IO)` blokující čtení na neblokující implementaci, nebo jen přesune jeho vykonání?

*Hlavní zdroj: PDF 8, str. 23, 34–36, 46–48.*

[↑ Obsah tohoto souboru](22-24%20-%20Asynchronnost%2C%20korutiny%2C%20blokov%C3%A1n%C3%AD.md#ot%C3%A1zky-2224)

---

[← Otázky 19–21](19-21%20-%20Notifikace%2C%20Broadcast%2C%20BroadcastReceiver.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 25–27 →](25-27%20-%20Scope%20a%20Flow%2C%20Job%2C%20REST.md)
