# 22. Asynchronní zpracování, princip, důvody, preempce

[← 21 - BroadcastReceiver data a oprávnění](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [23 - Korutiny a vlákna →](23%20-%20Korutiny%20a%20vl%C3%A1kna.md)

**Asynchronní zpracování** znamená, že zahájíme operaci a její výsledek převezmeme později. Volající nemusí po celou dobu nečinně čekat. V mobilní aplikaci je hlavním důvodem udržet odezvu UI během síťové komunikace, práce s diskem nebo dlouhého výpočtu.

## Obsah

- [Proč je důležité hlavní vlákno](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md#pro%C4%8D-je-d%C5%AFle%C5%BEit%C3%A9-hlavn%C3%AD-vl%C3%A1kno)
- [Souběžnost a paralelismus](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md#soub%C4%9B%C5%BEnost-a-paralelismus)
- [Preempce a kooperace](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md#preempce-a-kooperace)
- [Tři důsledky špatně naplánované práce](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md#t%C5%99i-d%C5%AFsledky-%C5%A1patn%C4%9B-napl%C3%A1novan%C3%A9-pr%C3%A1ce)
- [Časová závislost a návrat do správného UI](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md#%C4%8Dasov%C3%A1-z%C3%A1vislost-a-n%C3%A1vrat-do-spr%C3%A1vn%C3%A9ho-ui)
- [Otázky k procvičení](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md#zdroje)

## Proč je důležité hlavní vlákno

**Main thread** zpracovává události a vykreslování. Pokud ho dlouho zaměstnáme nebo zablokujeme, aplikace přestane reagovat na dotyky a může vzniknout **ANR — Application Not Responding**. I když požadavek na server nakonec uspěje, čekání na hlavním vlákně je pro uživatele problém.

```text
UI:       zahájit načtení → dál reagovat → zobrazit výsledek
Operace:                   čekání / práce → dokončení
```

Výsledek může dorazit přes callback, Future, suspend funkci nebo proud hodnot. UI musí současně umět zobrazit načítání, chybu a zrušení. Pokud uživatel obrazovku opustí, je potřeba určit, zda má práce pokračovat.

## Souběžnost a paralelismus

**Souběžnost** znamená, že se více úloh časově překrývá. Mohou se střídat i na jediném jádře. **Paralelismus** znamená, že se skutečně vykonávají ve stejný okamžik, například na různých jádrech. Asynchronní API samo nezaručuje paralelní výpočet.

## Preempce a kooperace

**Preempce** je odebrání procesoru běžícímu vláknu plánovačem operačního systému, aby mohlo běžet jiné vlákno. Vlákno nemusí samo dobrovolně předat řízení.

Kotlin korutiny používají pro pozastavení a zrušení převážně **kooperativní** mechanismy: uvolní své vlákno při pozastavení a kontrolují zrušení ve vhodných bodech. Vlákno, na kterém korutina běží, však stále podléhá preemptivnímu plánování OS.

Asynchronnost navíc přináší sdílený stav, možné závody a nutnost správné synchronizace. Přesun operace z UI vlákna sám o sobě nezaručí správné pořadí dvou současných zápisů.

## Tři důsledky špatně naplánované práce

Prvním projevem dlouhé práce bývá **jank**, tedy zahozené snímky. Delší blokování přinese viditelné zamrznutí a až další hranicí může být ANR. Přesná hranice ANR závisí na typu události a verzi systému, takže cílem není pouze stihnout několikasekundový limit: běžná odezva UI má být mnohem rychlejší.

Rozlišujeme **I/O-bound** úlohu, která hlavně čeká na disk nebo síť, a **CPU-bound** úlohu, která skutečně počítá. Čekání lze často překrýt jinou prací; náročný výpočet potřebuje výpočetní kapacitu a vhodný dispatcher. Vytvoření dalších úloh samo nezrychlí jediný sériový výpočet.

Historicky se používaly Thread, Handler, Executor nebo AsyncTask. Například Executor znovu využívá fond vláken, ale `Future.get()` může volajícího zablokovat. Vedle způsobu spuštění je vždy potřeba řešit návrat výsledku, chybu a zánik vlastníka; jinak výsledek doběhne do obrazovky, kterou uživatel mezitím opustil.

## Časová závislost a návrat do správného UI

U načítání profilu musí nejprve přijít ID uživatele a teprve potom lze načíst jeho konkrétní data. Tyto kroky mají závislost a nemá smysl je spouštět bezhlavě současně. Dvě nezávislá načtení, například profil a veřejný katalog, naopak mohou časově překrývat čekání. Souběžnost se volí podle závislostí, ne podle toho, kolik klíčových slov `async` v kódu použijeme.

Výsledek musí dorazit tomu vlastníkovi, který ho ještě potřebuje. Pokud uživatel mezitím otevřel jiný detail, starý požadavek nesmí přepsat nový obsah jen proto, že se dokončil později. Pomáhá rušení předchozí práce, identita požadavku a centrální správa stavu obrazovky.

Preemptivní plánování operačního systému navíc neznamená, že hlavní vlákno bezpečně dokončí všechny UI callbacky včas. Dlouhý výpočet uvnitř jednoho callbacku stále obsazuje jeho zpracování. OS může pustit jiný proces, ale naše fronta dotyků a kreslení tím ještě nedostane hotovou odpověď.

## Otázky k procvičení

Může aplikace pracovat asynchronně i bez paralelního běhu na dvou jádrech?

## Zdroje

Hlavní zdroj: PDF 8, str. 4–15, 21.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md#22-asynchronn%C3%AD-zpracov%C3%A1n%C3%AD-princip-d%C5%AFvody-preempce)

[← 21 - BroadcastReceiver data a oprávnění](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [23 - Korutiny a vlákna →](23%20-%20Korutiny%20a%20vl%C3%A1kna.md)
