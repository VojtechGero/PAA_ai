# 11. Persistentní ukládání dat, obecný přehled, SharedPreferences

[← 10 - Intenty](10%20-%20Intenty.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [12 - Soubory a úložiště →](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md)

**Persistence** uchovává data mimo paměť běžícího procesu, aby přežila jeho ukončení. Hodnota v Activity nebo ViewModelu je pouze stav v paměti. Druh úložiště vybíráme podle velikosti, struktury a životnosti dat.

## Obsah

- [Co kam patří](11%20-%20Persistence%20a%20SharedPreferences.md#co-kam-pat%C5%99%C3%AD)
- [SharedPreferences](11%20-%20Persistence%20a%20SharedPreferences.md#sharedpreferences)
- [Omezení a DataStore](11%20-%20Persistence%20a%20SharedPreferences.md#omezen%C3%AD-a-datastore)
- [Co se skutečně uloží a kdy](11%20-%20Persistence%20a%20SharedPreferences.md#co-se-skute%C4%8Dn%C4%9B-ulo%C5%BE%C3%AD-a-kdy)
- [Trvalá data neznamenají automaticky synchronizovaná data](11%20-%20Persistence%20a%20SharedPreferences.md#trval%C3%A1-data-neznamenaj%C3%AD-automaticky-synchronizovan%C3%A1-data)
- [Otázky k procvičení](11%20-%20Persistence%20a%20SharedPreferences.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](11%20-%20Persistence%20a%20SharedPreferences.md#zdroje)

## Co kam patří

| Data | Typické úložiště |
| --- | --- |
| Drobné nastavení, například tmavý režim | SharedPreferences nebo DataStore. |
| Dokument, fotografie, větší binární obsah | Soubor. |
| Strukturované záznamy, vztahy a dotazy | SQLite, obvykle přes Room. |
| Data společná pro více zařízení | Server; případně lokální databáze se synchronizací. |

Cache obsahuje obnovitelná data, proto se nesmí stát jediným úložištěm důležitých informací. Zápis na disk nebo do databáze nesmí dlouho blokovat hlavní vlákno.

## SharedPreferences

SharedPreferences jsou úložiště **klíč–hodnota** pro malé množství jednoduchých dat. Podporují například řetězce, boolean, celá čísla a množinu řetězců. Čtení používá výchozí hodnotu pro dosud neexistující klíč.

```kotlin
val prefs = context.getSharedPreferences("settings", Context.MODE_PRIVATE)
prefs.edit().putBoolean("darkMode", true).apply()
val darkMode = prefs.getBoolean("darkMode", false)
```

Změny se připravují přes `Editor`. `put...` nastaví hodnotu, `remove` odstraní klíč a `clear` vymaže obsah.

**`apply()`** promítne změnu do paměti ihned a zápis na disk provede asynchronně. Nevrací informaci o úspěchu zápisu. **`commit()`** zapisuje synchronně a vrací `Boolean`, takže může blokovat volající vlákno.

## Omezení a DataStore

SharedPreferences se nehodí pro velké seznamy a relační dotazy. `MODE_PRIVATE` omezuje přístup jiných aplikací, samo však neznamená šifrování citlivých údajů.

**DataStore** nabízí asynchronní čtení přes Flow a zápis přes suspend API s transakční aktualizací. Preferences DataStore používá klíče, typovaný DataStore celý datový objekt. Pro složitá data s částečnými aktualizacemi a vztahy je vhodnější databáze.

## Co se skutečně uloží a kdy

SharedPreferences jsou v prezentaci ukázané jako XML soubor a jeho paměťová kopie. Nejde o databázový řádek pro každý klíč: velké množství hodnot nebo velké serializované objekty zvětšuje náklady na načtení a zápis celého obsahu. I první synchronní čtení může čekat na disk.

`apply()` nemá návratovou hodnotu potvrzující zápis na úložiště. Více hodnot lze předat jedním Editorem, ale to ještě neřeší **souběžný cyklus přečti–uprav–zapiš**. Když dvě úlohy přečtou čítač 5 a obě uloží 6, jedna změna se ztratí. DataStore umožňuje takovou aktualizaci provést uvnitř transakčního `edit` nebo `updateData`.

Pro jeden soubor DataStore je potřeba správně sdílet jednu instanci v procesu. Při přechodu ze SharedPreferences lze použít migraci; po přenesení hodnot by obě úložiště neměla nezávisle spravovat totéž nastavení. Jinak například přepínač zapisuje do jednoho zdroje, zatímco jiná obrazovka stále čte starý.

## Trvalá data neznamenají automaticky synchronizovaná data

Nastavení uložené v DataStore přežije proces, ale tím se samo nepřenese do jiného telefonu ani k dalšímu uživateli. Cloudová synchronizace je další mechanismus. Stejně tak ViewModel může uchovávat rozpracovaný stav při rotaci, ale není potvrzením, že byl tento stav zapsán na disk.

Praktická aplikace často kombinuje několik zdrojů: motiv v preferences, poznámky v Room a fotografie v souborech. Repository může poskytovat jednotné rozhraní, takže UI nemusí vědět, který z těchto mechanismů jednotlivá hodnota používá. Výběr úložiště je rozhodnutí podle typu dat, nikoli soutěž o jednu knihovnu pro všechno.

U SharedPreferences musí odpovídat typ zapisované a čtené hodnoty. Klíč uložený jako Int nelze bez migrace začít číst jako String. Stejně je nutné promyslet výchozí hodnotu: neexistující klíč může znamenat první spuštění, nikoli explicitní uživatelovu volbu. Pro citlivé údaje je samotný soukromý adresář jen část ochrany; běžné preferences a DataStore samy nezajišťují šifrování tokenů.

## Otázky k procvičení

Co se liší mezi `apply` a `commit` a proč neukládat tabulku tisíců úkolů do preferences?

## Zdroje

Hlavní zdroj: PDF 6, str. 4–23.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](11%20-%20Persistence%20a%20SharedPreferences.md#11-persistentn%C3%AD-ukl%C3%A1d%C3%A1n%C3%AD-dat-obecn%C3%BD-p%C5%99ehled-sharedpreferences)

[← 10 - Intenty](10%20-%20Intenty.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [12 - Soubory a úložiště →](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md)
