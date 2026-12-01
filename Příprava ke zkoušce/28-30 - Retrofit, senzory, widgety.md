# Otázky 28–30

[← Otázky 25–27](25-27%20-%20Scope%20a%20Flow%2C%20Job%2C%20REST.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 31–33 →](31-33%20-%20Implementace%20widgetu%2C%20AccountManager%2C%20extern%C3%AD%20p%C5%99ihl%C3%A1%C5%A1en%C3%AD.md)

Každá otázka má vlastní výklad. Čísla odpovídají pořadí ve zkouškovém zadání. Ukázky jsou zkrácené a vynechávají importy nebo okolní projekt.

- [28. Výměna dat, Retrofit](28-30%20-%20Retrofit%2C%20senzory%2C%20widgety.md#ot%C3%A1zka-28-v%C3%BDm%C4%9Bna-dat-retrofit)
- [29. Senzory, rozdělení, základní operace](28-30%20-%20Retrofit%2C%20senzory%2C%20widgety.md#ot%C3%A1zka-29-senzory-rozd%C4%9Blen%C3%AD-z%C3%A1kladn%C3%AD-operace)
- [30. Widgety, význam, základní rozdělení](28-30%20-%20Retrofit%2C%20senzory%2C%20widgety.md#ot%C3%A1zka-30-widgety-v%C3%BDznam-z%C3%A1kladn%C3%AD-rozd%C4%9Blen%C3%AD)

---

## Otázka 28: Výměna dat, Retrofit

**Retrofit** je knihovna, která z anotovaného rozhraní vytvoří klienta HTTP API. **OkHttp** zajišťuje přenos, **konvertor** převádí tělo požadavku a odpovědi mezi formátem jako JSON a datovými objekty.

### Rozhraní API

```kotlin
data class NoteDto(val id: Long, val title: String)

interface NotesApi {
    @GET("notes/{id}")
    suspend fun getNote(@Path("id") id: Long): NoteDto

    @POST("notes")
    suspend fun create(@Body note: NoteDto): Response<NoteDto>
}
```

`@GET` a `@POST` určují HTTP metodu. `@Path` doplňuje část cesty, `@Query` parametr za `?`, `@Body` tělo a `@Header` hlavičku. `@Multipart` a `@Part` se používají pro vícedílné požadavky, například upload.

### Zapojení do aplikace

1. Deklarovat oprávnění `INTERNET` v manifestu.
2. Připravit DTO podle dat serveru a API rozhraní.
3. Vytvořit Retrofit s `baseUrl` končící lomítkem a vhodným konvertorem.
4. Přes `create(NotesApi::class.java)` získat implementaci.
5. Volat ji v korutině a předat stav výsledku do UI.

```kotlin
val api = Retrofit.Builder()
    .baseUrl("https://api.example.com/")
    .addConverterFactory(GsonConverterFactory.create())
    .build()
    .create(NotesApi::class.java)
```

Jde o zkrácený příklad s Gson konvertorem. Typická cesta je **UI → ViewModel → Repository → Retrofit**. Suspend síťová volání Retrofitu lze spouštět z hlavního dispatcheru, protože čekání na síť řeší knihovna asynchronně.

### Ošetření odpovědi

Při návratovém typu přímo `NoteDto` znamená neúspěšný HTTP status typicky `HttpException`. Při `Response<NoteDto>` kontrolujeme `isSuccessful`, `code()` a nullable `body()` sami. Ani úspěšný kód nemusí znamenat neprázdné tělo, například u `204`.

**IOException** představuje problém přenosu, například výpadek sítě. Další chyba může vzniknout při převodu nesprávného JSON. Tyto stavy je potřeba odlišit od běžného zrušení korutiny. Přístupový token lze přidávat do hlaviček například řízenou konfigurací OkHttp klienta.

### DTO, konvertor a společný HTTP klient

**DTO** odpovídá přenosovému schématu serveru. Nemusí být totožné s databázovou entitou ani modelem obrazovky: například server přijímá nový záznam bez ID a ID přidělí teprve při vytvoření. Mapování v repository omezuje dopad změny API na zbytek aplikace.

Konvertor musí odpovídat formátu těla a zvolenému modelu. Lze použít například kotlinx.serialization, Moshi nebo Gson; samotný Retrofit nerozpozná vlastní JSON strukturu bez odpovídajícího převodu. Více konvertorů se vybírá podle jejich schopnosti obsloužit daný typ a podle pořadí registrace.

Sdílený **OkHttpClient** nastavuje timeouty, cache a interceptory. Interceptor může upravit požadavek, například přidat Authorization hlavičku, a potom pokračovat přes `chain.proceed`. Retrofit i klient se běžně sdílejí místo vytváření při každém kliknutí. Logování síťových těl a hlaviček musí brát ohled na tokeny a osobní údaje. V UI výsledek překládáme na stav načítání, úspěchu nebo konkrétní chyby.

**Zkus si odpovědět:** Co se změní v ošetření chyby, když metoda vrací `T` oproti `Response<T>`?

*Hlavní zdroj: PDF 10, str. 34–53.*

[↑ Obsah tohoto souboru](28-30%20-%20Retrofit%2C%20senzory%2C%20widgety.md#ot%C3%A1zky-2830)

---

## Otázka 29: Senzory, rozdělení, základní operace

**Senzor** poskytuje měření pohybu, polohy či okolních podmínek. Android rozlišuje **pohybové** senzory, například akcelerometr a gyroskop, **polohové**, například magnetometr, a **senzory prostředí**, například světla a tlaku. Některé hodnoty měří hardware přímo, jiné vznikají softwarovým zpracováním více měření.

### Základní postup

1. Získat systémovou službu **SensorManager**.
2. Přes `getSensorList` zjistit dostupné senzory nebo přes `getDefaultSensor` vyžádat určitý typ.
3. Ošetřit `null`, pokud zařízení senzor nemá.
4. Přihlásit **SensorEventListener** přes `registerListener`.
5. V `onSensorChanged` číst `event.values`, čas a typ měření.
6. Sběr ukončit přes `unregisterListener`, když ho nepotřebujeme.

```kotlin
val manager = getSystemService(Context.SENSOR_SERVICE) as SensorManager
val light = manager.getDefaultSensor(Sensor.TYPE_LIGHT)
// listener implementuje SensorEventListener
light?.let { manager.registerListener(listener, it, SensorManager.SENSOR_DELAY_NORMAL) }
// Při ukončení sledování:
manager.unregisterListener(listener)
```

### Na co dát pozor

`SensorEvent` nese hodnoty v jednotkách konkrétního senzoru; světelný senzor například poskytuje osvětlení v luxech. `onAccuracyChanged` oznamuje změnu přesnosti. Vzorkovací frekvenci volíme podle potřeby, protože vyšší četnost zvyšuje nároky na zpracování a energii. Dostupnost i vlastnosti senzorů se mezi zařízeními liší.

### Význam měření a souřadnic

Akcelerometr vrací složky zrychlení v **m/s²** a jeho hodnoty zahrnují vliv gravitace. Telefon položený v klidu proto nemusí hlásit nuly ve všech osách. Senzor lineárního zrychlení se snaží gravitační složku oddělit. Gyroskop měří úhlovou rychlost, takže není přímým ekvivalentem natočení v úhlových stupních. Tyto rozdíly vysvětluje [dokumentace pohybových senzorů](https://developer.android.com/develop/sensors-and-location/sensors/sensors_motion).

Hodnoty víceosých senzorů mají význam vůči souřadnicové soustavě zařízení. Pro vlastní zobrazení kompasu je potřeba zohlednit vztah mezi osami senzoru a orientací UI; samotné otočení obrazovky není novým fyzikálním měřením. Viz [polohové senzory](https://developer.android.com/develop/sensors-and-location/sensors/sensors_position).

Praktický návrh navazuje na omezení v PDF 1: nejdřív ověřit dostupný hardware, sbírat jen potřebnou četností a při opuštění obrazovky nepotřebný sběr vypnout. Prohlížení luxmetru například nepotřebuje neustálé zpracování všech dostupných pohybových senzorů.

**Zkus si odpovědět:** Proč je potřeba kontrolovat přítomnost senzoru a odregistrovat listener?

*Kontext v prezentacích: PDF 1, str. 10–12. Konkrétní senzorová API doplňuje [oficiální přehled senzorů](https://developer.android.com/develop/sensors-and-location/sensors/sensors_overview) a dokumentace uvedená ve výkladu.*

[↑ Obsah tohoto souboru](28-30%20-%20Retrofit%2C%20senzory%2C%20widgety.md#ot%C3%A1zky-2830)

---

## Otázka 30: Widgety, význam, základní rozdělení

**App widget** je malá část aplikace zobrazovaná v hostitelském prostředí, typicky na domovské obrazovce. Umožňuje rychle vidět data nebo spustit akci bez otevření hlavní Activity. Příkladem je počasí, seznam úkolů nebo ovládání přehrávače.

### Základní typy

| Typ | Účel a příklad |
| --- | --- |
| **Informační** | Přehled několika hodnot, například teplota. |
| **Kolekční** | Sada položek, například úkoly nebo zprávy. |
| **Ovládací** | Rychlé akce, například play/pause. |
| **Hybridní** | Kombinace informace a ovládání. |

Widget je potřeba odlišit od slova „widget“ používaného pro běžné UI prvky. Button uvnitř Activity je View; app widget je samostatný obsah hostovaný například launcherem.

### Host a omezené UI

Widget se vykresluje v jiném procesu než běžná obrazovka aplikace. Klasická implementace používá **RemoteViews**, tedy podporovaný popis rozvržení a změn, který dostane host. Nelze do něj bez omezení vložit libovolné vlastní View.

Jedna aplikace může mít více widgetů a uživatel více instancí stejného widgetu. Aktualizace a akce proto musí rozlišovat jejich ID. Widget má být čitelný v malém prostoru a fungovat také při změně rozměrů.

### Widget jako uložený pohled na data aplikace

Widget zobrazuje poslední obsah předaný hostu. Když se například počasí změní na serveru, text v launcheru se nezmění jen tím, že existuje nová hodnota: aplikace musí připravit aktualizaci. **AppWidgetManager** podporuje úplné i dílčí aktualizace; jejich princip popisuje [dokumentace aktualizací widgetů](https://developer.android.com/develop/ui/views/appwidgets/advanced).

U dvou instancí počasí může první zobrazovat Liberec a druhá Prahu. Každá proto potřebuje vlastní konfiguraci podle ID a kliknutí vedoucí na správné město. Dvě instance stejného typu widgetu tak mohou zobrazovat různá data.

Z hlediska návrhu má widget nabídnout rychle čitelnou podstatnou informaci a několik smysluplných akcí. Detailní nastavení a dlouhé formuláře mohou zůstat v Activity. Uživatel tak rozumí, co zjistí přímo na ploše a kdy se po klepnutí otevře plná aplikace. Konfigurovatelné instance popisuje [nastavení widgetů](https://developer.android.com/develop/ui/views/appwidgets/configuration).

**Zkus si odpovědět:** Čím se widget na ploše liší od tlačítka v Activity a jaký typ je přehled úkolů s možností odškrtnutí?

*Doplňující výklad podle [přehledu app widgetů](https://developer.android.com/develop/ui/views/appwidgets/overview), [jejich aktualizací](https://developer.android.com/develop/ui/views/appwidgets/advanced) a [konfigurace](https://developer.android.com/develop/ui/views/appwidgets/configuration). Dodaná PDF neobsahují podrobný výklad app widgetů.*

[↑ Obsah tohoto souboru](28-30%20-%20Retrofit%2C%20senzory%2C%20widgety.md#ot%C3%A1zky-2830)

---

[← Otázky 25–27](25-27%20-%20Scope%20a%20Flow%2C%20Job%2C%20REST.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 31–33 →](31-33%20-%20Implementace%20widgetu%2C%20AccountManager%2C%20extern%C3%AD%20p%C5%99ihl%C3%A1%C5%A1en%C3%AD.md)
