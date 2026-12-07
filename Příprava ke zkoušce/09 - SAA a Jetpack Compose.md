# 09. UI, SAA, Jetpack Compose

[← 08 - Fragmenty](08%20-%20Fragmenty.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [10 - Intenty →](10%20-%20Intenty.md)

**SAA — Single Activity Application** znamená, že hlavní navigaci aplikace hostuje jedna Activity. Jednotlivé obrazovky uvnitř představují fragmenty nebo Compose destinace. Jedna Activity tedy může zobrazovat přihlášení, seznam i detail.

## Obsah

- [Navigace v SAA](09%20-%20SAA%20a%20Jetpack%20Compose.md#navigace-v-saa)
- [Jak funguje Jetpack Compose](09%20-%20SAA%20a%20Jetpack%20Compose.md#jak-funguje-jetpack-compose)
- [Stav, rozmístění a efekty](09%20-%20SAA%20a%20Jetpack%20Compose.md#stav-rozm%C3%ADst%C4%9Bn%C3%AD-a-efekty)
- [Navigace a stav na konkrétním příkladu](09%20-%20SAA%20a%20Jetpack%20Compose.md#navigace-a-stav-na-konkr%C3%A9tn%C3%ADm-p%C5%99%C3%ADkladu)
- [Proč oddělit vlastníka stavu od jeho zobrazení](09%20-%20SAA%20a%20Jetpack%20Compose.md#pro%C4%8D-odd%C4%9Blit-vlastn%C3%ADka-stavu-od-jeho-zobrazen%C3%AD)
- [Otázky k procvičení](09%20-%20SAA%20a%20Jetpack%20Compose.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](09%20-%20SAA%20a%20Jetpack%20Compose.md#zdroje)

## Navigace v SAA

Navigation Component rozlišuje **graf** destinací a přechodů, **NavHost** pro zobrazení aktuální destinace a **NavController**, který provádí navigaci a spravuje back stack. Výhodou je společná navigace, snazší sdílení stavu a jednotný rámec obrazovek. Je potřeba zabránit tomu, aby jedna Activity obsahovala všechnu aplikační logiku.

## Jak funguje Jetpack Compose

Compose je **deklarativní** nástroj pro UI v Kotlinu. Funkce označená `@Composable` popisuje, co se má zobrazit pro aktuální stav: **UI = funkce stavu**. Při změně sledovaného stavu může proběhnout **recomposition**, tedy nové vyhodnocení dotčených částí popisu UI.

```kotlin
@Composable
fun Counter() {
    var count by rememberSaveable { mutableStateOf(0) }
    Button(onClick = { count++ }) {
        Text("Počet: $count")
    }
}
```

`remember` uchová hodnotu při recomposition. `rememberSaveable` navíc umožní obnovu podporovaného malého stavu při znovuvytvoření. Ani jeden nenahrazuje databázi pro dlouhodobá data.

## Stav, rozmístění a efekty

**State hoisting** přesune stav k vlastníkovi, například rodiči nebo ViewModelu. Dítě dostane hodnotu a callback: stav teče dolů, události nahoru. To usnadňuje opakované použití a kontrolu chování.

`Column`, `Row` a `Box` vytvářejí sloupec, řadu a vrstvení. **Modifier** doplňuje velikost, odstupy, vzhled a chování; jeho pořadí ovlivňuje výsledek. `LazyColumn` zobrazuje dlouhé seznamy.

Tělo composable se může vyhodnocovat opakovaně, proto do něj nepatří přímé spuštění síťového požadavku. Pro řízené efekty slouží například `LaunchedEffect`. Stav z Flow lze do UI přebírat přes `collectAsStateWithLifecycle`. Compose lze kombinovat s klasickými View.

## Navigace a stav na konkrétním příkladu

V seznamu kontaktů uživatel klepne na položku a NavController přejde na detail s argumentem `contactId`. U fragmentové navigace může **Safe Args** generovat typované argumenty a akce, u Compose navigace mohou destinace představovat typované trasy v Kotlinu. Seznam ani detail nemusí spouštět další Activity.

Vyhledávací pole v Compose dostává `value` a callback `onValueChange`. Callback změní stav a nový stav určí zobrazený text. Běžné `var query = ""` přímo v těle funkce nestačí: při dalším vyhodnocení by se vytvořilo znovu. `remember` uchová objekt, ale sledování změn zajišťuje například `mutableStateOf`.

Pořadí `Modifier` lze číst jako postupné obalování: `padding` před `background` vytvoří odstup mimo pozadí, po něm uvnitř. `@Preview` umožňuje zkontrolovat komponentu například ve světlém režimu, tmavém režimu a s velkým písmem. Pro postupnou migraci slouží **ComposeView** uvnitř View UI a **AndroidView** pro opačný směr.

## Proč oddělit vlastníka stavu od jeho zobrazení

Představ si čítač použitý na více obrazovkách. Pokud si každý jeho prvek sám vytvoří soukromý stav, rodič nemůže jednoduše nastavit hodnotu, synchronizovat ji s databází nebo obnovit při navigaci. Varianta `Counter(count, onIncrement)` naopak pouze zobrazuje předanou hodnotu a oznamuje událost. Vlastník pak rozhodne, zda hodnotu upraví, uloží nebo odmítne změnu.

Recomposition není znovuspuštění celé aplikace ani vytvoření nové Activity. Jde o opakované vyhodnocení části popisu UI. Funkce proto nesmí předpokládat, že její tělo proběhne právě jednou. Kód jako „při každém zavolání funkce vlož řádek do databáze“ by vedl k opakovaným zápisům bez nové uživatelské akce.

Pro práci vázanou na pobyt určité části v kompozici existují efekty; pro dlouhodobý stav obrazovky ViewModel. Při SAA k tomu přistupuje životnost navigační destinace: přechod na jinou obrazovku může odstranit konkrétní composable, zatímco hostitelská Activity pokračuje. Je proto nutné odlišit život Activity, destinace a jejího stavu.

## Otázky k procvičení

Co spustí recomposition a proč SAA neznamená, že celá aplikace má jedinou obrazovku?

## Zdroje

Hlavní zdroj: PDF 5, str. 53–74.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](09%20-%20SAA%20a%20Jetpack%20Compose.md#09-ui-saa-jetpack-compose)

[← 08 - Fragmenty](08%20-%20Fragmenty.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [10 - Intenty →](10%20-%20Intenty.md)
