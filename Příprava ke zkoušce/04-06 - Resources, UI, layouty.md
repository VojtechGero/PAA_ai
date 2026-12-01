# Otázky 4–6

[← Otázky 1–3](01-03%20-%20Android%2C%20komponenty%2C%20Activity.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 7–9 →](07-09%20-%20ListView%2C%20fragmenty%2C%20SAA%20a%20Compose.md)

Každá otázka má vlastní výklad. Čísla odpovídají pořadí ve zkouškovém zadání. Ukázky jsou zkrácené a vynechávají importy nebo okolní projekt.

- [4. Android resources, modifikátory, jednotky a displeje](04-06%20-%20Resources%2C%20UI%2C%20layouty.md#ot%C3%A1zka-04-android-resources-modifik%C3%A1tory-jednotky-a-displeje)
- [5. UI, principy vývoje, základní komponenty a jejich životní cyklus](04-06%20-%20Resources%2C%20UI%2C%20layouty.md#ot%C3%A1zka-05-ui-principy-v%C3%BDvoje-z%C3%A1kladn%C3%AD-komponenty-a-jejich-%C5%BEivotn%C3%AD-cyklus)
- [6. UI layouty, vazba na resources, typy layoutů](04-06%20-%20Resources%2C%20UI%2C%20layouty.md#ot%C3%A1zka-06-ui-layouty-vazba-na-resources-typy-layout%C5%AF)

---

## Otázka 04: Android resources, modifikátory, jednotky a displeje

**Resources** jsou prostředky aplikace oddělené od programového kódu. Patří sem texty, obrázky, rozvržení nebo styly. Oddělení umožňuje měnit jazyk a vzhled bez přepisování logiky a vybrat vhodnou variantu pro konkrétní zařízení.

### Co je v adresáři res

| Adresář | Obsah |
| --- | --- |
| `layout` | XML rozvržení klasického UI. |
| `drawable` | Obrázky, vektorová grafika, tvary a další kreslitelné prostředky. |
| `mipmap` | Především ikony aplikace pro launcher. |
| `values` | Řetězce, barvy, rozměry, styly a další pojmenované hodnoty. |
| `menu` | Definice nabídek. |
| `xml`, `raw` | Konfigurace v XML a soubory v původním formátu. |

V kódu používáme například `R.string.app_name`, v XML `@string/app_name`. **`R.string.app_name` je identifikátor**, vlastní text získáme přes `getString(...)`. Zápis `@+id/title` definuje ID prvku.

### Modifikátory neboli kvalifikátory

Android vybírá varianty podle konfigurace. `values-cs` obsahuje české texty, `layout-land` rozvržení pro orientaci na šířku, `layout-sw600dp` pro nejmenší šířku alespoň 600 dp, `values-night` pro tmavý režim a `drawable-hdpi` pro určitou hustotu displeje. Výchozí zdroje poskytují náhradní variantu, když žádná specializovaná nevyhovuje.

### Rozlišení, hustota a jednotky

**Rozlišení** udává počet pixelů, **hustota** počet pixelů na palec. Stejný počet pixelů proto nemusí znamenat stejně velký prvek. Pro rozměry používáme **dp**, pro velikost textu **sp**, které zohledňuje uživatelské nastavení písma.

```text
px = dp × dpi / 160
48 dp při hustotě 320 dpi odpovídá 96 px.
```

Pevné `px` pro běžné rozměry UI vedou k různě velkým ovládacím prvkům na různých telefonech. **Styl** sdružuje atributy prvku; **téma** určuje společný vzhled a výchozí atributy aplikace či obrazovky.

**Zkus si odpovědět:** Proč nestačí připravit jeden layout v pixelech pro všechna zařízení?

*Podklady: PDF 3, str. 58–74; vzorec hustoty podle [dokumentace displejů](https://developer.android.com/training/multiscreen/screendensities).*

[↑ Obsah tohoto souboru](04-06%20-%20Resources%2C%20UI%2C%20layouty.md#ot%C3%A1zky-46)

---

## Otázka 05: UI, principy vývoje, základní komponenty a jejich životní cyklus

Klasické Android UI tvoří strom objektů. **View** je jednotlivý prvek, například tlačítko nebo text. **ViewGroup** je kontejner, který obsahuje a rozmísťuje další prvky. UI lze popsat v XML a při běhu ho **inflací** převést na objekty.

### Základní prvky a obsluha událostí

`TextView` zobrazuje text, `EditText` přijímá vstup, `Button` spouští akci, `ImageView` zobrazuje obrázek. `CheckBox` a `Switch` reprezentují volbu, `ProgressBar` průběh nebo čekání. Změny sledujeme přes listenery.

```kotlin
binding.saveButton.setOnClickListener {
    val title = binding.titleInput.text.toString()
    viewModel.save(title)
}
```

**View Binding** generuje typované reference k prvkům konkrétního layoutu. Logika ukládání a načítání má být oddělená od samotného zobrazování; UI předává událost a zobrazuje stav. Uživatel má poznat načítání, prázdná data i chybu.

### Hlavní vlákno

Události a změny View patří na **main thread**. Dlouhé výpočty a blokující I/O na něm brání zpracování dotyků a kreslení. Výsledek práce mimo UI vlákno se musí vrátit do kontextu, ve kterém lze UI bezpečně změnit.

### Život View a vykreslení

```text
Vytvoření / inflace → připojení k oknu
→ measure → layout → draw
→ případná další překreslení → odpojení
```

**Measure** stanoví potřebné rozměry, **layout** polohu prvků a **draw** je vykreslí. `requestLayout()` žádá nové měření a rozmístění, `invalidate()` nové vykreslení. Nejde o jednorázový postup: změna dat, velikosti nebo vzhledu může vyvolat další průchod.

Hned po inflaci nemusí mít View finální šířku a výšku. Připojení či odpojení od okna má callbacky `onAttachedToWindow` a `onDetachedFromWindow`. Život konkrétního View je potřeba odlišovat od života Activity nebo Fragmentu, který ho hostuje; držením starého View lze způsobit únik paměti.

**Zkus si odpovědět:** Jaký je rozdíl mezi změnou, která vyžaduje `invalidate`, a změnou, která vyžaduje `requestLayout`?

*Podklady: PDF 4, str. 4–35; PDF 5, str. 12–41.*

[↑ Obsah tohoto souboru](04-06%20-%20Resources%2C%20UI%2C%20layouty.md#ot%C3%A1zky-46)

---

## Otázka 06: UI layouty, vazba na resources, typy layoutů

**Layout** určuje rozmístění UI. V klasickém Androidu je to obvykle `ViewGroup`, který měří a umísťuje své děti. XML popis uložíme do `res/layout`, například `activity_main.xml`, a načteme přes `setContentView(R.layout.activity_main)` nebo View Binding.

### Základní typy

| Layout | Jak rozmísťuje děti |
| --- | --- |
| `LinearLayout` | Jedna řada nebo jeden sloupec; `layout_weight` rozděluje dostupné místo. |
| `FrameLayout` | Prvky vrství nad sebe; hodí se jako jednoduchý kontejner. |
| `RelativeLayout` | Poloha podle rodiče nebo sourozenců. |
| `ConstraintLayout` | Vazby hran a os prvků vůči jiným prvkům nebo rodiči. |
| `GridLayout` | Mřížka buněk. |
| `TableLayout` | Tabulkové uspořádání pomocí řádků. |

Volba layoutu určuje také význam jeho `LayoutParams`. Například váhy `LinearLayout` a constraints `ConstraintLayout` představují různé mechanismy. Hluboké zanoření může prodražit měření a zhoršit přehlednost.

### Rozměry a odstupy

`wrap_content` znamená velikost potřebnou pro obsah v mezích rodiče. `match_parent` žádá prostor podle rodiče. Hodnota `0dp` má kontextový význam: v `ConstraintLayout` běžně znamená **match constraints**, v `LinearLayout` s váhou umožní rozdělení místa podle vah.

**Padding** je vnitřní odstup obsahu od hran prvku, **margin** vnější odstup mezi prvky. `INVISIBLE` skryje prvek a zachová jeho místo, `GONE` ho při běžném rozmisťování vyřadí.

```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">
    <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="@string/app_name" />
</LinearLayout>
```

### Vazba na resources

Texty a rozměry lze odkazovat přes `@string/...` a `@dimen/...`. Alternativní soubor stejného jména v `layout-land` nebo `layout-sw600dp` umožní jiné rozmístění při zachování stejného `R.layout`. Kód tak nemusí ručně rozpoznávat každý displej.

**Zkus si odpovědět:** Kdy použiješ `LinearLayout`, kdy `ConstraintLayout` a proč `0dp` nemusí znamenat neviditelný prvek?

*Podklady: PDF 4, str. 4–35; původní poznámky k layoutům.*

[↑ Obsah tohoto souboru](04-06%20-%20Resources%2C%20UI%2C%20layouty.md#ot%C3%A1zky-46)

---

[← Otázky 1–3](01-03%20-%20Android%2C%20komponenty%2C%20Activity.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 7–9 →](07-09%20-%20ListView%2C%20fragmenty%2C%20SAA%20a%20Compose.md)
