# 28. Výměna dat, Retrofit

[← 27 - Formáty výměny dat a REST](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [29 - Senzory →](29%20-%20Senzory.md)

## Obsah

- [Retrofit](28%20-%20Retrofit.md#retrofit)
- [Rozhraní API](28%20-%20Retrofit.md#rozhran%C3%AD-api)
- [Vytvoření klienta](28%20-%20Retrofit.md#vytvo%C5%99en%C3%AD-klienta)
- [Sestavení URL](28%20-%20Retrofit.md#sestaven%C3%AD-url)
- [Volání z aplikace](28%20-%20Retrofit.md#vol%C3%A1n%C3%AD-z-aplikace)
- [Ošetření odpovědi](28%20-%20Retrofit.md#o%C5%A1et%C5%99en%C3%AD-odpov%C4%9Bdi)
- [Konvertor a interceptor](28%20-%20Retrofit.md#konvertor-a-interceptor)
- [Otázky k procvičení](28%20-%20Retrofit.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](28%20-%20Retrofit.md#zdroje)

## Retrofit

**Knihovna, která z anotovaného rozhraní vytvoří HTTP klienta.** Nemusím ručně sestavovat každý požadavek.

- **Retrofit** - převádí metody rozhraní na HTTP požadavky.
- **OkHttp** - zajišťuje přenos, timeouty, cache a interceptory.
- **Konvertor** - převádí JSON nebo jiný formát na objekty a zpět.
- **DTO** - objekt podle přenosového schématu serveru.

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

Anotace:

- **`@GET`, `@POST`** - HTTP metoda.
- **`@Path`** - dosazení segmentu cesty.
- **`@Query`** - parametr za `?`, například filtr nebo stránka.
- **`@Body`** - tělo požadavku.
- **`@Header`** - hlavička.
- **`@Multipart` / `@Part`** - vícedílný požadavek, například upload.

Název Kotlin parametru nemusí být stejný jako název na serveru. Vazbu určuje anotace.

## Vytvoření klienta

1. Oprávnění INTERNET v manifestu.
2. DTO podle serveru a API rozhraní.
3. Base URL zakončená lomítkem a vhodný konvertor.
4. Vytvoření implementace přes `create`.

```kotlin
val api = Retrofit.Builder()
    .baseUrl("https://api.example.com/")
    .addConverterFactory(GsonConverterFactory.create())
    .build()
    .create(NotesApi::class.java)
```

Ukázka vynechává závislosti a importy. Retrofit a OkHttpClient běžně sdílím, nevytvářím nové při každém kliknutí.

## Sestavení URL

S base URL `https://api.example.com/`:

- `@GET("notes/{id}")` a `@Path("id") = 7` → `https://api.example.com/notes/7`.
- `@GET("notes")`, query `folderId = 3`, `page = 2` → `https://api.example.com/notes?folderId=3&page=2`.

Path označuje část cesty, Query parametr dotazu.

## Volání z aplikace

Typická cesta: **UI → ViewModel → Repository → Retrofit**.

Suspend síťové API Retrofitu lze volat z Main - čekání na síť řeší knihovna asynchronně. Vlastní dlouhý výpočet nad odpovědí ale přesunu mimo UI.

Repository převede DTO na model aplikace a výsledek na stav načítání, úspěchu nebo chyby. UI nemusí pracovat s HTTP hlavičkami a ResponseBody.

## Ošetření odpovědi

- **Návrat přímo T** - neúspěšný HTTP status typicky vyvolá HttpException.
- **Návrat Response<T>** - sám kontroluju `isSuccessful`, `code()` a nullable `body()`.
- **IOException** - chyba přenosu, například výpadek sítě.
- **Chyba konverze** - odpověď dorazila, ale neodpovídá očekávanému formátu.
- **CancellationException** - běžné zrušení nechám pokračovat.

Úspěšný status neznamená vždy neprázdné tělo, například 204. Opakování GET a opakování vytvoření přes POST také nemají stejný dopad.

## Konvertor a interceptor

Konvertor musí odpovídat formátu a DTO; použít lze například Gson, Moshi nebo kotlinx.serialization. Při více konvertorech záleží i na pořadí registrace.

**Interceptor** může přidat Authorization hlavičku a pokračuje přes `chain.proceed`. Při logování nesmím nechtěně vypisovat tokeny a osobní údaje. DTO nemusí být stejné jako databázová Entity ani UI model.

## Otázky k procvičení

1. Jaké role mají Retrofit, OkHttp a konvertor a jak se argumenty Path a Query promítnou do požadavku?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Retrofit převádí anotované metody na HTTP požadavky, OkHttp zajišťuje přenos a konvertor převádí tělo mezi formátem a objekty. Path dosazuje segment cesty, například <code>notes/7</code>; Query tvoří parametry za otazníkem, například <code>notes?page=2</code>.</p>
   </details>

2. Jak se liší ošetření neúspěšného HTTP statusu při návratu T a Response<T> a čím se liší chyba přenosu od chyby konverze?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Při návratu přímo T neúspěšný HTTP status typicky vyvolá HttpException. U Response&lt;T&gt; sám kontroluju status a nullable body. IOException znamená problém přenosu; chyba konverze znamená, že odpověď dorazila, ale její obsah neodpovídá očekávanému formátu nebo modelu.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 10, str. 34–53.

[↑ Na začátek](28%20-%20Retrofit.md#28-v%C3%BDm%C4%9Bna-dat-retrofit)

[← 27 - Formáty výměny dat a REST](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [29 - Senzory →](29%20-%20Senzory.md)
