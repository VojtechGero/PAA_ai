# 05. UI, principy vývoje, základní komponenty a jejich životní cyklus

[← 04 - Resources a displeje](04%20-%20Resources%20a%20displeje.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [06 - Layouty →](06%20-%20Layouty.md)

Klasické Android UI tvoří strom objektů. **View** je jednotlivý prvek, například tlačítko nebo text. **ViewGroup** je kontejner, který obsahuje a rozmísťuje další prvky. UI lze popsat v XML a při běhu ho **inflací** převést na objekty.

## Obsah

- [Základní prvky a obsluha událostí](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md#z%C3%A1kladn%C3%AD-prvky-a-obsluha-ud%C3%A1lost%C3%AD)
- [Hlavní vlákno](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md#hlavn%C3%AD-vl%C3%A1kno)
- [Život View a vykreslení](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md#%C5%BEivot-view-a-vykreslen%C3%AD)
- [Odezva a přístupnost jsou součástí návrhu](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md#odezva-a-p%C5%99%C3%ADstupnost-jsou-sou%C4%8D%C3%A1st%C3%AD-n%C3%A1vrhu)
- [Od události k novému stavu formuláře](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md#od-ud%C3%A1losti-k-nov%C3%A9mu-stavu-formul%C3%A1%C5%99e)
- [Otázky k procvičení](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md#zdroje)

## Základní prvky a obsluha událostí

`TextView` zobrazuje text, `EditText` přijímá vstup, `Button` spouští akci, `ImageView` zobrazuje obrázek. `CheckBox` a `Switch` reprezentují volbu, `ProgressBar` průběh nebo čekání. Změny sledujeme přes listenery.

```kotlin
binding.saveButton.setOnClickListener {
    val title = binding.titleInput.text.toString()
    viewModel.save(title)
}
```

**View Binding** generuje typované reference k prvkům konkrétního layoutu. Logika ukládání a načítání má být oddělená od samotného zobrazování; UI předává událost a zobrazuje stav. Uživatel má poznat načítání, prázdná data i chybu.

## Hlavní vlákno

Události a změny View patří na **main thread**. Dlouhé výpočty a blokující I/O na něm brání zpracování dotyků a kreslení. Výsledek práce mimo UI vlákno se musí vrátit do kontextu, ve kterém lze UI bezpečně změnit.

## Život View a vykreslení

```text
Vytvoření / inflace → připojení k oknu
→ measure → layout → draw
→ případná další překreslení → odpojení
```

**Measure** stanoví potřebné rozměry, **layout** polohu prvků a **draw** je vykreslí. `requestLayout()` žádá nové měření a rozmístění, `invalidate()` nové vykreslení. Nejde o jednorázový postup: změna dat, velikosti nebo vzhledu může vyvolat další průchod.

Hned po inflaci nemusí mít View finální šířku a výšku. Připojení či odpojení od okna má callbacky `onAttachedToWindow` a `onDetachedFromWindow`. Život konkrétního View je potřeba odlišovat od života Activity nebo Fragmentu, který ho hostuje; držením starého View lze způsobit únik paměti.

## Odezva a přístupnost jsou součástí návrhu

Na displeji s 60 Hz je na snímek přibližně **16,7 ms**, při 120 Hz asi **8,3 ms**. Do tohoto času se musí vejít související zpracování a vykreslení; i operace příliš krátká pro ANR už může způsobit viditelné trhání. Dlouhý listener proto nepředstavuje jen problém výpočtu, ale zdržuje další dotyky ve frontě hlavního vlákna.

Dotykový cíl má být dostatečně velký, běžně alespoň **48 × 48 dp**, i když samotná ikona je menší. Významová ikona potřebuje popisek pro TalkBack, dekorativní obrázek může mít `contentDescription = null`. Text musí zvládnout zvětšené písmo a UI má dávat odezvu na akci, například indikátorem načítání.

U vlastního View jsou užitečné callbacky `onFinishInflate` pro dokončení inflace, `onSizeChanged` pro reakci na novou velikost a `onDetachedFromWindow` pro úklid. Potřebujeme-li rozměry standardního prvku, počkáme například přes `doOnLayout`; jednorázová nula v `onCreate` nemusí znamenat chybný layout.

## Od události k novému stavu formuláře

U registračního formuláře listener přečte text, ověří vstup a předá požadavek ViewModelu. UI potom zobrazí stav: například vypne tlačítko při odesílání, ukáže ProgressBar a při chybě doplní vysvětlení u konkrétního pole. Nejde pouze o změnu jednoho TextView: jeden logický stav často ovlivňuje několik prvků současně.

V imperativním UI musí programátor zajistit, aby všechny tyto vlastnosti odpovídaly stejnému stavu. Pokud při opakovaném načítání zapomene skrýt starou chybovou hlášku, obrazovka může současně tvrdit „načítám“ i „načtení selhalo“. Pomáhá mít společnou metodu typu `render(state)`, která popíše celé zobrazení pro daný stav.

UI je také možné vytvářet dynamicky přes konstruktor View a `addView`. Pro několik štítků je to rozumné, pro tisíce databázových položek by vzniklo příliš mnoho objektů. Zde se používá seznam s recyklací. Vykreslovací život View a život dat je přitom potřeba stále oddělovat: nové vytvoření tlačítka neznamená nové založení uživatelského záznamu.

## Otázky k procvičení

Jaký je rozdíl mezi změnou, která vyžaduje `invalidate`, a změnou, která vyžaduje `requestLayout`?

## Zdroje

Hlavní zdroje: PDF 4, str. 4–23; PDF 5, str. 4–9, 37–41.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md#05-ui-principy-v%C3%BDvoje-z%C3%A1kladn%C3%AD-komponenty-a-jejich-%C5%BEivotn%C3%AD-cyklus)

[← 04 - Resources a displeje](04%20-%20Resources%20a%20displeje.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [06 - Layouty →](06%20-%20Layouty.md)
