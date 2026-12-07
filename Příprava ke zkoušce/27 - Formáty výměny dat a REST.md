# 27. Výměna dat, doporučené formáty, REST a další technologie

[← 26 - Job životní cyklus a výjimky](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [28 - Retrofit →](28%20-%20Retrofit.md)

## Obsah

- [Výměna dat](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md#v%C3%BDm%C4%9Bna-dat)
- [Datové formáty](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md#datov%C3%A9-form%C3%A1ty)
- [HTTP a HTTPS](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md#http-a-https)
- [REST](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md#rest)
- [HTTP metody](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md#http-metody)
- [Stavové kódy](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md#stavov%C3%A9-k%C3%B3dy)
- [Cache a větší kolekce](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md#cache-a-v%C4%9Bt%C5%A1%C3%AD-kolekce)
- [Další technologie](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md#dal%C5%A1%C3%AD-technologie)
- [Otázky k procvičení](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md#zdroje)

## Výměna dat

Klient a server se musí shodnout na **formátu, významu dat a způsobu přenosu**.

- **Serializace** - objekt převedu na přenositelný zápis, například JSON.
- **Deserializace** - z přijatého zápisu vytvořím objekt.
- **Kontrakt API** - názvy polí, datové typy, povinné hodnoty a význam operací.

JSON určuje zápis dat; REST určuje způsob návrhu rozhraní. Nejde o stejnou věc.

## Datové formáty

- **JSON** - objekty, pole a jednoduché hodnoty. Běžný pro mobilní API; datum potřebuje dohodnutý zápis.
- **XML** - elementy, atributy, jmenné prostory a možnost schématu.
- **CSV** - tabulkový export.
- **Protocol Buffers** - binární formát se schématem.

JSON převádí například kotlinx.serialization, Moshi nebo Gson. XML lze číst přes DOM (celý strom v paměti), SAX (události) nebo XmlPullParser (postupné čtení).

`7`, `"7"`, `false` a `"false"` nejsou stejné typy. Chybějící pole, null a prázdný řetězec také mohou znamenat různé věci. Model musí odpovídat kontraktu.

## HTTP a HTTPS

**HTTP = požadavek a odpověď.** Metoda, URI, hlavičky, případné tělo; odpověď navíc obsahuje stavový kód. HTTPS chrání přenos.

- **Content-Type** - formát posílaného těla.
- **Accept** - požadovaný formát odpovědi.
- `204` může správně znamenat úspěch bez těla; klient nemůže vždy očekávat JSON.

## REST

**Architektonický styl s prostředky identifikovanými URI.** Například `/notes/7` označuje konkrétní poznámku.

Principy: klient–server, bezstavové požadavky, cacheovatelnost, jednotné rozhraní, vrstvy; doručování kódu je volitelné.

**Bezstavovost** - požadavek obsahuje potřebný kontext, nemá záviset na zapamatovaném předchozím požadavku. Server přesto může mít databázi.

## HTTP metody

- **GET** - načíst prostředek.
- **POST** - vytvořit prostředek nebo spustit akci.
- **PUT** - nahradit reprezentaci prostředku.
- **PATCH** - částečná změna.
- **DELETE** - odstranit prostředek.

**Bezpečná metoda** má čtecí význam, například GET. **Idempotentní metoda** má při opakování stejný zamýšlený efekt, například PUT nebo DELETE.

Opakované DELETE už podruhé nemusí vrátit stejný status; cílový stav je ale stále „prostředek odstraněn“. POST obecně idempotentní není - opakování po výpadku může vytvořit duplicitu.

## Stavové kódy

- **200** - úspěch; **201** - vytvořeno; **204** - úspěch bez těla.
- **400** - chybný požadavek.
- **401** - chybějící nebo neplatná autentizace.
- **403** - přístup odmítnut.
- **404** - nenalezeno.
- **429** - příliš mnoho požadavků, případně Retry-After.
- **5xx** - chyba serveru.

## Cache a větší kolekce

**ETag** označuje verzi reprezentace. Klient pošle `If-None-Match`; při `304 Not Modified` použije uložená data bez nového těla.

Velký seznam rozdělím stránkováním. U změn schématu řeším povinná a nepovinná pole, výchozí hodnoty a chování při neznámých polích.

## Další technologie

- **SOAP** - strukturované XML zprávy.
- **GraphQL** - klient vybírá požadovaná data.
- **gRPC** - vzdálená volání, často s Protobuf.
- **WebSocket** - otevřené obousměrné spojení pro průběžnou komunikaci.

Volba závisí na protistraně a účelu. Jeden REST prostředek může mít JSON i XML reprezentaci.

## Otázky k procvičení

1. Proč REST není totéž co JSON a co znamená bezstavový požadavek?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>JSON je formát zápisu dat, REST architektonický styl s prostředky, URI a významem operací. REST může použít JSON i jinou reprezentaci. Bezstavový požadavek obsahuje potřebný kontext a nemá záviset na zapamatovaném předchozím požadavku; server přesto může mít databázi.</p>
   </details>

2. Co znamená idempotence a proč mohou opakovaná volání DELETE vrátit různé odpovědi?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Idempotence znamená stejný zamýšlený efekt při opakování stejné operace. Po prvním DELETE je prostředek odstraněný a po druhém zůstává odstraněný, i když server podruhé vrátí například 404. Shodný cílový stav nevyžaduje shodný status nebo tělo odpovědi.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 10, str. 4–32.

[↑ Na začátek](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md#27-v%C3%BDm%C4%9Bna-dat-doporu%C4%8Den%C3%A9-form%C3%A1ty-rest-a-dal%C5%A1%C3%AD-technologie)

[← 26 - Job životní cyklus a výjimky](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [28 - Retrofit →](28%20-%20Retrofit.md)
