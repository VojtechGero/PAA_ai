# 28. Výměna dat, Retrofit

[← 27 - Formáty výměny dat a REST](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [29 - Senzory →](29%20-%20Senzory.md)

**Retrofit** je knihovna, která z anotovaného rozhraní vytvoří klienta HTTP API. **OkHttp** zajišťuje přenos, **konvertor** převádí tělo požadavku a odpovědi mezi formátem jako JSON a datovými objekty.

## Obsah

- [Rozhraní API](28%20-%20Retrofit.md#rozhran%C3%AD-api)
- [Zapojení do aplikace](28%20-%20Retrofit.md#zapojen%C3%AD-do-aplikace)
- [Ošetření odpovědi](28%20-%20Retrofit.md#o%C5%A1et%C5%99en%C3%AD-odpov%C4%9Bdi)
- [DTO, konvertor a společný HTTP klient](28%20-%20Retrofit.md#dto-konvertor-a-spole%C4%8Dn%C3%BD-http-klient)
- [Od parametru metody k URL a doménovému výsledku](28%20-%20Retrofit.md#od-parametru-metody-k-url-a-dom%C3%A9nov%C3%A9mu-v%C3%BDsledku)
- [Otázky k procvičení](28%20-%20Retrofit.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](28%20-%20Retrofit.md#zdroje)

## Rozhraní API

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

## Zapojení do aplikace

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

## Ošetření odpovědi

Při návratovém typu přímo `NoteDto` znamená neúspěšný HTTP status typicky `HttpException`. Při `Response<NoteDto>` kontrolujeme `isSuccessful`, `code()` a nullable `body()` sami. Ani úspěšný kód nemusí znamenat neprázdné tělo, například u `204`.

**IOException** představuje problém přenosu, například výpadek sítě. Další chyba může vzniknout při převodu nesprávného JSON. Tyto stavy je potřeba odlišit od běžného zrušení korutiny. Přístupový token lze přidávat do hlaviček například řízenou konfigurací OkHttp klienta.

## DTO, konvertor a společný HTTP klient

**DTO** odpovídá přenosovému schématu serveru. Nemusí být totožné s databázovou entitou ani modelem obrazovky: například server přijímá nový záznam bez ID a ID přidělí teprve při vytvoření. Mapování v repository omezuje dopad změny API na zbytek aplikace.

Konvertor musí odpovídat formátu těla a zvolenému modelu. Lze použít například kotlinx.serialization, Moshi nebo Gson; samotný Retrofit nerozpozná vlastní JSON strukturu bez odpovídajícího převodu. Více konvertorů se vybírá podle jejich schopnosti obsloužit daný typ a podle pořadí registrace.

Sdílený **OkHttpClient** nastavuje timeouty, cache a interceptory. Interceptor může upravit požadavek, například přidat Authorization hlavičku, a potom pokračovat přes `chain.proceed`. Retrofit i klient se běžně sdílejí místo vytváření při každém kliknutí. Logování síťových těl a hlaviček musí brát ohled na tokeny a osobní údaje. V UI výsledek překládáme na stav načítání, úspěchu nebo konkrétní chyby.

## Od parametru metody k URL a doménovému výsledku

```kotlin
interface NotesApi {
    @GET("notes")
    suspend fun findNotes(
        @Query("folderId") folderId: Long,
        @Query("page") page: Int
    ): Response<List<NoteDto>>
}
```

Při base URL `https://api.example.com/` a argumentech 3 a 2 vznikne požadavek na `notes?folderId=3&page=2`. Anotace určují, které části požadavku se z argumentů vytvoří; běžný název Kotlin parametru nemusí být zároveň jménem parametru serveru. `@Path` se používá pro segment cesty, `@Query` pro filtrování nebo stránkování.

Repository po odpovědi rozhodne, zda je status úspěšný, zda tělo odpovídá očekávání a jak DTO převést na model aplikace. UI potom nemusí rozumět `ResponseBody` ani HTTP hlavičkám. Pro opakování po chybě sítě je potřeba znát význam operace: opakované načtení seznamu a opakované vytvoření poznámky nemají stejné důsledky.

Převod dat také může selhat až po úspěšném přenosu. Připojení k serveru proto není totéž co správně načtená obrazovka: existují transportní, HTTP i obsahové chyby a každá vyžaduje odpovídající reakci.

## Otázky k procvičení

Co se změní v ošetření chyby, když metoda vrací `T` oproti `Response<T>`?

## Zdroje

Hlavní zdroj: PDF 10, str. 34–53.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](28%20-%20Retrofit.md#28-v%C3%BDm%C4%9Bna-dat-retrofit)

[← 27 - Formáty výměny dat a REST](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [29 - Senzory →](29%20-%20Senzory.md)
