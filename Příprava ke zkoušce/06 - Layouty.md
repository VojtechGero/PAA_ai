# 06. UI layouty, vazba na resources, typy layoutů

[← 05 - Principy UI a životní cyklus View](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [07 - ListView Adapter a ViewHolder →](07%20-%20ListView%20Adapter%20a%20ViewHolder.md)

## Obsah

- [Layout](06%20-%20Layouty.md#layout)
- [Typy layoutů](06%20-%20Layouty.md#typy-layout%C5%AF)
- [Rozměry a odstupy](06%20-%20Layouty.md#rozm%C4%9Bry-a-odstupy)
- [Váhy a zarovnání](06%20-%20Layouty.md#v%C3%A1hy-a-zarovn%C3%A1n%C3%AD)
- [ConstraintLayout](06%20-%20Layouty.md#constraintlayout)
- [Resources a opakované části](06%20-%20Layouty.md#resources-a-opakovan%C3%A9-%C4%8D%C3%A1sti)
- [Otázky k procvičení](06%20-%20Layouty.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](06%20-%20Layouty.md#zdroje)

## Layout

**Určuje velikost a rozmístění prvků UI.** V klasickém Androidu je to obvykle ViewGroup, který měří a umísťuje své děti.

XML uložím do `res/layout/activity_main.xml`. Načtu ho přes `setContentView(R.layout.activity_main)` nebo View Binding. Inflací vznikne skutečný strom View.

## Typy layoutů

- **LinearLayout** - řada nebo sloupec, podle `orientation`. Váhy rozdělují volné místo.
- **FrameLayout** - prvky nad sebou. Vhodný pro překryv nebo jednoduchý kontejner.
- **RelativeLayout** - poloha vůči rodiči nebo jinému prvku.
- **ConstraintLayout** - poloha a rozměry podle vazeb mezi hranami prvků.
- **GridLayout** - mřížka buněk.
- **TableLayout** - řádky tabulky.

Příliš hluboké zanoření komplikuje strukturu a může zpomalit měření. ConstraintLayout umožňuje složitější rozmístění s menším počtem obalových kontejnerů.

## Rozměry a odstupy

- **`wrap_content`** - velikost potřebná pro obsah v mezích rodiče.
- **`match_parent`** - zabrat prostor podle rodiče.
- **`0dp` v ConstraintLayoutu** - obvykle rozměr podle constraints, tedy vyplnit prostor mezi vazbami.
- **`0dp` s váhou v LinearLayoutu** - rozdělit rozměr podle vah.
- **Padding** - mezera uvnitř prvku, mezi hranou a obsahem.
- **Margin** - mezera vně prvku.
- **`INVISIBLE`** - prvek není vidět, místo zůstává.
- **`GONE`** - prvek při běžném rozmisťování nezabírá místo.

Význam `0dp` tedy závisí na rodiči. Bez příslušných vazeb nebo vah nemusí být prvek vidět.

## Váhy a zarovnání

Příklad: tři tlačítka ve vodorovném LinearLayoutu, šířka `0dp`, váhy **1 : 2 : 1**. Místo určené k rozdělení dostanou v poměru **25 % : 50 % : 25 %**.

- V řádku váhou běžně řeším šířku, ve sloupci výšku.
- **`gravity`** - zarovnání obsahu uvnitř prvku nebo kontejneru.
- **`layout_gravity`** - umístění samotného dítěte u rodiče, který atribut podporuje.
- **Start/end** - respektují směr čtení; hodí se místo pevného left/right.

## ConstraintLayout

**Constraint = vazba**, například „horní hrana pole je pod spodní hranou nadpisu“.

- Je potřeba určit vodorovnou i svislou polohu.
- Šířka `0dp` mezi levou a pravou vazbou vyplní dostupnou šířku.
- Pevná šířka mezi protilehlými vazbami může být vycentrovaná.
- **Bias** - posun mezi protilehlými vazbami.
- **Guideline** - pomocná linie v dané vzdálenosti nebo procentech.
- **Barrier** - hranice podle rozměrů jiných prvků; například další pole umístím až za nejdelší popisek.
- **Chain** - propojená skupina prvků pro rozdělení místa.
- **Ratio** - poměr stran, například 16 : 9.

## Resources a opakované části

- Text přes `@string/...`, odstup přes `@dimen/...`.
- `layout-land` nebo `layout-sw600dp` může obsahovat jinou variantu stejného layoutu.
- **`<include>`** - vložení opakované části XML.
- **`<merge>`** - odstranění zbytečného obalového kontejneru při vložení.
- **ViewStub** - část UI se vytvoří až při potřebě.

**ScrollView** má jedno přímé obsahové dítě; tím může být layout celého formuláře. Velký seznam položek řeším komponentou s recyklací.

Při ladění používám Layout Inspector: ukáže skutečný strom a rozměry za běhu. Náhled v editoru nemusí odhalit problém s dlouhým textem nebo větším písmem.

## Otázky k procvičení

1. Co znamená 0dp v ConstraintLayoutu a co v LinearLayoutu s váhou?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>V ConstraintLayoutu <code>0dp</code> obvykle znamená rozměr podle constraints, například vyplnění šířky mezi bočními vazbami. V LinearLayoutu s váhou umožní rozdělit příslušný rozměr podle vah. Bez odpovídajících vazeb nebo vah nemusí být prvek viditelný.</p>
   </details>

2. Jak se liší padding a margin a jak rozdělíš šířku tří tlačítek v poměru 1 : 2 : 1?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Padding je odstup obsahu uvnitř prvku, margin mezera vně prvku. Ve vodorovném LinearLayoutu nastavím tlačítkům šířku <code>0dp</code> a váhy 1, 2 a 1. Místo určené k rozdělení tak dostanou v poměru 25 %, 50 % a 25 %.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 4, str. 25–35.

[↑ Na začátek](06%20-%20Layouty.md#06-ui-layouty-vazba-na-resources-typy-layout%C5%AF)

[← 05 - Principy UI a životní cyklus View](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [07 - ListView Adapter a ViewHolder →](07%20-%20ListView%20Adapter%20a%20ViewHolder.md)
