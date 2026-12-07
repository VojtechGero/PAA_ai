# 12. Persistentní ukládání dat, práce se soubory, typy úložišť

[← 11 - Persistence a SharedPreferences](11%20-%20Persistence%20a%20SharedPreferences.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [13 - SQLite →](13%20-%20SQLite.md)

Soubor je vhodný pro dokument, obrázek, export nebo větší blok dat. V Androidu rozlišujeme **soubory soukromé pro aplikaci** a **sdílený obsah**, se kterým pracuje uživatel i jiné aplikace. Druh umístění určuje přístupová práva a životnost.

## Obsah

- [Umístění a přístup](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md#um%C3%ADst%C4%9Bn%C3%AD-a-p%C5%99%C3%ADstup)
- [Čtení a zápis](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md#%C4%8Dten%C3%AD-a-z%C3%A1pis)
- [Sdílení souborů](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md#sd%C3%ADlen%C3%AD-soubor%C5%AF)
- [Bezpečný zápis a uživatelem vybraný dokument](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md#bezpe%C4%8Dn%C3%BD-z%C3%A1pis-a-u%C5%BEivatelem-vybran%C3%BD-dokument)
- [Rozhodování podle vlastníka a životnosti souboru](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md#rozhodov%C3%A1n%C3%AD-podle-vlastn%C3%ADka-a-%C5%BEivotnosti-souboru)
- [Otázky k procvičení](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md#zdroje)

## Umístění a přístup

| Umístění nebo API | Použití a vlastnosti |
| --- | --- |
| `filesDir` | Interní soukromé soubory aplikace; bez obecného storage oprávnění. |
| `cacheDir` | Interní dočasná data; systém je může odstranit. |
| `getExternalFilesDir(...)` | Soubory aplikace na externím svazku, který nemusí být vždy dostupný. |
| `externalCacheDir` | Dočasná data aplikace na externím svazku. |
| **MediaStore** | Sdílená média, například fotografie a video. |
| **Storage Access Framework (SAF)** | Otevření nebo vytvoření dokumentu přes systémový výběr uživatele. |

**Externí úložiště nemusí být fyzická SD karta.** App-specific soubory se při odinstalaci běžně odstraní; sdílené dokumenty a média mohou zůstat. Cesty získáváme přes API, neskládáme natvrdo adresáře pro konkrétní telefon.

## Čtení a zápis

```kotlin
withContext(Dispatchers.IO) {
    context.openFileOutput("note.txt", Context.MODE_PRIVATE)
        .bufferedWriter().use { writer -> writer.write("Moje poznámka") }
    val text = context.openFileInput("note.txt")
        .bufferedReader().use { reader -> reader.readText() }
}
```

Ukázka pracuje s interním souborem; `use` uzavře stream i při výjimce. Je potřeba ošetřit chybějící soubor, nedostatek místa nebo nedostupný svazek. Souborové I/O přesouváme mimo hlavní vlákno.

## Sdílení souborů

**Scoped storage** omezuje volný přístup k souborům mimo vlastní prostor aplikace. Pro dokument vybraný přes SAF používáme vrácené URI a `ContentResolver.openInputStream` nebo `openOutputStream`; URI nemusí být běžná souborová cesta.

Vlastní soubor jiné aplikaci zpřístupníme přes **FileProvider**, `content://` URI a dočasné oprávnění. Samotné sdělení soukromé cesty příjemci přístup neudělí. U cache musí aplikace vždy počítat s tím, že obsah bude potřeba vytvořit znovu.

## Bezpečný zápis a uživatelem vybraný dokument

Při přímém přepsání důležitého souboru může chyba uprostřed zápisu zanechat neúplný obsah. Běžný postup proto připraví nová data do dočasného souboru a teprve po úspěšném zápisu je nahradí, případně využije **AtomicFile**. Je nutné kontrolovat chyby dokončení; pouhé zavolání přejmenování bez ověření výsledku není potvrzením úspěchu.

**SAF** poskytuje kontrakty například `CreateDocument`, `OpenDocument` a `OpenDocumentTree`. Uživatel zvolí dokument nebo adresář a aplikace dostane URI s odpovídajícím přístupem. Obsah může poskytovat i cloudová služba, proto ho nelze vždy obsloužit přes `File(uri.path)`.

Potřebujeme-li dlouhodobý přístup k dokumentu z `OpenDocument`, můžeme za podporovaných podmínek převzít persistovatelné oprávnění přes `takePersistableUriPermission`. Pro výběr několika fotografií se hodí **Photo Picker**, který dává přístup k vybraným položkám a omezuje potřebu plošných oprávnění. Volba API tedy vychází i z toho, kdo má obsah vlastnit a spravovat.

## Rozhodování podle vlastníka a životnosti souboru

Náhled fotografie stažený ze serveru lze znovu získat, proto patří do cache. Uživatelem vytvořený koncept, který nikde jinde neexistuje, do cache nepatří. Exportované PDF má naopak často zůstat uživateli i po odinstalaci aplikace; vhodná je uživatelem zvolená destinace přes SAF, nikoli automaticky soukromý adresář aplikace.

Označení **interní/externí** popisuje umístění, zatímco **app-specific/sdílené** popisuje vztah k aplikaci a přístupu. Z těchto dvou os vznikají různé kombinace. Externí soubor proto automaticky neznamená veřejný soubor a interní soubor automaticky neznamená zálohovaný soubor: zálohování má vlastní pravidla a cache se obvykle nezálohuje.

Při sdílení jedné přílohy poskytneme příjemci konkrétní `content://` URI a potřebný dočasný grant. Není důvod zpřístupňovat celý adresář s dalšími dokumenty. Při čtení většího obsahu je také nutné počítat s pamětí: `readText()` vytvoří celý text najednou, zatímco streamové zpracování umožní pracovat postupně.

## Otázky k procvičení

Kam uložíš vlastní konfiguraci, veřejnou fotografii a PDF, jehož umístění má vybrat uživatel?

## Zdroje

Hlavní zdroj: PDF 6, str. 26–38.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md#12-persistentn%C3%AD-ukl%C3%A1d%C3%A1n%C3%AD-dat-pr%C3%A1ce-se-soubory-typy-%C3%BAlo%C5%BEi%C5%A1%C5%A5)

[← 11 - Persistence a SharedPreferences](11%20-%20Persistence%20a%20SharedPreferences.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [13 - SQLite →](13%20-%20SQLite.md)
