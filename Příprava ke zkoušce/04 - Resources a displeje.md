# 04. Android resources, modifikátory, jednotky a displeje

[← 03 - Activity a životní cyklus](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [05 - Principy UI a životní cyklus View →](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md)

## Obsah

- [Resources](04%20-%20Resources%20a%20displeje.md#resources)
- [Složka res](04%20-%20Resources%20a%20displeje.md#slo%C5%BEka-res)
- [Odkazy na resources](04%20-%20Resources%20a%20displeje.md#odkazy-na-resources)
- [Modifikátory / kvalifikátory](04%20-%20Resources%20a%20displeje.md#modifik%C3%A1tory--kvalifik%C3%A1tory)
- [Rozlišení, hustota, jednotky](04%20-%20Resources%20a%20displeje.md#rozli%C5%A1en%C3%AD-hustota-jednotky)
- [Styl, téma a grafika](04%20-%20Resources%20a%20displeje.md#styl-t%C3%A9ma-a-grafika)
- [Příklad lokalizace](04%20-%20Resources%20a%20displeje.md#p%C5%99%C3%ADklad-lokalizace)
- [Otázky k procvičení](04%20-%20Resources%20a%20displeje.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](04%20-%20Resources%20a%20displeje.md#zdroje)

## Resources

**Prostředky aplikace uložené odděleně od programového kódu.** Texty, obrázky, layouty, barvy, rozměry, styly.

Výhody: hodnotu upravím na jednom místě, můžu ji opakovaně použít a připravit různé varianty pro jazyky nebo displeje.

## Složka res

- **`layout`** - XML rozvržení UI.
- **`drawable`** - obrázky, vektory, tvary a další kreslitelné prostředky.
- **`mipmap`** - hlavně ikony pro launcher.
- **`values`** - pojmenované hodnoty: řetězce, barvy, rozměry, styly, čísla, pole.
- **`menu`** - nabídky.
- **`xml`** - XML konfigurace.
- **`raw`** - soubory v původním formátu.

U položek ve `values` určuje identifikátor typ a `name`, ne název souboru. Řetězec tedy můžu mít v různě pojmenovaném XML, ale odkazovat na něj stále jako `R.string.save`.

## Odkazy na resources

- Kotlin: **`R.string.save`** - číselné ID prostředku.
- Kotlin: **`getString(R.string.save)`** - vlastní text.
- XML: **`@string/save`** - odkaz na řetězec.
- XML: **`@dimen/screen_padding`** - odkaz na rozměr.
- XML: **`@+id/title`** - vytvoření ID prvku.

Podobně `R.dimen.spacing` je ID, ale `getDimension(...)` vrátí rozměr přepočtený do pixelů.

## Modifikátory / kvalifikátory

**Přípona názvu složky určuje, pro jakou konfiguraci je varianta určená.** Kód používá stále stejné ID, vhodnou hodnotu vybere Android.

- `values-cs` - české texty.
- `layout-land` - layout pro orientaci na šířku.
- `layout-sw600dp` - nejmenší šířka alespoň 600 dp.
- `values-night` - tmavý režim.
- `drawable-hdpi` - obrázky pro danou hustotu.

**Výchozí varianta** ve složce bez kvalifikátoru slouží jako náhrada. Je důležitá pro zařízení, pro které nemám speciální variantu. Výběr se řídí pravidly Androidu, nikoli pořadím složek.

## Rozlišení, hustota, jednotky

- **Rozlišení** - počet pixelů, například šířka × výška.
- **Hustota (dpi)** - počet pixelů na palec. Vyšší hustota = více pixelů na stejně velké ploše.
- **px** - fyzické pixely displeje.
- **dp** - jednotka pro velikosti UI; přepočítává se podle hustoty.
- **sp** - jednotka pro text; zohledňuje také nastavení velikosti písma.

```text
px = dp × dpi / 160
48 dp na 320 dpi → 96 px
```

Pevných 48 px bude na jemném displeji fyzicky menší než na hrubém. Proto rozměry tlačítek zadávám v dp a text v sp.

Hustota a velikost okna jsou různé věci. Malý telefon s jemným displejem nepotřebuje automaticky tabletový layout. Připravuju zvlášť vhodné obrázky a vhodné rozmístění prvků.

## Styl, téma a grafika

- **Styl** - společná sada atributů prvku, například text a barva tlačítka.
- **Téma** - společný vzhled a výchozí atributy aplikace nebo obrazovky.
- **Bitmapa** - fotografie nebo rastrový obrázek; můžu dodat různé hustotní varianty.
- **VectorDrawable** - vektorový popis vhodný pro jednoduché ikony. Nepodporuje libovolné SVG.

## Příklad lokalizace

V `values/strings.xml` je `save = Save`, ve `values-cs/strings.xml` je stejné `save = Uložit`. Tlačítko má `android:text="@string/save"`.

Android vybere jazyk. V Kotlinu nemusím psát podmínku pro češtinu. Pořád ale počítám s tím, že překlad může být delší a uživatel může zvětšit písmo.

## Otázky k procvičení

1. Proč se rozměry UI zadávají v dp a text v sp místo pevných pixelů?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p><code>dp</code> zohledňuje hustotu displeje, takže prvek má na různých zařízeních přibližně srovnatelnou fyzickou velikost. <code>sp</code> u textu navíc respektuje uživatelovo nastavení velikosti písma. Pevný počet pixelů by na jemnějším displeji vytvořil menší prvek.</p>
   </details>

2. Jak Android vybere český text nebo layout na šířku, když kód používá stále stejné ID prostředku?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Varianty mají stejné ID, ale jsou ve složkách s kvalifikátory, například <code>values-cs</code> nebo <code>layout-land</code>. Android podle aktuální konfigurace vybere vhodnou variantu. Základní složka bez kvalifikátoru poskytuje výchozí hodnotu pro ostatní konfigurace.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 3, str. 58–74. Doplňující upřesnění: [přepočet hustoty displeje](https://developer.android.com/training/multiscreen/screendensities).

[↑ Na začátek](04%20-%20Resources%20a%20displeje.md#04-android-resources-modifik%C3%A1tory-jednotky-a-displeje)

[← 03 - Activity a životní cyklus](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [05 - Principy UI a životní cyklus View →](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md)
