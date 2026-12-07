# 06. UI layouty, vazba na resources, typy layoutů

[← 05 - Principy UI a životní cyklus View](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [07 - ListView Adapter a ViewHolder →](07%20-%20ListView%20Adapter%20a%20ViewHolder.md)

**Layout** určuje rozmístění UI. V klasickém Androidu je to obvykle `ViewGroup`, který měří a umísťuje své děti. XML popis uložíme do `res/layout`, například `activity_main.xml`, a načteme přes `setContentView(R.layout.activity_main)` nebo View Binding.

## Obsah

- [Základní typy](06%20-%20Layouty.md#z%C3%A1kladn%C3%AD-typy)
- [Rozměry a odstupy](06%20-%20Layouty.md#rozm%C4%9Bry-a-odstupy)
- [Vazba na resources](06%20-%20Layouty.md#vazba-na-resources)
- [Jak číst omezení v ConstraintLayoutu](06%20-%20Layouty.md#jak-%C4%8D%C3%ADst-omezen%C3%AD-v-constraintlayoutu)
- [Váhy, zarovnání a vztah k rodiči](06%20-%20Layouty.md#v%C3%A1hy-zarovn%C3%A1n%C3%AD-a-vztah-k-rodi%C4%8Di)
- [Otázky k procvičení](06%20-%20Layouty.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](06%20-%20Layouty.md#zdroje)

## Základní typy

| Layout | Jak rozmísťuje děti |
| --- | --- |
| `LinearLayout` | Jedna řada nebo jeden sloupec; `layout_weight` rozděluje dostupné místo. |
| `FrameLayout` | Prvky vrství nad sebe; hodí se jako jednoduchý kontejner. |
| `RelativeLayout` | Poloha podle rodiče nebo sourozenců. |
| `ConstraintLayout` | Vazby hran a os prvků vůči jiným prvkům nebo rodiči. |
| `GridLayout` | Mřížka buněk. |
| `TableLayout` | Tabulkové uspořádání pomocí řádků. |

Volba layoutu určuje také význam jeho `LayoutParams`. Například váhy `LinearLayout` a constraints `ConstraintLayout` představují různé mechanismy. Hluboké zanoření může prodražit měření a zhoršit přehlednost.

## Rozměry a odstupy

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

## Vazba na resources

Texty a rozměry lze odkazovat přes `@string/...` a `@dimen/...`. Alternativní soubor stejného jména v `layout-land` nebo `layout-sw600dp` umožní jiné rozmístění při zachování stejného `R.layout`. Kód tak nemusí ručně rozpoznávat každý displej.

## Jak číst omezení v ConstraintLayoutu

Prvek potřebuje vyřešenou vodorovnou i svislou polohu. Například horní hrana pole může navazovat na dolní hranu nadpisu a jeho levá i pravá hrana na rodiče. Šířka `0dp` pak dovolí vyplnit prostor mezi bočními omezeními. Při pevné šířce mohou dvě protilehlá omezení prvek centrovat; **bias** mění poměr jeho umístění.

**Guideline** je pomocná linie v pevné vzdálenosti nebo procentech. **Barrier** se posouvá podle rozměrů určených prvků, takže další obsah nepřekryje delší přeložený popisek. **Chain** rozděluje skupinu vzájemně propojených prvků a dimension ratio udržuje například poměr stran obrázku 16:9.

Pro opakované části XML slouží `<include>`, zatímco `<merge>` může odstranit zbytečný obalový kontejner. **ViewStub** odloží vytvoření části UI až na okamžik, kdy je potřebná. Dlouhý formulář lze umístit do ScrollView s jedním obsahovým dítětem; velký dynamický seznam patří do komponenty s recyklací.

## Váhy, zarovnání a vztah k rodiči

Ve vodorovném LinearLayoutu mohou mít tři tlačítka šířku `0dp` a váhy 1, 2 a 1. Dostupná šířka určená pro rozdělení se rozdělí v poměru **25 %, 50 % a 25 %**. Ve svislém layoutu ovlivňuje stejný princip výšku. Vztah k orientaci je důležitý: nestačí mechanicky zkopírovat `layout_width="0dp"` do svislého formuláře a čekat vyplnění výšky.

`gravity` určuje zarovnání obsahu v daném kontejneru či prvku, zatímco `layout_gravity` požaduje umístění samotného dítěte u rodiče, který tento atribut podporuje. Podobně margin patří k parametrům rozmístění dítěte, ale padding ovlivňuje jeho vnitřní obsah. Význam atributu tedy není nezávislý na typu rodiče.

Pro směrové vztahy jsou vhodné **start/end**, které respektují směr čtení, místo natvrdo zadaného left/right. Při ladění pomůže Layout Inspector: ukáže skutečný strom a rozměry za běhu. Náhled v editoru totiž může skrýt problém, který se projeví až s delším textem, jiným písmem nebo jinou velikostí okna.

## Otázky k procvičení

Kdy použiješ `LinearLayout`, kdy `ConstraintLayout` a proč `0dp` nemusí znamenat neviditelný prvek?

## Zdroje

Hlavní zdroj: PDF 4, str. 25–35.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](06%20-%20Layouty.md#06-ui-layouty-vazba-na-resources-typy-layout%C5%AF)

[← 05 - Principy UI a životní cyklus View](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [07 - ListView Adapter a ViewHolder →](07%20-%20ListView%20Adapter%20a%20ViewHolder.md)
