# 09. UI, SAA, Jetpack Compose

[← 08 - Fragmenty](08%20-%20Fragmenty.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [10 - Intenty →](10%20-%20Intenty.md)

## Obsah

- [SAA - Single Activity Application](09%20-%20SAA%20a%20Jetpack%20Compose.md#saa---single-activity-application)
- [Navigation Component](09%20-%20SAA%20a%20Jetpack%20Compose.md#navigation-component)
- [Jetpack Compose](09%20-%20SAA%20a%20Jetpack%20Compose.md#jetpack-compose)
- [Stav v Compose](09%20-%20SAA%20a%20Jetpack%20Compose.md#stav-v-compose)
- [State hoisting](09%20-%20SAA%20a%20Jetpack%20Compose.md#state-hoisting)
- [Layouty a Modifier](09%20-%20SAA%20a%20Jetpack%20Compose.md#layouty-a-modifier)
- [Efekty a propojení s ostatním UI](09%20-%20SAA%20a%20Jetpack%20Compose.md#efekty-a-propojen%C3%AD-s-ostatn%C3%ADm-ui)
- [Otázky k procvičení](09%20-%20SAA%20a%20Jetpack%20Compose.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](09%20-%20SAA%20a%20Jetpack%20Compose.md#zdroje)

## SAA - Single Activity Application

**Jedna hlavní Activity hostuje více obrazovek.** Obrazovky tvoří fragmenty nebo Compose destinace: přihlášení, seznam, detail.

Výhody: společná navigace, snazší sdílení stavu, společný vzhled okolí obrazovek. Logiku pořád rozděluju do dalších tříd; všechno nepatří do jedné velké Activity.

## Navigation Component

- **Destinace** - konkrétní obrazovka.
- **Navigační graf** - destinace a možné přechody.
- **NavHost** - místo pro zobrazení aktuální destinace.
- **NavController** - provádí přechody a spravuje back stack.
- **Argumenty** - data potřebná pro otevření, například `contactId`.

Příklad: kliknu na kontakt → NavController otevře detail s ID → detail načte kontakt. Není potřeba nová Activity. U fragmentů může Safe Args pomoci s typovanými argumenty; Compose má navigaci přes trasy.

## Jetpack Compose

**Deklarativní UI v Kotlinu.** Popíšu, jak má UI vypadat pro daný stav. Compose se postará o jeho aktualizaci.

```text
Klasické View: změň text konkrétního TextView
Compose:       pro aktuální count zobraz Text("Počet: ...")
```

- **`@Composable`** - označení funkce tvořící UI.
- **Recomposition** - nové vyhodnocení dotčených částí UI při změně sledovaného stavu.
- Neznamená restart aplikace ani vytvoření nové Activity.
- Tělo funkce může proběhnout opakovaně.

## Stav v Compose

- **`mutableStateOf`** - stav, jehož změny Compose sleduje.
- **`remember`** - uchová hodnotu mezi recomposition.
- **`rememberSaveable`** - navíc umožní obnovu podporovaného malého stavu po znovuvytvoření.
- **ViewModel** - stav a logika obrazovky.
- **Databáze / soubor** - dlouhodobá data.

```kotlin
@Composable
fun Counter() {
    var count by rememberSaveable { mutableStateOf(0) }
    Button(onClick = { count++ }) {
        Text("Počet: $count")
    }
}
```

Obyčejné `var count = 0` v těle funkce nestačí: při dalším vyhodnocení by se vytvořilo znovu a změna sama není sledovaným stavem.

## State hoisting

**Stav přesunu do rodiče nebo ViewModelu.** Dítě dostane hodnotu a callback pro událost.

Příklad: `Counter(count, onIncrement)`. Counter zobrazí počet a ohlásí kliknutí; vlastník stav změní nebo uloží.

**Stav dolů, události nahoru.** Díky tomu může stejný prvek používat více obrazovek a rodič řídí jejich společná data.

## Layouty a Modifier

- **Column** - sloupec.
- **Row** - řada.
- **Box** - vrstvení.
- **LazyColumn** - dlouhý seznam tvořený podle potřeby.
- **Modifier** - velikost, odstupy, barva, kliknutí a další vlastnosti.

Pořadí Modifierů ovlivňuje výsledek. `padding` před `background` vytvoří odstup mimo pozadí, po něm uvnitř pozadí.

## Efekty a propojení s ostatním UI

- Síťový požadavek nebo zápis do databáze nespouštím přímo v těle composable - při recomposition by se mohl opakovat.
- **`LaunchedEffect`** - spuštění práce řízené životem kompozice a klíčem efektu.
- **`collectAsStateWithLifecycle`** - převod Flow na stav UI s ohledem na životní cyklus.
- **`@Preview`** - náhled komponenty, například pro různé motivy a velikosti písma.
- **ComposeView** vloží Compose do View UI; **AndroidView** vloží klasické View do Compose.

Activity může pokračovat, i když její konkrétní destinace zanikne. Stav a práci proto vážu na správného vlastníka.

## Otázky k procvičení

1. Co spouští recomposition a proč nepatří síťový požadavek přímo do těla composable?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Recomposition může vyvolat změna sledovaného stavu. Dotčené části popisu UI se znovu vyhodnotí. Požadavek spuštěný přímo v těle composable by se tak mohl opakovat bez nové akce uživatele; práci řídím například přes ViewModel nebo odpovídající efekt.</p>
   </details>

2. Co znamená state hoisting a jak bys navrhl čítač, jehož hodnotu řídí rodič?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>State hoisting přesune stav do rodiče nebo ViewModelu. Čítač dostane například <code>count</code> a callback <code>onIncrement</code>: sám zobrazí hodnotu a oznámí kliknutí. Rodič rozhodne o změně, uložení a sdílení hodnoty.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 5, str. 53–74.

[↑ Na začátek](09%20-%20SAA%20a%20Jetpack%20Compose.md#09-ui-saa-jetpack-compose)

[← 08 - Fragmenty](08%20-%20Fragmenty.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [10 - Intenty →](10%20-%20Intenty.md)
