# 24. Asynchronní zpracování, blokující a neblokující operace

[← 23 - Korutiny a vlákna](23%20-%20Korutiny%20a%20vl%C3%A1kna.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [25 - Scope builder context a Flow →](25%20-%20Scope%20builder%20context%20a%20Flow.md)

## Obsah

- [Blokující operace](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md#blokuj%C3%ADc%C3%AD-operace)
- [Neblokující čekání](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md#neblokuj%C3%ADc%C3%AD-%C4%8Dek%C3%A1n%C3%AD)
- [Dva pohledy na čekání](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md#dva-pohledy-na-%C4%8Dek%C3%A1n%C3%AD)
- [Co znamená suspend](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md#co-znamen%C3%A1-suspend)
- [Přesunutí blokujícího I/O](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md#p%C5%99esunut%C3%AD-blokuj%C3%ADc%C3%ADho-io)
- [Dispatchery](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md#dispatchery)
- [Čekání na jinou úlohu](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md#%C4%8Dek%C3%A1n%C3%AD-na-jinou-%C3%BAlohu)
- [Zrušení blokující operace](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md#zru%C5%A1en%C3%AD-blokuj%C3%ADc%C3%AD-operace)
- [Otázky k procvičení](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md#zdroje)

## Blokující operace

**Volající vlákno nemůže pokračovat v jiné práci, dokud operace neskončí.** Například běžné blokující čtení souboru nebo `Thread.sleep`.

Na hlavním vlákně tím zastavím obsluhu dotyků a kreslení. Přesun na pracovní vlákno ochrání UI, ale toto pracovní vlákno je během operace stále obsazené.

## Neblokující čekání

**Čekající korutina může uvolnit své vlákno.** Výsledek dostane později a pokračuje až potom.

```kotlin
Thread.sleep(1000) // Zablokuje vlákno na sekundu.
delay(1000)        // Pozastaví korutinu, vlákno lze použít jinak.
```

Po delay je korutina připravená pokračovat, jakmile ji dispatcher naplánuje. Není to přesný časovač s garantovaným okamžikem probuzení.

## Dva pohledy na čekání

Zápis `val text = loadText(file)`:

- **Postup této korutiny** čeká na text. Další řádek se ještě neprovede.
- **Původní vlákno** může při pozastavení obsluhovat jinou práci.

Proto může kód vypadat sekvenčně, a přesto nezamrazit UI. „Čeká korutina“ neznamená automaticky „stojí celé vlákno“.

## Co znamená suspend

**Funkce se smí pozastavit a volá se ze suspend prostředí.** Samotné klíčové slovo neurčuje vlákno ani nezaručuje neblokující implementaci.

```kotlin
suspend fun badLoad(): String {
    Thread.sleep(1000)
    return "hotovo"
}
```

Tato funkce stále blokuje volající vlákno. Suspend funkce také může vrátit výsledek okamžitě z cache - nemusí se při každém volání skutečně pozastavit.

## Přesunutí blokujícího I/O

```kotlin
suspend fun loadText(file: File): String = withContext(Dispatchers.IO) {
    file.readText()
}
```

- `readText` zůstává blokující.
- Blokuje pracovní vlákno na IO, nikoli main thread volající UI korutiny.
- Volající korutina mezitím může být pozastavená.
- Po dokončení dostane text a pokračuje.

**Main-safe funkce** se dá bezpečně volat z hlavního vlákna, protože případnou blokující práci přesune sama. Hodí se to řešit v repository, které konkrétní API zná.

## Dispatchery

- **Main** - změny UI.
- **IO** - blokující síť, disk a podobné čekání.
- **Default** - náročné výpočty, například zpracování obrazu nebo velké třídění.

Skutečně asynchronní suspend API, například síťové volání Retrofitu, obvykle nepotřebuje další IO obal jen kvůli čekání na síť. Posuzuju konkrétní implementaci.

## Čekání na jinou úlohu

- **`Future.get()`** - blokuje vlákno.
- **`Thread.join()`** - blokuje vlákno.
- **`Deferred.await()`** - umožní pozastavení korutiny a vrátí výsledek.
- **`Job.join()`** - umožní pozastavení korutiny do konce úlohy.
- **`runBlocking`** - záměrně blokuje volající vlákno; nepatří do obsluhy Android UI.

Spustit práci na pozadí a hned na main threadu blokujícím způsobem čekat na její výsledek by UI zamrazilo znovu.

## Zrušení blokující operace

Zrušení Jobu nemusí automaticky fyzicky přerušit staré blokující API. Knihovna může potřebovat vlastní `cancel` nebo timeout. Je nutné propojit možnosti daného API s životností korutiny.

## Otázky k procvičení

1. Jak se liší Thread.sleep a delay z pohledu obsazení vlákna?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p><code>Thread.sleep</code> po celou dobu blokuje volající vlákno. <code>delay</code> pozastaví korutinu a umožní vláknu obsluhovat jinou práci. Další řádek čekající korutiny se provede až po pokračování, ale původní vlákno mezitím nemusí stát.</p>
   </details>

2. Proč suspend samo nezaručí neblokující funkci a co přesně změní withContext(Dispatchers.IO) kolem čtení souboru?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Suspend pouze dovoluje pozastavení; implementace může stále volat blokující funkci. <code>withContext(Dispatchers.IO)</code> přesune blokující čtení na vhodné pracovní vlákno, takže nezablokuje main thread. Samotné čtení zůstává blokující na tomto pracovním vlákně.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 8, str. 23, 34–36, 46–48.

[↑ Na začátek](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md#24-asynchronn%C3%AD-zpracov%C3%A1n%C3%AD-blokuj%C3%ADc%C3%AD-a-neblokuj%C3%ADc%C3%AD-operace)

[← 23 - Korutiny a vlákna](23%20-%20Korutiny%20a%20vl%C3%A1kna.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [25 - Scope builder context a Flow →](25%20-%20Scope%20builder%20context%20a%20Flow.md)
