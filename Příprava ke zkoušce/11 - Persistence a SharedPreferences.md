# 11. Persistentní ukládání dat, obecný přehled, SharedPreferences

[← 10 - Intenty](10%20-%20Intenty.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [12 - Soubory a úložiště →](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md)

## Obsah

- [Persistence](11%20-%20Persistence%20a%20SharedPreferences.md#persistence)
- [SharedPreferences](11%20-%20Persistence%20a%20SharedPreferences.md#sharedpreferences)
- [Zápis přes Editor](11%20-%20Persistence%20a%20SharedPreferences.md#z%C3%A1pis-p%C5%99es-editor)
- [Apply vs commit](11%20-%20Persistence%20a%20SharedPreferences.md#apply-vs-commit)
- [Omezení SharedPreferences](11%20-%20Persistence%20a%20SharedPreferences.md#omezen%C3%AD-sharedpreferences)
- [DataStore](11%20-%20Persistence%20a%20SharedPreferences.md#datastore)
- [Co trvalé uložení nezajistí](11%20-%20Persistence%20a%20SharedPreferences.md#co-trval%C3%A9-ulo%C5%BEen%C3%AD-nezajist%C3%AD)
- [Otázky k procvičení](11%20-%20Persistence%20a%20SharedPreferences.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](11%20-%20Persistence%20a%20SharedPreferences.md#zdroje)

## Persistence

**Uložení dat mimo paměť procesu, aby přežila jeho ukončení.** Proměnná v Activity nebo ViewModelu sama o sobě persistentní není.

Úložiště vybírám podle dat:

- **Malé nastavení** - SharedPreferences nebo DataStore.
- **Dokument, fotografie, větší obsah** - soubor.
- **Záznamy, vztahy, filtrování** - SQLite, obvykle přes Room.
- **Sdílení mezi zařízeními** - server a případná lokální kopie se synchronizací.

**Cache** obsahuje obnovitelná data. Nesmí být jediným místem pro důležitý obsah vytvořený uživatelem.

## SharedPreferences

**Malé úložiště klíč–hodnota.** Například `darkMode = true`, jméno nebo příznak prvního spuštění.

- Podporuje jednoduché typy: Boolean, Int, Long, Float, String a množinu řetězců.
- Na disku typicky XML, za běhu paměťová kopie.
- Čtení používá výchozí hodnotu, pokud klíč neexistuje.
- Typ při čtení musí odpovídat uložené hodnotě. Změna typu vyžaduje převod starých dat.
- `MODE_PRIVATE` omezuje přístup ostatních aplikací. Neznamená automatické šifrování.

```kotlin
val prefs = context.getSharedPreferences("settings", Context.MODE_PRIVATE)
prefs.edit().putBoolean("darkMode", true).apply()
val darkMode = prefs.getBoolean("darkMode", false)
```

## Zápis přes Editor

- **`edit()`** - připraví změny.
- **`put...()`** - nastaví hodnotu.
- **`remove(key)`** - smaže jeden klíč.
- **`clear()`** - vymaže všechny hodnoty.
- **`apply()` nebo `commit()`** - provede připravené změny.

Více hodnot lze změnit jedním Editorem. Každý jednotlivý `put` nemusí znamenat samostatný zápis.

## Apply vs commit

**`apply()`**

- Paměťovou hodnotu změní ihned.
- Zápis na disk provede asynchronně.
- Nevrací výsledek potvrzující úspěšný zápis na disk.

**`commit()`**

- Zapisuje synchronně, volající vlákno čeká.
- Vrací Boolean s výsledkem.
- Může blokovat, proto nepatří do dlouhé práce na hlavním vlákně.

Ani první synchronní čtení nemusí být zdarma - může čekat na načtení souboru z disku.

## Omezení SharedPreferences

Nehodí se pro velké seznamy, vztahy a SQL dotazy. Velký serializovaný objekt v jednom klíči zvyšuje práci s celým obsahem.

**Souběžné přečti–uprav–zapiš není automaticky bezpečné.** Dvě úlohy mohou přečíst čítač 5 a obě zapsat 6; jedno zvýšení se ztratí.

## DataStore

Asynchronní alternativa s korutinami a Flow:

- **Preferences DataStore** - hodnoty podle klíčů.
- **Typovaný DataStore** - celý datový objekt.
- Čtení přes Flow, aktualizace přes suspend API.
- `edit` / `updateData` umožní transakční aktualizaci hodnot.
- Pro jeden soubor správně sdílím jednu instanci v procesu.

Při migraci ze SharedPreferences převedu hodnoty a používám jeden hlavní zdroj. Jinak by jedna obrazovka zapisovala jinam, než odkud druhá čte.

## Co trvalé uložení nezajistí

- Samo nesynchronizuje data do jiného telefonu.
- Běžné preferences ani DataStore automaticky nešifrují tokeny.
- Nenahrazuje databázi pro složité vztahy.

Praktická kombinace: motiv v DataStore, poznámky v Room, fotografie v souborech. Repository může tyto zdroje skrýt za společné rozhraní pro UI.

## Otázky k procvičení

1. Jak se liší apply a commit z hlediska paměti, zápisu na disk a návratové hodnoty?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p><code>apply()</code> změní paměťovou hodnotu ihned, zápis na disk provede asynchronně a nevrací potvrzení úspěšného zápisu. <code>commit()</code> zapisuje synchronně a vrací Boolean s výsledkem, takže může blokovat volající vlákno. U obou připravuju změny přes Editor.</p>
   </details>

2. Kam uložíš motiv aplikace, tisíce poznámek a fotografii a proč se pro ně nehodí stejné úložiště?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Motiv patří do SharedPreferences nebo DataStore, strukturované poznámky do SQLite/Room a fotografie do souboru. Nastavení potřebuje malé hodnoty, poznámky dotazy a vztahy a fotografie větší binární obsah. Jedno úložiště by pro všechny tyto požadavky nebylo vhodné.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 6, str. 4–23.

[↑ Na začátek](11%20-%20Persistence%20a%20SharedPreferences.md#11-persistentn%C3%AD-ukl%C3%A1d%C3%A1n%C3%AD-dat-obecn%C3%BD-p%C5%99ehled-sharedpreferences)

[← 10 - Intenty](10%20-%20Intenty.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [12 - Soubory a úložiště →](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md)
