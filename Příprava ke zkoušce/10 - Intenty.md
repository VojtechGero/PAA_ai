# 10. Intenty, typy, použití s komponentami aplikace

[← 09 - SAA a Jetpack Compose](09%20-%20SAA%20a%20Jetpack%20Compose.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [11 - Persistence a SharedPreferences →](11%20-%20Persistence%20a%20SharedPreferences.md)

## Obsah

- [Intent](10%20-%20Intenty.md#intent)
- [Explicitní Intent](10%20-%20Intenty.md#explicitn%C3%AD-intent)
- [Implicitní Intent](10%20-%20Intenty.md#implicitn%C3%AD-intent)
- [Co Intent obsahuje](10%20-%20Intenty.md#co-intent-obsahuje)
- [Použití s komponentami](10%20-%20Intenty.md#pou%C5%BEit%C3%AD-s-komponentami)
- [Výsledek z Activity](10%20-%20Intenty.md#v%C3%BDsledek-z-activity)
- [Předávání dat jiné aplikaci](10%20-%20Intenty.md#p%C5%99ed%C3%A1v%C3%A1n%C3%AD-dat-jin%C3%A9-aplikaci)
- [Otázky k procvičení](10%20-%20Intenty.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](10%20-%20Intenty.md#zdroje)

## Intent

**Zpráva s požadavkem na akci.** Používá se pro otevření Activity, požadavek službě nebo rozeslání broadcastu.

Intent pouze popisuje požadavek. Konkrétní práci vykoná cílová komponenta.

## Explicitní Intent

**Přímo určuje cílovou komponentu.** Typicky vlastní Activity nebo Service.

```kotlin
val intent = Intent(this, DetailActivity::class.java)
intent.putExtra("noteId", 7L)
startActivity(intent)
```

Vím, že detail má obsloužit právě `DetailActivity`. ID poznámky předám jako extra; detail ho přečte a načte data.

## Implicitní Intent

**Popisuje akci a data, příjemce vybere systém podle intent filtrů.** Například zobrazení webu nebo sdílení obsahu.

```kotlin
val intent = Intent(Intent.ACTION_VIEW, Uri.parse("https://example.com"))
startActivity(intent)
```

- Více vhodných aplikací → systém může nabídnout výběr.
- Žádná vhodná aplikace → musím ošetřit `ActivityNotFoundException`.
- Služby se oslovují explicitně.

## Co Intent obsahuje

- **Action** - požadovaná operace, například `ACTION_VIEW`.
- **Data URI** - cíl, například adresa webu nebo `content://` dokumentu.
- **MIME typ** - druh dat, například obrázek nebo text.
- **Categories** - další podmínky pro výběr příjemce.
- **Extras** - malé hodnoty klíč–hodnota, například ID nebo text.
- **Flags** - například pravidla navigace nebo dočasné oprávnění k URI.
- **Component** - konkrétní příjemce explicitního Intentu.

**Extras nevybírají příjemce implicitního Intentu.** Obě strany se musí shodnout na klíči i datovém typu. Do extras nedávám velké obrázky ani celou databázi; předám ID nebo URI.

## Použití s komponentami

- **`startActivity(intent)`** - otevření Activity.
- **`startService(intent)`** - požadavek na start služby, pokud to systém dovolí.
- **`bindService(intent, ...)`** - připojení ke službě.
- **`sendBroadcast(intent)`** - oznámení události receiverům.
- **ContentProvider** - používá `ContentResolver` a `content://` URI; nespouští se přes Intent.

Výběr souboru může otevřít Activity přes Intent. Samotné čtení vybraného obsahu pak probíhá přes ContentResolver.

## Výsledek z Activity

Otevření Activity není běžné volání funkce s okamžitou návratovou hodnotou. Výsledek přijde později.

**Activity Result API:**

1. Zaregistruju launcher s kontraktem a callbackem.
2. Přes launcher spustím požadavek.
3. Uživatel dokončí nebo zruší činnost.
4. Callback zpracuje výsledek nebo zrušení.

Kontrakt určuje vstup a výstup. Kontrakt pro výběr dokumentu může vrátit URI. Vlastní cílová Activity vrací výsledek přes `setResult(...)` a skončí přes `finish()`.

## Předávání dat jiné aplikaci

U sdíleného souboru předám vhodné `content://` URI a potřebný dočasný přístup. Cizí aplikace nemá automatický přístup k našemu soukromému souboru.

Vstupní Intent od jiné aplikace musím kontrolovat - přítomnost extra sama nezaručuje správný typ, platné ID ani oprávnění provést akci. U navigačních flags také rozlišuju vytvoření nové Activity a návrat k už existující instanci.

## Otázky k procvičení

1. Kdy použiješ explicitní a kdy implicitní Intent a co když systém nenajde příjemce?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Explicitní Intent použiju, když znám konkrétní komponentu, například vlastní DetailActivity. Implicitní Intent popisuje akci a data a systém vybere příjemce podle filtrů, například pro otevření webu. Pokud vhodná Activity neexistuje, ošetřím <code>ActivityNotFoundException</code>.</p>
   </details>

2. Jak předáš ID do DetailActivity a jak získáš výsledek její činnosti přes Activity Result API?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>ID vložím přes <code>putExtra</code> a cílová Activity ho přečte pod stejným klíčem a typem. Pro výsledek si předem zaregistruju ActivityResultLauncher s kontraktem a callbackem a spustím ho. Cíl může vrátit data přes <code>setResult</code> a <code>finish</code>; callback ošetří i zrušení.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 3, str. 10–12, 24–28.

[↑ Na začátek](10%20-%20Intenty.md#10-intenty-typy-pou%C5%BEit%C3%AD-s-komponentami-aplikace)

[← 09 - SAA a Jetpack Compose](09%20-%20SAA%20a%20Jetpack%20Compose.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [11 - Persistence a SharedPreferences →](11%20-%20Persistence%20a%20SharedPreferences.md)
