# 22. Asynchronní zpracování, princip, důvody, preempce

[← 21 - BroadcastReceiver data a oprávnění](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [23 - Korutiny a vlákna →](23%20-%20Korutiny%20a%20vl%C3%A1kna.md)

## Obsah

- [Asynchronní zpracování](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md#asynchronn%C3%AD-zpracov%C3%A1n%C3%AD)
- [Proč to Android potřebuje](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md#pro%C4%8D-to-android-pot%C5%99ebuje)
- [I/O-bound a CPU-bound](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md#io-bound-a-cpu-bound)
- [Souběžnost vs paralelismus](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md#soub%C4%9B%C5%BEnost-vs-paralelismus)
- [Preempce](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md#preempce)
- [Kooperativní pozastavení](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md#kooperativn%C3%AD-pozastaven%C3%AD)
- [Závislosti a sdílená data](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md#z%C3%A1vislosti-a-sd%C3%ADlen%C3%A1-data)
- [Výsledek ve správné obrazovce](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md#v%C3%BDsledek-ve-spr%C3%A1vn%C3%A9-obrazovce)
- [Otázky k procvičení](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md#zdroje)

## Asynchronní zpracování

**Operaci spustím teď, výsledek převezmu později.** Aplikace mezitím může zpracovávat další události.

Příklad: spustím načítání ze serveru, ukážu indikátor, UI dál reaguje. Po dokončení zobrazím data nebo chybu.

```text
UI:       start načítání → obsluha dotyků → zobrazení výsledku
Operace:                 práce / čekání → výsledek
```

Výsledek může přijít callbackem, přes Future, suspend funkci nebo proud hodnot. Vždy řeším i chybu, zrušení a odchod uživatele z obrazovky.

## Proč to Android potřebuje

**Main thread obsluhuje dotyky a vykreslování.** Při dlouhém čekání na síť nebo disk nemůže současně obsluhovat UI.

- **Jank** - vynechané snímky, viditelné trhání.
- **Zamrznutí** - delší nereagování obrazovky.
- **ANR** (Application Not Responding) - překročení systémového limitu odezvy.

Cílem není jen vyhnout se ANR. UI má reagovat rychle i při operaci, která do limitu ANR ještě spadá.

## I/O-bound a CPU-bound

- **I/O-bound** - hlavně čekání na síť, disk nebo jiný vstup/výstup.
- **CPU-bound** - skutečný výpočet, například zpracování obrazu.

Čekání lze překrýt jinou prací. Výpočet potřebuje čas procesoru; samotné vytvoření více úloh nezrychlí jeden sériový algoritmus.

V korutinách se pro blokující I/O používá IO dispatcher, pro náročné výpočty Default. UI změny patří na Main.

## Souběžnost vs paralelismus

- **Souběžnost (concurrency)** - více úloh se časově překrývá. Mohou se střídat na jediném jádře.
- **Paralelismus** - více úloh se skutečně vykonává ve stejný okamžik, například na různých jádrech.
- **Asynchronní API** - výsledek získám později. Samo nezaručuje paralelní výpočet.

Příklad: dvě korutiny čekají na dvě odpovědi. Čekání může probíhat souběžně i bez dvou současně počítajících jader.

## Preempce

**Plánovač OS odebere běžícímu vláknu procesor a pustí jiné vlákno.** První vlákno nemusí dobrovolně předat řízení.

To ale neopraví dlouhý callback na main threadu. OS může spustit jiný proces, ale naše fronta UI pořád čeká na dokončení tohoto callbacku.

## Kooperativní pozastavení

**Korutina při vhodné operaci sama umožní pozastavení.** Například při `delay` uvolní vlákno pro jinou práci.

- Zrušení také vyžaduje spolupráci - dlouhá smyčka musí zrušení kontrolovat.
- Vlákno, na kterém korutina běží, dál podléhá preemptivnímu plánování OS.
- Preempce vláken a kooperativní chování korutin tedy mohou existovat současně.

## Závislosti a sdílená data

Nejdřív musím získat uživatele, až potom jeho příspěvky podle ID - závislé kroky patří za sebe. Dvě nezávislá načtení lze spustit souběžně.

Přesun mimo UI sám nezajistí správné pořadí zápisů. Sdílená data mohou potřebovat synchronizaci, například Mutex nebo atomickou operaci.

## Výsledek ve správné obrazovce

Starý požadavek nesmí po dokončení přepsat už otevřený nový detail. Pomáhá zrušení předchozí práce, ID požadavku a jasný vlastník stavu.

Thread, Handler, Executor nebo korutiny řeší různé části spuštění. I při použití pozadí může `Future.get()` na main threadu UI zablokovat - záleží také na způsobu čekání na výsledek.

## Otázky k procvičení

1. Jaký je rozdíl mezi asynchronním zpracováním, souběžností a paralelismem?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Asynchronní zpracování znamená spuštění operace a převzetí výsledku později. Souběžnost znamená časové překrývání více úloh, které se mohou střídat na jediném jádře. Paralelismus znamená skutečné současné vykonávání, například na více jádrech. Asynchronní API samo paralelismus nezaručuje.</p>
   </details>

2. Co znamená preempce vláken a jak se liší od kooperativního pozastavení korutiny?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Při preempci plánovač OS odebere vláknu procesor, aniž by vlákno muselo dobrovolně předat řízení. Korutina při kooperativním pozastavení umožní přerušení svého postupu například u delay. Její vlákno dál podléhá plánování OS; dlouhá smyčka musí navíc sama spolupracovat se zrušením.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 8, str. 4–15, 21.

[↑ Na začátek](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md#22-asynchronn%C3%AD-zpracov%C3%A1n%C3%AD-princip-d%C5%AFvody-preempce)

[← 21 - BroadcastReceiver data a oprávnění](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [23 - Korutiny a vlákna →](23%20-%20Korutiny%20a%20vl%C3%A1kna.md)
