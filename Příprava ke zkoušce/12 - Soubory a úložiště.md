# 12. Persistentní ukládání dat, práce se soubory, typy úložišť

[← 11 - Persistence a SharedPreferences](11%20-%20Persistence%20a%20SharedPreferences.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [13 - SQLite →](13%20-%20SQLite.md)

## Obsah

- [Soubory](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md#soubory)
- [Soukromé soubory aplikace](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md#soukrom%C3%A9-soubory-aplikace)
- [Čtení a zápis](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md#%C4%8Dten%C3%AD-a-z%C3%A1pis)
- [Sdílená média a scoped storage](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md#sd%C3%ADlen%C3%A1-m%C3%A9dia-a-scoped-storage)
- [Storage Access Framework - SAF](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md#storage-access-framework---saf)
- [Sdílení přes FileProvider](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md#sd%C3%ADlen%C3%AD-p%C5%99es-fileprovider)
- [Bezpečný zápis](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md#bezpe%C4%8Dn%C3%BD-z%C3%A1pis)
- [Otázky k procvičení](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md#zdroje)

## Soubory

**Vhodné pro dokumenty, obrázky, exporty nebo větší bloky dat.** Umístění rozhoduje o přístupu a o tom, kdy soubor zanikne.

Rozlišuju dvě věci: **interní/externí** říká umístění, **app-specific/sdílené** říká vztah k aplikaci. Externí soubor proto nemusí být veřejný.

## Soukromé soubory aplikace

- **`filesDir`** - interní soubory aplikace. Bez obecného oprávnění k úložišti.
- **`cacheDir`** - interní dočasná data. Systém je může odstranit.
- **`getExternalFilesDir(...)`** - vlastní soubory aplikace na externím svazku.
- **`externalCacheDir`** - dočasná data na externím svazku.

Externí úložiště nemusí být fyzická SD karta a nemusí být vždy dostupné. Cesty získávám přes API, neskládám natvrdo adresáře telefonu.

App-specific soubory se při odinstalaci běžně odstraní. Důležitý koncept nepatří do cache; stažený náhled, který lze obnovit, ano.

## Čtení a zápis

```kotlin
withContext(Dispatchers.IO) {
    context.openFileOutput("note.txt", Context.MODE_PRIVATE)
        .bufferedWriter().use { it.write("Moje poznámka") }
    val text = context.openFileInput("note.txt")
        .bufferedReader().use { it.readText() }
}
```

- Ukázka používá interní soubor.
- **`use`** uzavře stream i při výjimce.
- **Dispatchers.IO** přesune blokující I/O mimo hlavní vlákno.
- Ošetřím chybějící soubor, nedostatek místa a nedostupný svazek.
- `readText()` načte celý text do paměti. Velký obsah zpracovávám postupně ze streamu.

## Sdílená média a scoped storage

**MediaStore** - systémové rozhraní pro sdílené fotografie, video a další média.

**Scoped storage** - omezuje volný přístup mimo vlastní prostor aplikace. Nepracuje se automaticky se všemi soubory jako na desktopu.

**Photo Picker** umožní uživateli vybrat fotografie a poskytne přístup k vybraným položkám. Není nutné kvůli jedné vybrané fotografii automaticky žádat široký přístup ke všem médiím.

## Storage Access Framework - SAF

**Uživatel zvolí dokument nebo adresář v systémovém výběru.** Aplikace dostane URI a odpovídající přístup.

- **OpenDocument** - otevření dokumentu.
- **CreateDocument** - vytvoření dokumentu.
- **OpenDocumentTree** - výběr adresáře.
- Obsah čtu přes `ContentResolver.openInputStream(uri)`, zapisuju přes `openOutputStream`.

URI může patřit cloudovému provideru. `File(uri.path)` proto obecně nefunguje. Za podporovaných podmínek lze u OpenDocument převzít dlouhodobý přístup přes `takePersistableUriPermission`.

Export pro uživatele, který má zůstat i po odinstalaci, je vhodné uložit do jím vybraného místa přes SAF.

## Sdílení přes FileProvider

Vlastní soukromý soubor zpřístupním jiné aplikaci přes **FileProvider**, `content://` URI a dočasný grant.

Pouhé předání soukromé cesty přístup nezajistí. Pro jednu přílohu zpřístupním konkrétní soubor, nikoli celý adresář s ostatními dokumenty.

## Bezpečný zápis

Přepsání důležitého souboru může při chybě skončit polovinou obsahu. Obvyklý postup:

1. Připravit nový obsah do dočasného souboru.
2. Dokončit a ověřit zápis.
3. Teprve pak nahradit původní soubor.

Pomoci může AtomicFile. Kontroluju i dokončení nahrazení; samotný pokus o přejmenování nepotvrzuje úspěch.

## Otázky k procvičení

1. Kam uložíš obnovitelný náhled a kam export, který má uživateli zůstat po odinstalaci?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Obnovitelný náhled patří do cache, například <code>cacheDir</code>; jeho smazání nesmí způsobit ztrátu originálu. Export pro uživatele uložím například přes SAF do jím vybraného místa. App-specific adresář není vhodný, pokud má export zůstat i po odinstalaci.</p>
   </details>

2. Proč nemusí fungovat File(uri.path) u dokumentu vybraného přes SAF a jak ho správně přečteš?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>URI může označovat obsah provideru, například cloudový dokument, nikoli místní souborovou cestu. Použiju <code>ContentResolver.openInputStream(uri)</code> a po čtení stream uzavřu, například přes <code>use</code>. Pro dlouhodobý přístup z OpenDocument lze za podporovaných podmínek převzít persistovatelné oprávnění.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 6, str. 26–38.

[↑ Na začátek](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md#12-persistentn%C3%AD-ukl%C3%A1d%C3%A1n%C3%AD-dat-pr%C3%A1ce-se-soubory-typy-%C3%BAlo%C5%BEi%C5%A1%C5%A5)

[← 11 - Persistence a SharedPreferences](11%20-%20Persistence%20a%20SharedPreferences.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [13 - SQLite →](13%20-%20SQLite.md)
