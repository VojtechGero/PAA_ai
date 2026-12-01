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

**Zkus si odpovědět:** Co se změní v ošetření chyby, když metoda vrací `T` oproti `Response<T>`?

*Podklady: PDF 10, str. 4–53; původní poznámky k Retrofitu.*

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

**Zkus si odpovědět:** Proč je potřeba kontrolovat přítomnost senzoru a odregistrovat listener?

*Doplňující výklad z [oficiálního přehledu senzorů](https://developer.android.com/develop/sensors-and-location/sensors/sensors_overview); dodané prezentace tento okruh nepokrývají.*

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

**Zkus si odpovědět:** Čím se widget na ploše liší od tlačítka v Activity a jaký typ je přehled úkolů s možností odškrtnutí?

*Doplňující výklad podle [přehledu app widgetů](https://developer.android.com/develop/ui/views/appwidgets/overview); dodané prezentace tento okruh nepokrývají.*

[↑ Obsah tohoto souboru](28-30%20-%20Retrofit%2C%20senzory%2C%20widgety.md#ot%C3%A1zky-2830)

---

[← Otázky 25–27](25-27%20-%20Scope%20a%20Flow%2C%20Job%2C%20REST.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 31–33 →](31-33%20-%20Implementace%20widgetu%2C%20AccountManager%2C%20extern%C3%AD%20p%C5%99ihl%C3%A1%C5%A1en%C3%AD.md)
