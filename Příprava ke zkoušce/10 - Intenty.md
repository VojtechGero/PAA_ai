# 10. Intenty, typy, použití s komponentami aplikace

[← 09 - SAA a Jetpack Compose](09%20-%20SAA%20a%20Jetpack%20Compose.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [11 - Persistence a SharedPreferences →](11%20-%20Persistence%20a%20SharedPreferences.md)

**Intent** je zpráva popisující požadovanou akci. Systém podle ní například otevře Activity, předá požadavek službě nebo rozešle broadcast. Intent sám není komponenta ani běžící úloha.

## Obsah

- [Explicitní a implicitní Intent](10%20-%20Intenty.md#explicitn%C3%AD-a-implicitn%C3%AD-intent)
- [Co Intent obsahuje](10%20-%20Intenty.md#co-intent-obsahuje)
- [Použití podle komponenty](10%20-%20Intenty.md#pou%C5%BEit%C3%AD-podle-komponenty)
- [Získání výsledku není běžný návrat z funkce](10%20-%20Intenty.md#z%C3%ADsk%C3%A1n%C3%AD-v%C3%BDsledku-nen%C3%AD-b%C4%9B%C5%BEn%C3%BD-n%C3%A1vrat-z-funkce)
- [Akce, URI a extras mají různé role](10%20-%20Intenty.md#akce-uri-a-extras-maj%C3%AD-r%C5%AFzn%C3%A9-role)
- [Otázky k procvičení](10%20-%20Intenty.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](10%20-%20Intenty.md#zdroje)

## Explicitní a implicitní Intent

**Explicitní** Intent jmenuje konkrétní komponentu. Hodí se pro vlastní obrazovky nebo službu, u které přesně víme, kdo má požadavek obsloužit.

```kotlin
val intent = Intent(this, DetailActivity::class.java)
intent.putExtra("noteId", 7L)
startActivity(intent)
```

**Implicitní** Intent popisuje akci a případná data. Systém hledá vhodnou Activity podle intent filtrů; může nabídnout výběr aplikace.

```kotlin
val intent = Intent(Intent.ACTION_VIEW, Uri.parse("https://example.com"))
startActivity(intent)
```

U implicitního otevření je potřeba počítat s tím, že vhodný příjemce nemusí existovat, a ošetřit `ActivityNotFoundException`.

## Co Intent obsahuje

**Action** určuje operaci, **data URI** cíl, **MIME typ** druh obsahu a **categories** doplňující podmínky. **Extras** přenášejí malé hodnoty klíč–hodnota. **Flags** ovlivňují například navigaci nebo dočasné oprávnění k URI. Velké obrázky a celé databáze do extras nepatří; obvykle stačí ID nebo URI.

## Použití podle komponenty

| Volání | Význam |
| --- | --- |
| `startActivity(intent)` | Otevření Activity. |
| `startService(intent)` | Start služby tam, kde to pravidla systému dovolují. |
| `bindService(intent, ...)` | Navázání spojení se službou. |
| `sendBroadcast(intent)` | Oznámení události receiverům. |

Pro služby se používá explicitní určení příjemce. **ContentProvider** se oslovuje přes `ContentResolver` a `content://` URI, nikoli spuštěním přes Intent.

Výsledky z aktivit se zpracovávají přes **Activity Result API**. Cílová Activity může vrátit data přes `setResult` a ukončit se pomocí `finish`. Předání Intentu jiné aplikaci vyžaduje posoudit, která data jí zpřístupňujeme.

## Získání výsledku není běžný návrat z funkce

Po `startActivity` se nečeká na zavření nové obrazovky jako na návratovou hodnotu obyčejné metody. Volající si předem zaregistruje **ActivityResultLauncher** s kontraktem a callbackem. Potom launcher spustí; výsledek zpracuje, až ho systém doručí.

Kontrakt určuje vstup i podobu výsledku. `StartActivityForResult` poskytne result code a případná data, zatímco hotový kontrakt pro výběr dokumentu může vrátit rovnou URI. Vlastní cílová Activity typicky zavolá `setResult(Activity.RESULT_OK, data)` a `finish()`. Je potřeba počítat také se zrušením a chybějícími daty.

U předávaných extras se musí obě strany shodnout na klíči **i typu**. Název klíče je vhodné mít v konstantě a po obnově číst ID z Intentu, ne z odkazu na původní objekt. U implicitního Intentu se porovnává popis akce, kategorií a dat s filtrem příjemce; extras samy nevybírají aplikaci, která zprávu dostane.

## Akce, URI a extras mají různé role

Při otevření mapy je action požadavek na zobrazení, datové URI určuje cíl a příjemce vybírá systém podle svého filtru. U vlastní DetailActivity můžeme místo toho explicitně určit komponentu a předat ID v extras. V prvním případě rozhoduje dohoda o obecné akci, v druhém dohoda mezi konkrétními částmi naší aplikace.

Extras nejsou náhradou datového URI při porovnávání intent filtrů. Aplikace se nestane příjemcem libovolného Intentu jen proto, že umí číst stejný klíč. Také filtr není kontrola oprávnění: explicitní oslovení exportované komponenty musí její implementace umět zpracovat bezpečně i s nečekanými daty.

**Flags** mohou ovlivnit task a back stack nebo udělit dočasný přístup k předávanému URI. Není vhodné je přidávat bez znalosti výsledného navigačního chování. Po otevření detailu z jiné aplikace nebo notifikace je potřeba vědět, kam se uživatel vrátí tlačítkem Zpět. Předávaná data současně validujeme: chybějící ID nemusí být nula platného záznamu a odmítnutý přístup k URI má být ošetřený stav.

## Otázky k procvičení

Jak otevřeš vlastní detail a jak požádáš libovolnou vhodnou aplikaci o otevření webu?

## Zdroje

Hlavní zdroj: PDF 3, str. 10–12, 24–28.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](10%20-%20Intenty.md#10-intenty-typy-pou%C5%BEit%C3%AD-s-komponentami-aplikace)

[← 09 - SAA a Jetpack Compose](09%20-%20SAA%20a%20Jetpack%20Compose.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [11 - Persistence a SharedPreferences →](11%20-%20Persistence%20a%20SharedPreferences.md)
