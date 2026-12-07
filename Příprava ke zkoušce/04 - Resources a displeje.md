# 04. Android resources, modifikátory, jednotky a displeje

[← 03 - Activity a životní cyklus](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [05 - Principy UI a životní cyklus View →](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md)

**Resources** jsou prostředky aplikace oddělené od programového kódu. Patří sem texty, obrázky, rozvržení nebo styly. Oddělení umožňuje měnit jazyk a vzhled bez přepisování logiky a vybrat vhodnou variantu pro konkrétní zařízení.

## Obsah

- [Co je v adresáři res](04%20-%20Resources%20a%20displeje.md#co-je-v-adres%C3%A1%C5%99i-res)
- [Modifikátory neboli kvalifikátory](04%20-%20Resources%20a%20displeje.md#modifik%C3%A1tory-neboli-kvalifik%C3%A1tory)
- [Rozlišení, hustota a jednotky](04%20-%20Resources%20a%20displeje.md#rozli%C5%A1en%C3%AD-hustota-a-jednotky)
- [Jak resources vybírá systém](04%20-%20Resources%20a%20displeje.md#jak-resources-vyb%C3%ADr%C3%A1-syst%C3%A9m)
- [Příklad propojení textu, rozměru a varianty](04%20-%20Resources%20a%20displeje.md#p%C5%99%C3%ADklad-propojen%C3%AD-textu-rozm%C4%9Bru-a-varianty)
- [Otázky k procvičení](04%20-%20Resources%20a%20displeje.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](04%20-%20Resources%20a%20displeje.md#zdroje)

## Co je v adresáři res

| Adresář | Obsah |
| --- | --- |
| `layout` | XML rozvržení klasického UI. |
| `drawable` | Obrázky, vektorová grafika, tvary a další kreslitelné prostředky. |
| `mipmap` | Především ikony aplikace pro launcher. |
| `values` | Řetězce, barvy, rozměry, styly a další pojmenované hodnoty. |
| `menu` | Definice nabídek. |
| `xml`, `raw` | Konfigurace v XML a soubory v původním formátu. |

V kódu používáme například `R.string.app_name`, v XML `@string/app_name`. **`R.string.app_name` je identifikátor**, vlastní text získáme přes `getString(...)`. Zápis `@+id/title` definuje ID prvku.

## Modifikátory neboli kvalifikátory

Android vybírá varianty podle konfigurace. `values-cs` obsahuje české texty, `layout-land` rozvržení pro orientaci na šířku, `layout-sw600dp` pro nejmenší šířku alespoň 600 dp, `values-night` pro tmavý režim a `drawable-hdpi` pro určitou hustotu displeje. Výchozí zdroje poskytují náhradní variantu, když žádná specializovaná nevyhovuje.

## Rozlišení, hustota a jednotky

**Rozlišení** udává počet pixelů, **hustota** počet pixelů na palec. Stejný počet pixelů proto nemusí znamenat stejně velký prvek. Pro rozměry používáme **dp**, pro velikost textu **sp**, které zohledňuje uživatelské nastavení písma.

```text
px = dp × dpi / 160
48 dp při hustotě 320 dpi odpovídá 96 px.
```

Pevné `px` pro běžné rozměry UI vedou k různě velkým ovládacím prvkům na různých telefonech. **Styl** sdružuje atributy prvku; **téma** určuje společný vzhled a výchozí atributy aplikace či obrazovky.

## Jak resources vybírá systém

Varianty mají **stejný identifikátor**. `values/strings.xml` a `values-cs/strings.xml` mohou obě definovat `hello`; kód stále volá `getString(R.string.hello)` a jazyk vybírá Android. Podobně mohou existovat různá rozvržení `activity_main.xml`. Systém vyhodnocuje kvalifikátory podle daných pravidel, nikoli podle libovolného pořadí složek. Bez výchozí hodnoty může na nepokryté konfiguraci potřebný prostředek chybět.

V `values` mohou být také `bool`, `integer`, `string-array` nebo rozměry `dimen`. Název souboru je organizační; identifikátor určuje typ a atribut `name` dané položky. `R.dimen.spacing` je ID, zatímco `getDimension(...)` vrátí přepočtenou velikost v pixelech.

Pro fotografie se používají bitmapy a jejich hustotní varianty, pro jednoduché ikony se hodí **VectorDrawable**. Androidový vektor není libovolný SVG dokument. **Hustota a velikost okna jsou nezávislé**: velmi jemný malý telefon není automaticky tablet a samotné `drawable-xhdpi` neřeší uspořádání velké obrazovky.

## Příklad propojení textu, rozměru a varianty

V `res/values/strings.xml` můžeme definovat `<string name="save">Save</string>` a v `res/values-cs/strings.xml` stejnou položku s hodnotou `Uložit`. Tlačítko používá `android:text="@string/save"`; není potřeba podmínka v Kotlinu pro každý jazyk. Stejná logika funguje pro alternativní rozměry a barvy. Rozměr se definuje například jako `<dimen name="screen_padding">16dp</dimen>` a layout na něj odkáže přes `@dimen/screen_padding`.

Pro dva různé layouty stejné obrazovky je užitečné zachovat společná ID prvků, se kterými pracuje logika. Jinak může mít například telefon pole pro vyhledávání a tabletová varianta ho vůbec neobsahovat; kód i binding s tím musejí vědomě počítat.

Oddělení resources tedy řeší dvě různé věci: **znovupoužití hodnot** a **výběr správné varianty**. Jedna barva definovaná na jednom místě sjednotí vzhled; kvalifikátor `night` umožní pro stejný identifikátor jinou hodnotu. Pevná velikost v `dp` zároveň neřeší všechny dispozice: text může být delší v překladu a uživatel může zvětšit písmo.

## Otázky k procvičení

Proč nestačí připravit jeden layout v pixelech pro všechna zařízení?

## Zdroje

Hlavní zdroj: PDF 3, str. 58–74. Doplňující upřesnění: [přepočet hustoty displeje](https://developer.android.com/training/multiscreen/screendensities).

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](04%20-%20Resources%20a%20displeje.md#04-android-resources-modifik%C3%A1tory-jednotky-a-displeje)

[← 03 - Activity a životní cyklus](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [05 - Principy UI a životní cyklus View →](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md)
