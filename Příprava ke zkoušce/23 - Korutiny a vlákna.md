# 23. Asynchronní zpracování, korutiny, srovnání s vlákny

[← 22 - Asynchronní zpracování a preempce](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [24 - Blokující a neblokující operace →](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md)

## Obsah

- [Vlákno](23%20-%20Korutiny%20a%20vl%C3%A1kna.md#vl%C3%A1kno)
- [Korutina](23%20-%20Korutiny%20a%20vl%C3%A1kna.md#korutina)
- [Co se děje při pozastavení](23%20-%20Korutiny%20a%20vl%C3%A1kna.md#co-se-d%C4%9Bje-p%C5%99i-pozastaven%C3%AD)
- [Sekvenční zápis](23%20-%20Korutiny%20a%20vl%C3%A1kna.md#sekven%C4%8Dn%C3%AD-z%C3%A1pis)
- [Souběžné nezávislé operace](23%20-%20Korutiny%20a%20vl%C3%A1kna.md#soub%C4%9B%C5%BEn%C3%A9-nez%C3%A1visl%C3%A9-operace)
- [Životnost a rušení](23%20-%20Korutiny%20a%20vl%C3%A1kna.md#%C5%BEivotnost-a-ru%C5%A1en%C3%AD)
- [Co korutiny automaticky neřeší](23%20-%20Korutiny%20a%20vl%C3%A1kna.md#co-korutiny-automaticky-ne%C5%99e%C5%A1%C3%AD)
- [Otázky k procvičení](23%20-%20Korutiny%20a%20vl%C3%A1kna.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](23%20-%20Korutiny%20a%20vl%C3%A1kna.md#zdroje)

## Vlákno

**Prostředek vykonávání kódu plánovaný operačním systémem.** Každé vlákno potřebuje vlastní prostředky.

- Může běžet paralelně s jinými vlákny podle dostupných jader.
- Blokující operace ho obsadí až do dokončení.
- Vytvořit samostatné vlákno pro každé čekání je nákladné.

## Korutina

**Pozastavitelný výpočet běžící na vlákně.** Při čekání může vlákno uvolnit, aby na něm běžela jiná práce.

- Mnoho čekajících korutin může využít menší počet vláken.
- Korutina není proces ani automaticky nové vlákno.
- Kde poběží, určuje dispatcher.
- Na vícevláknovém dispatcheru může po pozastavení pokračovat na jiném vlákně.
- Zrušení je obvykle kooperativní.

## Co se děje při pozastavení

Kompilátor může suspend kód převést na **stavový automat**. Uloží místo pokračování a potřebné lokální hodnoty.

**Continuation = pokračování výpočtu.** Po dokončení čekané operace se korutina obnoví a pokračuje dalším krokem. Pro každou čekající korutinu není potřeba držet celé zablokované vlákno.

Korutina ale stále zabírá paměť. Pokud drží velký objekt nebo staré UI, může ho zbytečně udržovat živé.

## Sekvenční zápis

```kotlin
viewModelScope.launch {
    val note = api.getNote(7)
    val title = withContext(Dispatchers.Default) {
        expensiveFormat(note)
    }
    state.value = title
}
```

1. Získat poznámku přes main-safe suspend API.
2. Náročné formátování provést na Default.
3. Výsledek předat do stavu UI.

Další řádek této korutiny čeká na předchozí výsledek. Při pozastavení ale hlavní vlákno může zpracovávat jiné události.

**Suspend samo nespustí jednotlivé řádky souběžně.** Pokud posts potřebují `user.id`, nejprve načtu user a až potom posts.

## Souběžné nezávislé operace

```kotlin
coroutineScope {
    val profile = async { repository.loadProfile() }
    val catalog = async { repository.loadCatalog() }
    show(profile.await(), catalog.await())
}
```

Ukázka předpokládá main-safe metody a prostředí vhodné pro `show`.

- Obě úlohy vzniknou před prvním `await`.
- Čekání se může překrývat.
- Kdybych po každém `async` hned čekal přes `await`, operace by běžely postupně.
- Dvě `delay(1000)` mohou na jednom vlákně čekat souběžně přibližně jednu sekundu.
- Dva CPU výpočty se na jednom vlákně současně nevykonají; pro paralelismus jsou potřeba vhodná vlákna a jádra.

## Životnost a rušení

Korutiny patří do scope odpovídajícího práci. Například `viewModelScope` se zruší s ViewModelem.

- Rodič spravuje své podúlohy.
- Dlouhá smyčka kontroluje zrušení například přes `ensureActive()`.
- Běžná chyba dítěte může zrušit sourozence.
- Supervisor umožní oddělit jejich selhání, ale výjimky stále musím ošetřit.

## Co korutiny automaticky neřeší

- Blokující funkce uvnitř `launch` zůstává blokující.
- Sdílená proměnná není automaticky bezpečná pro souběžné zápisy.
- Vlastník musí určit, co má pokračovat po odchodu z obrazovky.

Pro sdílený stav lze použít Mutex, atomické operace nebo jediného vlastníka změn. Nízká režie korutin nenahrazuje správné řízení dat.

## Otázky k procvičení

1. Proč tisíc čekajících korutin nemusí potřebovat tisíc vláken?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Pozastavená korutina si uchová potřebný stav a pokračování, ale nemusí držet jedno celé zablokované vlákno. Během čekání se stejné vlákno může věnovat jiným korutinám. Náročný výpočet ale stále potřebuje skutečný čas procesoru a pro paralelismus i vhodná vlákna a jádra.</p>
   </details>

2. Jak pomocí async a await spustíš dvě nezávislá načtení souběžně a jak bys je omylem provedl postupně?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Nejprve vytvořím obě úlohy přes async a až potom čekám na jejich výsledky: <code>val a = async { loadA() }; val b = async { loadB() }; use(a.await(), b.await())</code>. Kdybych první async hned následoval await a teprve potom vytvořil druhý, načítání by proběhla postupně.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 8, str. 17–27, 43. Doplňující upřesnění: [základy korutin](https://kotlinlang.org/docs/coroutines-basics.html).

[↑ Na začátek](23%20-%20Korutiny%20a%20vl%C3%A1kna.md#23-asynchronn%C3%AD-zpracov%C3%A1n%C3%AD-korutiny-srovn%C3%A1n%C3%AD-s-vl%C3%A1kny)

[← 22 - Asynchronní zpracování a preempce](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [24 - Blokující a neblokující operace →](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md)
