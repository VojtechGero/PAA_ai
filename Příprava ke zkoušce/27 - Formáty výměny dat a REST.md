# 27. Výměna dat, doporučené formáty, REST a další technologie

[← 26 - Job životní cyklus a výjimky](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [28 - Retrofit →](28%20-%20Retrofit.md)

Při výměně dat se klient a server domlouvají na **významu zpráv, formátu a přenosu**. Serializace převádí objekt na přenositelnou podobu a deserializace ho sestavuje zpět. Volba JSON sama o sobě ještě neurčuje architekturu API.

## Obsah

- [Formáty](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md#form%C3%A1ty)
- [HTTP a REST](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md#http-a-rest)
- [Další technologie](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md#dal%C5%A1%C3%AD-technologie)
- [Bezpečnost metody, cache a opakování požadavků](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md#bezpe%C4%8Dnost-metody-cache-a-opakov%C3%A1n%C3%AD-po%C5%BEadavk%C5%AF)
- [Význam dat je součástí dohody](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md#v%C3%BDznam-dat-je-sou%C4%8D%C3%A1st%C3%AD-dohody)
- [Otázky k procvičení](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md#zdroje)

## Formáty

**JSON** je běžný pro mobilní API: používá objekty, pole a jednoduché hodnoty. Datum potřebuje dohodnutou reprezentaci, například řetězec. **XML** používá elementy a atributy, podporuje jmenné prostory a schémata. **CSV** se hodí pro tabulkové exporty; **Protocol Buffers** nabízí binární formát se schématem.

Objekty na JSON mapují například kotlinx.serialization, Moshi nebo Gson. XML lze zpracovat jako celý strom přes **DOM**, událostmi přes **SAX** nebo postupným čtením přes **XmlPullParser**. Formát vybíráme podle protistrany, velikosti dat a potřebného schématu.

## HTTP a REST

HTTP používá požadavek a odpověď: metodu, URI, hlavičky, stavový kód a případné tělo. HTTPS přidává ochranu přenosu. **REST** je architektonický styl s prostředky identifikovanými URI, například `/notes/7`.

Principy REST zahrnují klient–server, bezstavovost požadavků, cacheovatelnost, jednotné rozhraní a vrstvy; doručování kódu je volitelné. Bezstavovost neznamená, že server nemá databázi, ale že požadavek nemá potřebovat zapamatovaný kontext předchozího požadavku.

| Metoda | Typický význam |
| --- | --- |
| GET | Načtení prostředku. |
| POST | Vytvoření nebo spuštění akce. |
| PUT | Nahrazení reprezentace prostředku. |
| PATCH | Částečná změna. |
| DELETE | Odstranění. |

**Idempotentní** operace má při opakování stejný zamýšlený efekt: například PUT a DELETE; odpověď přitom nemusí být pokaždé stejná. POST obecně idempotentní není.

Kódy `200`, `201` a `204` vyjadřují úspěch; `400` chybný požadavek, `401` chybějící či neplatnou autentizaci, `403` odmítnutý přístup, `404` nenalezený prostředek a `5xx` chybu serveru. `Content-Type` popisuje tělo, `Accept` požadovaný formát odpovědi.

## Další technologie

**SOAP** používá strukturované XML zprávy, **GraphQL** umožňuje výběr požadovaných dat, **gRPC** vzdálená volání často nad Protobuf a **WebSocket** obousměrnou komunikaci přes otevřené spojení.

## Bezpečnost metody, cache a opakování požadavků

**Bezpečná HTTP metoda** má mít čtecí význam bez požadované změny stavu prostředku; například GET. **Idempotence** říká něco jiného: PUT může stav změnit, ale opakované stejné nahrazení má stejný zamýšlený efekt. Při výpadku po odeslání POST nemusí klient vědět, zda server už záznam vytvořil. Slepé opakování proto může vytvořit duplicitu.

Pro cache server může vrátit **ETag**. Klient při dalším dotazu pošle `If-None-Match`; odpověď `304 Not Modified` dovolí použít uloženou reprezentaci bez opětovného přenosu těla. To šetří data i energii telefonu.

Větší kolekce vyžadují stránkování a chyby mají mít strojově čitelný význam. Kód `429` například znamená omezení četnosti volání a může doprovázet `Retry-After`. Při změnách JSON schématu musí klient rozlišit povinná a nepovinná pole; serializátor může využít výchozí hodnoty nebo tolerovat neznámé položky, pokud to odpovídá kontraktu API.

## Význam dat je součástí dohody

JSON `{ "id": 7, "done": false }` obsahuje číslo a boolean. Řetězce `"7"` a `"false"` jsou jiné typy, i když vypadají podobně. Také chybějící pole, hodnota `null` a prázdný řetězec nemusejí znamenat totéž. Datová třída a serializátor proto musí odpovídat skutečnému kontraktu API včetně nepovinných hodnot.

XML rozlišuje elementy, atributy a text. Dobře utvořený dokument musí správně uzavírat značky a mít platnou strukturu; teprve další validace vůči schématu určí, zda obsahuje požadované prvky a typy. DOM sestaví celý strom, zatímco SAX či Pull umožní průběžné zpracování s menší paměťovou stopou.

REST k tomu přidává význam prostředků a operací, nikoli vlastní datové typy. Stejný prostředek může mít JSON i XML reprezentaci. Z požadavku proto čteme dohromady metodu, URI, hlavičky a tělo. Odpověď `204` bez těla může být naprosto správná, i když klient očekávající vždy JSON by ji chybně označil za vadnou serializaci.

## Otázky k procvičení

Proč REST není synonymum pro JSON a proč lze opakovat DELETE, i když druhá odpověď bude jiná?

## Zdroje

Hlavní zdroj: PDF 10, str. 4–32.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md#27-v%C3%BDm%C4%9Bna-dat-doporu%C4%8Den%C3%A9-form%C3%A1ty-rest-a-dal%C5%A1%C3%AD-technologie)

[← 26 - Job životní cyklus a výjimky](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [28 - Retrofit →](28%20-%20Retrofit.md)
