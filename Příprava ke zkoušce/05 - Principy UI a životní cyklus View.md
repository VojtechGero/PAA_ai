# 05. UI, principy vývoje, základní komponenty a jejich životní cyklus

[← 04 - Resources a displeje](04%20-%20Resources%20a%20displeje.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [06 - Layouty →](06%20-%20Layouty.md)

## Obsah

- [Princip klasického UI](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md#princip-klasick%C3%A9ho-ui)
- [Základní UI prvky](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md#z%C3%A1kladn%C3%AD-ui-prvky)
- [Main thread](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md#main-thread)
- [Měření a vykreslení View](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md#m%C4%9B%C5%99en%C3%AD-a-vykreslen%C3%AD-view)
- [Callbacky View](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md#callbacky-view)
- [Stav obrazovky](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md#stav-obrazovky)
- [Přístupnost a ovládání](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md#p%C5%99%C3%ADstupnost-a-ovl%C3%A1d%C3%A1n%C3%AD)
- [Otázky k procvičení](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md#zdroje)

## Princip klasického UI

**UI tvoří strom objektů.** Rodič obsahuje děti a určuje jejich rozmístění.

- **View** - jeden prvek, například tlačítko nebo text.
- **ViewGroup** - kontejner dalších prvků, například LinearLayout.
- **XML layout** - popis stromu uložený v resources.
- **Inflace** - převedení XML na skutečné objekty View za běhu.

Prvky lze vytvořit i přímo v Kotlinu a přidat přes `addView`. Pro velký seznam se používá recyklace, jinak by vznikalo příliš mnoho objektů.

## Základní UI prvky

- **TextView** - zobrazení textu.
- **EditText** - zadávání textu.
- **Button** - spuštění akce.
- **ImageView** - obrázek.
- **CheckBox / Switch** - volba nebo přepnutí stavu.
- **ProgressBar** - průběh operace nebo čekání.

**Listener** reaguje na událost, například kliknutí nebo změnu textu. **View Binding** vygeneruje typované reference k prvkům layoutu.

```kotlin
binding.saveButton.setOnClickListener {
    val title = binding.titleInput.text.toString()
    viewModel.save(title)
}
```

Listener přečte vstup a předá požadavek logice aplikace. Ukládání do databáze nemá celé probíhat přímo v obsluze tlačítka.

## Main thread

**Hlavní vlákno obsluhuje události a UI.** Dlouhá operace na něm zablokuje dotyky a kreslení.

- Blokující síť, disk a dlouhé výpočty přesunu mimo main thread.
- Výsledek zobrazím opět na hlavním vlákně.
- 60 Hz displej má přibližně 16,7 ms na snímek, 120 Hz asi 8,3 ms.
- Už kratší zdržení může způsobit trhání, i když ještě nevznikne ANR.

## Měření a vykreslení View

```text
Vytvoření / inflace → připojení k oknu
→ measure → layout → draw
```

- **Measure** - určení rozměrů.
- **Layout** - určení polohy prvků.
- **Draw** - vykreslení.
- **`requestLayout()`** - žádost o nové měření a rozmístění, například po změně rozměrů.
- **`invalidate()`** - žádost o překreslení, například po změně kreslené barvy.

Průchod se opakuje při změnách. Hned po inflaci nemusí mít View konečnou šířku a výšku; pro práci s rozměry můžu počkat přes `doOnLayout`.

## Callbacky View

- **`onFinishInflate`** - dokončení inflace z XML.
- **`onAttachedToWindow`** - připojení k oknu.
- **`onSizeChanged`** - změna velikosti.
- **`onDetachedFromWindow`** - odpojení; úklid práce vázané na View.

Život View se nemusí shodovat s životem Activity nebo Fragmentu. Staré View nesmím zbytečně držet v dlouhodobých objektech - vznikal by únik paměti.

## Stav obrazovky

UI by mělo jasně zobrazit: **načítání, data, prázdný výsledek, chybu**.

Příklad odeslání formuláře:

1. Uživatel klikne na Odeslat.
2. Ověřím vstup a spustím operaci.
3. Ukážu ProgressBar a vypnu opakované odeslání.
4. Po výsledku zobrazím úspěch nebo konkrétní chybu.

Pomáhá metoda `render(state)`, která nastaví všechny související prvky. Nezůstane tak například stará chyba při novém načítání.

## Přístupnost a ovládání

- Dotykový cíl běžně alespoň **48 × 48 dp**; samotná ikona může být menší.
- Významová ikona potřebuje textový popis pro TalkBack.
- Dekorativní obrázek může mít `contentDescription = null`.
- Layout musí zvládnout větší písmo a delší překlady.
- Po akci musí uživatel poznat, že aplikace reaguje.

## Otázky k procvičení

1. Co se děje ve fázích measure, layout a draw a kdy použiješ requestLayout nebo invalidate?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Measure určí rozměry, layout polohu a draw prvky vykreslí. <code>requestLayout()</code> použiju, pokud je potřeba nové měření a rozmístění, například po změně rozměrů. <code>invalidate()</code> žádá překreslení, například při změně kreslené barvy.</p>
   </details>

2. Proč dlouhé čtení souboru v listeneru tlačítka zamrazí obrazovku a kam tuto práci přesuneš?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Listener běžně běží na hlavním vlákně, které současně obsluhuje dotyky a kreslení. Blokující čtení ho obsadí. Čtení přesunu například na <code>Dispatchers.IO</code>; UI potom aktualizuju na hlavním vlákně.</p>
   </details>

## Zdroje

Hlavní zdroje: PDF 4, str. 4–23; PDF 5, str. 4–9, 37–41.

[↑ Na začátek](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md#05-ui-principy-v%C3%BDvoje-z%C3%A1kladn%C3%AD-komponenty-a-jejich-%C5%BEivotn%C3%AD-cyklus)

[← 04 - Resources a displeje](04%20-%20Resources%20a%20displeje.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [06 - Layouty →](06%20-%20Layouty.md)
