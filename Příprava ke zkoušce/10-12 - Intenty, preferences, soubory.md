# Otázky 10–12

[← Otázky 7–9](07-09%20-%20ListView%2C%20fragmenty%2C%20SAA%20a%20Compose.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 13–15 →](13-15%20-%20SQLite%2C%20Room%2C%20UriMatcher.md)

Každá otázka má vlastní výklad. Čísla odpovídají pořadí ve zkouškovém zadání. Ukázky jsou zkrácené a vynechávají importy nebo okolní projekt.

- [10. Intenty, typy, použití s komponentami aplikace](10-12%20-%20Intenty%2C%20preferences%2C%20soubory.md#ot%C3%A1zka-10-intenty-typy-pou%C5%BEit%C3%AD-s-komponentami-aplikace)
- [11. Persistentní ukládání dat, obecný přehled, SharedPreferences](10-12%20-%20Intenty%2C%20preferences%2C%20soubory.md#ot%C3%A1zka-11-persistentn%C3%AD-ukl%C3%A1d%C3%A1n%C3%AD-dat-obecn%C3%BD-p%C5%99ehled-sharedpreferences)
- [12. Persistentní ukládání dat, práce se soubory, typy úložišť](10-12%20-%20Intenty%2C%20preferences%2C%20soubory.md#ot%C3%A1zka-12-persistentn%C3%AD-ukl%C3%A1d%C3%A1n%C3%AD-dat-pr%C3%A1ce-se-soubory-typy-%C3%BAlo%C5%BEi%C5%A1%C5%A5)

---

## Otázka 10: Intenty, typy, použití s komponentami aplikace

**Intent** je zpráva popisující požadovanou akci. Systém podle ní například otevře Activity, předá požadavek službě nebo rozešle broadcast. Intent sám není komponenta ani běžící úloha.

### Explicitní a implicitní Intent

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

### Co Intent obsahuje

**Action** určuje operaci, **data URI** cíl, **MIME typ** druh obsahu a **categories** doplňující podmínky. **Extras** přenášejí malé hodnoty klíč–hodnota. **Flags** ovlivňují například navigaci nebo dočasné oprávnění k URI. Velké obrázky a celé databáze do extras nepatří; obvykle stačí ID nebo URI.

### Použití podle komponenty

| Volání | Význam |
| --- | --- |
| `startActivity(intent)` | Otevření Activity. |
| `startService(intent)` | Start služby tam, kde to pravidla systému dovolují. |
| `bindService(intent, ...)` | Navázání spojení se službou. |
| `sendBroadcast(intent)` | Oznámení události receiverům. |

Pro služby se používá explicitní určení příjemce. **ContentProvider** se oslovuje přes `ContentResolver` a `content://` URI, nikoli spuštěním přes Intent.

Výsledky z aktivit se zpracovávají přes **Activity Result API**. Cílová Activity může vrátit data přes `setResult` a ukončit se pomocí `finish`. Předání Intentu jiné aplikaci vyžaduje posoudit, která data jí zpřístupňujeme.

### Získání výsledku není běžný návrat z funkce

Po `startActivity` se nečeká na zavření nové obrazovky jako na návratovou hodnotu obyčejné metody. Volající si předem zaregistruje **ActivityResultLauncher** s kontraktem a callbackem. Potom launcher spustí; výsledek zpracuje, až ho systém doručí.

Kontrakt určuje vstup i podobu výsledku. `StartActivityForResult` poskytne result code a případná data, zatímco hotový kontrakt pro výběr dokumentu může vrátit rovnou URI. Vlastní cílová Activity typicky zavolá `setResult(Activity.RESULT_OK, data)` a `finish()`. Je potřeba počítat také se zrušením a chybějícími daty.

U předávaných extras se musí obě strany shodnout na klíči **i typu**. Název klíče je vhodné mít v konstantě a po obnově číst ID z Intentu, ne z odkazu na původní objekt. U implicitního Intentu se porovnává popis akce, kategorií a dat s filtrem příjemce; extras samy nevybírají aplikaci, která zprávu dostane.

**Zkus si odpovědět:** Jak otevřeš vlastní detail a jak požádáš libovolnou vhodnou aplikaci o otevření webu?

*Hlavní zdroj: PDF 3, str. 10–12, 24–28.*

[↑ Obsah tohoto souboru](10-12%20-%20Intenty%2C%20preferences%2C%20soubory.md#ot%C3%A1zky-1012)

---

## Otázka 11: Persistentní ukládání dat, obecný přehled, SharedPreferences

**Persistence** uchovává data mimo paměť běžícího procesu, aby přežila jeho ukončení. Hodnota v Activity nebo ViewModelu je pouze stav v paměti. Druh úložiště vybíráme podle velikosti, struktury a životnosti dat.

### Co kam patří

| Data | Typické úložiště |
| --- | --- |
| Drobné nastavení, například tmavý režim | SharedPreferences nebo DataStore. |
| Dokument, fotografie, větší binární obsah | Soubor. |
| Strukturované záznamy, vztahy a dotazy | SQLite, obvykle přes Room. |
| Data společná pro více zařízení | Server; případně lokální databáze se synchronizací. |

Cache obsahuje obnovitelná data, proto se nesmí stát jediným úložištěm důležitých informací. Zápis na disk nebo do databáze nesmí dlouho blokovat hlavní vlákno.

### SharedPreferences

SharedPreferences jsou úložiště **klíč–hodnota** pro malé množství jednoduchých dat. Podporují například řetězce, boolean, celá čísla a množinu řetězců. Čtení používá výchozí hodnotu pro dosud neexistující klíč.

```kotlin
val prefs = context.getSharedPreferences("settings", Context.MODE_PRIVATE)
prefs.edit().putBoolean("darkMode", true).apply()
val darkMode = prefs.getBoolean("darkMode", false)
```

Změny se připravují přes `Editor`. `put...` nastaví hodnotu, `remove` odstraní klíč a `clear` vymaže obsah.

**`apply()`** promítne změnu do paměti ihned a zápis na disk provede asynchronně. Nevrací informaci o úspěchu zápisu. **`commit()`** zapisuje synchronně a vrací `Boolean`, takže může blokovat volající vlákno.

### Omezení a DataStore

SharedPreferences se nehodí pro velké seznamy a relační dotazy. `MODE_PRIVATE` omezuje přístup jiných aplikací, samo však neznamená šifrování citlivých údajů.

**DataStore** nabízí asynchronní čtení přes Flow a zápis přes suspend API s transakční aktualizací. Preferences DataStore používá klíče, typovaný DataStore celý datový objekt. Pro složitá data s částečnými aktualizacemi a vztahy je vhodnější databáze.

### Co se skutečně uloží a kdy

SharedPreferences jsou v prezentaci ukázané jako XML soubor a jeho paměťová kopie. Nejde o databázový řádek pro každý klíč: velké množství hodnot nebo velké serializované objekty zvětšuje náklady na načtení a zápis celého obsahu. I první synchronní čtení může čekat na disk.

`apply()` nemá návratovou hodnotu potvrzující zápis na úložiště. Více hodnot lze předat jedním Editorem, ale to ještě neřeší **souběžný cyklus přečti–uprav–zapiš**. Když dvě úlohy přečtou čítač 5 a obě uloží 6, jedna změna se ztratí. DataStore umožňuje takovou aktualizaci provést uvnitř transakčního `edit` nebo `updateData`.

Pro jeden soubor DataStore je potřeba správně sdílet jednu instanci v procesu. Při přechodu ze SharedPreferences lze použít migraci; po přenesení hodnot by obě úložiště neměla nezávisle spravovat totéž nastavení. Jinak například přepínač zapisuje do jednoho zdroje, zatímco jiná obrazovka stále čte starý.

**Zkus si odpovědět:** Co se liší mezi `apply` a `commit` a proč neukládat tabulku tisíců úkolů do preferences?

*Hlavní zdroj: PDF 6, str. 4–23.*

[↑ Obsah tohoto souboru](10-12%20-%20Intenty%2C%20preferences%2C%20soubory.md#ot%C3%A1zky-1012)

---

## Otázka 12: Persistentní ukládání dat, práce se soubory, typy úložišť

Soubor je vhodný pro dokument, obrázek, export nebo větší blok dat. V Androidu rozlišujeme **soubory soukromé pro aplikaci** a **sdílený obsah**, se kterým pracuje uživatel i jiné aplikace. Druh umístění určuje přístupová práva a životnost.

### Umístění a přístup

| Umístění nebo API | Použití a vlastnosti |
| --- | --- |
| `filesDir` | Interní soukromé soubory aplikace; bez obecného storage oprávnění. |
| `cacheDir` | Interní dočasná data; systém je může odstranit. |
| `getExternalFilesDir(...)` | Soubory aplikace na externím svazku, který nemusí být vždy dostupný. |
| `externalCacheDir` | Dočasná data aplikace na externím svazku. |
| **MediaStore** | Sdílená média, například fotografie a video. |
| **Storage Access Framework (SAF)** | Otevření nebo vytvoření dokumentu přes systémový výběr uživatele. |

**Externí úložiště nemusí být fyzická SD karta.** App-specific soubory se při odinstalaci běžně odstraní; sdílené dokumenty a média mohou zůstat. Cesty získáváme přes API, neskládáme natvrdo adresáře pro konkrétní telefon.

### Čtení a zápis

```kotlin
withContext(Dispatchers.IO) {
    context.openFileOutput("note.txt", Context.MODE_PRIVATE)
        .bufferedWriter().use { writer -> writer.write("Moje poznámka") }
    val text = context.openFileInput("note.txt")
        .bufferedReader().use { reader -> reader.readText() }
}
```

Ukázka pracuje s interním souborem; `use` uzavře stream i při výjimce. Je potřeba ošetřit chybějící soubor, nedostatek místa nebo nedostupný svazek. Souborové I/O přesouváme mimo hlavní vlákno.

### Sdílení souborů

**Scoped storage** omezuje volný přístup k souborům mimo vlastní prostor aplikace. Pro dokument vybraný přes SAF používáme vrácené URI a `ContentResolver.openInputStream` nebo `openOutputStream`; URI nemusí být běžná souborová cesta.

Vlastní soubor jiné aplikaci zpřístupníme přes **FileProvider**, `content://` URI a dočasné oprávnění. Samotné sdělení soukromé cesty příjemci přístup neudělí. U cache musí aplikace vždy počítat s tím, že obsah bude potřeba vytvořit znovu.

### Bezpečný zápis a uživatelem vybraný dokument

Při přímém přepsání důležitého souboru může chyba uprostřed zápisu zanechat neúplný obsah. Běžný postup proto připraví nová data do dočasného souboru a teprve po úspěšném zápisu je nahradí, případně využije **AtomicFile**. Je nutné kontrolovat chyby dokončení; pouhé zavolání přejmenování bez ověření výsledku není potvrzením úspěchu.

**SAF** poskytuje kontrakty například `CreateDocument`, `OpenDocument` a `OpenDocumentTree`. Uživatel zvolí dokument nebo adresář a aplikace dostane URI s odpovídajícím přístupem. Obsah může poskytovat i cloudová služba, proto ho nelze vždy obsloužit přes `File(uri.path)`.

Potřebujeme-li dlouhodobý přístup k dokumentu z `OpenDocument`, můžeme za podporovaných podmínek převzít persistovatelné oprávnění přes `takePersistableUriPermission`. Pro výběr několika fotografií se hodí **Photo Picker**, který dává přístup k vybraným položkám a omezuje potřebu plošných oprávnění. Volba API tedy vychází i z toho, kdo má obsah vlastnit a spravovat.

**Zkus si odpovědět:** Kam uložíš vlastní konfiguraci, veřejnou fotografii a PDF, jehož umístění má vybrat uživatel?

*Hlavní zdroj: PDF 6, str. 26–38.*

[↑ Obsah tohoto souboru](10-12%20-%20Intenty%2C%20preferences%2C%20soubory.md#ot%C3%A1zky-1012)

---

[← Otázky 7–9](07-09%20-%20ListView%2C%20fragmenty%2C%20SAA%20a%20Compose.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 13–15 →](13-15%20-%20SQLite%2C%20Room%2C%20UriMatcher.md)
