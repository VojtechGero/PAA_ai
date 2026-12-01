# Persistence, soubory, SQLite a Room

[← Předchozí téma](04%20-%20Fragmenty%20SAA%20a%20Compose.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [Úvod repozitáře](../README.md) · [Další téma →](06%20-%20Content%20Provider%20slu%C5%BEby%20a%20notifikace.md)

**Okruhy 11–14** · přibližně 2 minuty

Zdroj: PDF 6, str. 4–76.

## Přehled persistence a volba úložiště

**Persistence = uložení dat mimo paměť procesu**, aby nezmizela jeho ukončením. ViewModel není persistence. Nastavení patří do preferencí/DataStore, dokumenty do souborů a strukturované záznamy do databáze. Pomalé I/O nesmí blokovat UI.

## SharedPreferences a DataStore

SharedPreferences ukládají malé hodnoty **klíč–hodnota**, například tmavý režim. Podporují základní typy a množinu řetězců.

```kotlin
val prefs = context.getSharedPreferences("settings", Context.MODE_PRIVATE)
prefs.edit().putBoolean("dark", true).apply()
val dark = prefs.getBoolean("dark", false) // false = výchozí hodnota
```

**`apply()`** změní paměť ihned, disk zapisuje asynchronně, nevrací úspěch. **`commit()`** zapisuje synchronně a vrací Boolean; blokuje volající vlákno. Nehodí se pro velká nebo relační data.

**DataStore** je asynchronní alternativa: čtení přes Flow, zápis přes suspend API a transakční aktualizace. Preferences DataStore používá klíče, typovaný DataStore celý datový objekt. Ani jeden není náhradou relační databáze.

## Soubory a typy úložišť

| Umístění / API | K čemu |
| --- | --- |
| `filesDir` | Soukromé soubory, bez storage oprávnění |
| `cacheDir` | Obnovitelná dočasná data; systém je může smazat |
| `getExternalFilesDir()` | Soubory aplikace na externím svazku |
| MediaStore | Sdílená média, například galerie |
| SAF | Dokument vybraný uživatelem |

App-specific data se odinstalací obvykle smažou; sdílené dokumenty a média zůstávají. **Externí neznamená nutně SD kartu.** Scoped storage omezuje volný přístup k cizím souborům. Cesty získávám přes API, streamy zavírám pomocí `use`. Sdílení souboru jiné aplikaci řeší FileProvider a `content://` URI.

## SQLite

SQLite je lokální relační databáze bez samostatného serveru. Má tabulky, SQL, indexy a transakce: **všechny související změny, nebo žádná**.

**Plusy:** offline, efektivní dotazy, vztahy a integrita. **Mínusy přímého API:** ruční SQL, mapování výsledků, migrace a chyby až za běhu; není to automatická cloudová synchronizace.

`SQLiteOpenHelper.onCreate` vytváří schéma, `onUpgrade` ho migruje. `SQLiteDatabase` provádí CRUD, `ContentValues` nese zapisované hodnoty, **Cursor** výsledek dotazu. Parametry vážu přes `?`, nevkládám vstup uživatele přímo do SQL.

## Room

Room je vrstva nad SQLite:

- **`@Entity`:** tabulka, `@PrimaryKey` identita záznamu.
- **`@Dao`:** přístup k datům přes `@Query`, `@Insert`, `@Update`, `@Delete`.
- **`@Database`:** databázová třída a přístup k DAO.

Generuje mapování objektů, kontroluje SQL při překladu a podporuje suspend operace i Flow. **Změna schématu vyžaduje migraci**; destruktivní migrace maže data. `@TypeConverter` převádí vlastní typy, `@Relation` pomáhá načítat vztahy.

Prezentace uvádí Room 2 i 3: hlavní principy zůstávají; Room 3 vyžaduje korutiny a SQLiteDriver. Viz [oficiální přehled Room 3](https://developer.android.com/jetpack/androidx/releases/room3).

---

[← Předchozí téma](04%20-%20Fragmenty%20SAA%20a%20Compose.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [Úvod repozitáře](../README.md) · [Další téma →](06%20-%20Content%20Provider%20slu%C5%BEby%20a%20notifikace.md)
