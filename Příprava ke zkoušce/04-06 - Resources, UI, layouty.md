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

### Jak resources vybírá systém

Varianty mají **stejný identifikátor**. `values/strings.xml` a `values-cs/strings.xml` mohou obě definovat `hello`; kód stále volá `getString(R.string.hello)` a jazyk vybírá Android. Podobně mohou existovat různá rozvržení `activity_main.xml`. Systém vyhodnocuje kvalifikátory podle daných pravidel, nikoli podle libovolného pořadí složek. Bez výchozí hodnoty může na nepokryté konfiguraci potřebný prostředek chybět.

V `values` mohou být také `bool`, `integer`, `string-array` nebo rozměry `dimen`. Název souboru je organizační; identifikátor určuje typ a atribut `name` dané položky. `R.dimen.spacing` je ID, zatímco `getDimension(...)` vrátí přepočtenou velikost v pixelech.

Pro fotografie se používají bitmapy a jejich hustotní varianty, pro jednoduché ikony se hodí **VectorDrawable**. Androidový vektor není libovolný SVG dokument. **Hustota a velikost okna jsou nezávislé**: velmi jemný malý telefon není automaticky tablet a samotné `drawable-xhdpi` neřeší uspořádání velké obrazovky.

**Zkus si odpovědět:** Proč nestačí připravit jeden layout v pixelech pro všechna zařízení?

*Hlavní zdroj: PDF 3, str. 58–74. Doplňující upřesnění: [přepočet hustoty displeje](https://developer.android.com/training/multiscreen/screendensities).*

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

### Odezva a přístupnost jsou součástí návrhu

Na displeji s 60 Hz je na snímek přibližně **16,7 ms**, při 120 Hz asi **8,3 ms**. Do tohoto času se musí vejít související zpracování a vykreslení; i operace příliš krátká pro ANR už může způsobit viditelné trhání. Dlouhý listener proto nepředstavuje jen problém výpočtu, ale zdržuje další dotyky ve frontě hlavního vlákna.

Dotykový cíl má být dostatečně velký, běžně alespoň **48 × 48 dp**, i když samotná ikona je menší. Významová ikona potřebuje popisek pro TalkBack, dekorativní obrázek může mít `contentDescription = null`. Text musí zvládnout zvětšené písmo a UI má dávat odezvu na akci, například indikátorem načítání.

U vlastního View jsou užitečné callbacky `onFinishInflate` pro dokončení inflace, `onSizeChanged` pro reakci na novou velikost a `onDetachedFromWindow` pro úklid. Potřebujeme-li rozměry standardního prvku, počkáme například přes `doOnLayout`; jednorázová nula v `onCreate` nemusí znamenat chybný layout.

**Zkus si odpovědět:** Jaký je rozdíl mezi změnou, která vyžaduje `invalidate`, a změnou, která vyžaduje `requestLayout`?

*Hlavní zdroje: PDF 4, str. 4–23; PDF 5, str. 4–9, 37–41.*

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

### Jak číst omezení v ConstraintLayoutu

Prvek potřebuje vyřešenou vodorovnou i svislou polohu. Například horní hrana pole může navazovat na dolní hranu nadpisu a jeho levá i pravá hrana na rodiče. Šířka `0dp` pak dovolí vyplnit prostor mezi bočními omezeními. Při pevné šířce mohou dvě protilehlá omezení prvek centrovat; **bias** mění poměr jeho umístění.

**Guideline** je pomocná linie v pevné vzdálenosti nebo procentech. **Barrier** se posouvá podle rozměrů určených prvků, takže další obsah nepřekryje delší přeložený popisek. **Chain** rozděluje skupinu vzájemně propojených prvků a dimension ratio udržuje například poměr stran obrázku 16:9.

Pro opakované části XML slouží `<include>`, zatímco `<merge>` může odstranit zbytečný obalový kontejner. **ViewStub** odloží vytvoření části UI až na okamžik, kdy je potřebná. Dlouhý formulář lze umístit do ScrollView s jedním obsahovým dítětem; velký dynamický seznam patří do komponenty s recyklací.

**Zkus si odpovědět:** Kdy použiješ `LinearLayout`, kdy `ConstraintLayout` a proč `0dp` nemusí znamenat neviditelný prvek?

*Hlavní zdroj: PDF 4, str. 25–35.*

[↑ Obsah tohoto souboru](04-06%20-%20Resources%2C%20UI%2C%20layouty.md#ot%C3%A1zky-46)

---

[← Otázky 1–3](01-03%20-%20Android%2C%20komponenty%2C%20Activity.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 7–9 →](07-09%20-%20ListView%2C%20fragmenty%2C%20SAA%20a%20Compose.md)
