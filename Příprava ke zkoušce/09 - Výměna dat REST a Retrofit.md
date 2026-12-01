# Výměna dat, REST a Retrofit

[← Předchozí téma](08%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20korutiny%20a%20Flow.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [Úvod repozitáře](../README.md) · [Další téma →](10%20-%20Senzory%20a%20autentizace%20-%20k%20dopln%C4%9Bn%C3%AD.md)

**Okruhy 27–28** · přibližně 2 minuty

Zdroj: PDF 10, str. 4–53.

## Formáty a serializace

Klient a server se musí dohodnout na přenosu, formátu a významu dat. **Serializace** převede objekt na přenositelná data, **deserializace** je sestaví zpět na objekt.

- **JSON:** kompaktní objekty, pole, řetězce, čísla, boolean a null. Běžný formát mobilních API. Datum nemá vlastní typ.
- **XML:** strom elementů a atributů, jmenné prostory a možnost schématu XSD. Obvykle rozvláčnější; využití například SOAP a RSS.
- **CSV:** tabulkové exporty. **Protocol Buffers:** úsporný binární formát se schématem.

JSON mapují například kotlinx.serialization, Moshi nebo Gson. XML lze zpracovat přes **DOM** (celý strom v paměti), **SAX** (callbacky) či **XmlPullParser** (události si vyžaduji sám).

## HTTP a REST

HTTP používá požadavek a odpověď: metodu, adresu, hlavičky, stavový kód a případné tělo. **HTTPS** přidává zabezpečení přenosu.

REST je architektonický styl, ne formát dat. Pracuje se **zdroji identifikovanými URI**, například `/notes/7`. Principy: klient–server, bezstavové požadavky, cacheovatelnost, jednotné rozhraní, vrstvení a volitelné doručování kódu. Bezstavovost neznamená „server nemá databázi“; požadavek nemá vyžadovat zapamatovaný kontext předchozího.

| Metoda | Co dělá |
| --- | --- |
| GET | Čtení |
| POST | Vytvoření nebo akce |
| PUT | Nahrazení celého zdroje |
| PATCH | Částečná změna |
| DELETE | Smazání |

**Idempotentní** operace má při opakování stejný zamýšlený efekt: GET, PUT a DELETE; POST obecně ne. **200** úspěch, **201** vytvořeno, **204** bez těla, **400** chybný požadavek, **401** chybějící/neplatná autentizace, **403** odmítnutý přístup, **404** nenalezeno, **5xx** chyba serveru.

`Content-Type` určuje formát těla, `Accept` požadovaný formát odpovědi. Alternativy: **SOAP** zprávy v XML, **GraphQL** výběr potřebných dat, **gRPC** vzdálená volání často s Protobuf, **WebSocket** obousměrné trvalejší spojení.

## Retrofit

Retrofit převede anotované rozhraní na HTTP volání. **Retrofit popisuje API, OkHttp přenáší data, konvertor převádí JSON/XML na objekty.**

```kotlin
interface NotesApi {
    @GET("notes/{id}")
    suspend fun getNote(@Path("id") id: Long): NoteDto
}
```

Postup: oprávnění `INTERNET` → datová třída DTO → API rozhraní → `Retrofit.Builder` s baseUrl končící `/` a konvertorem → `create` → volání v korutině.

`@Path` mění cestu, `@Query` parametry za `?`, `@Body` tělo, `@Header` hlavičku, `@Multipart/@Part` upload.

Suspend volání Retrofitu lze spouštět z Main; síť řeší knihovna. Chyby: **IOException** přenos, **HttpException** neúspěšný HTTP kód při návratu přímo T, chyba serializace nesprávná data. Při `Response<T>` kontroluji `isSuccessful`, kód a nullable tělo. Typická cesta: **UI → ViewModel → Repository → Retrofit**.

---

[← Předchozí téma](08%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20korutiny%20a%20Flow.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [Úvod repozitáře](../README.md) · [Další téma →](10%20-%20Senzory%20a%20autentizace%20-%20k%20dopln%C4%9Bn%C3%AD.md)
