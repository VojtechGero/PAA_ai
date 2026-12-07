# 34. Autentizace, spolupráce s externími systémy

[← 33 - Autentizace a AccountManager](33%20-%20Autentizace%20a%20AccountManager.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [35 - Biometrické ověření →](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md)

**Předtermín:** Tento okruh je podle aktuálního zadání vynechaný (otázky 31–35).

Externí přihlášení znamená, že ověření identity nebo delegované přístupy zajišťuje poskytovatel mimo samotnou mobilní aplikaci. Může to být firemní identity server, Google, Microsoft nebo vlastní služba. Cílem je získat **ověřitelný výsledek a přístup s odpovídajícím rozsahem**, nikoli jen zobrazit jméno účtu na obrazovce.

## Obsah

- [Role v OAuth a rozdíl proti OIDC](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md#role-v-oauth-a-rozd%C3%ADl-proti-oidc)
- [Authorization Code Flow s PKCE](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md#authorization-code-flow-s-pkce)
- [Co musí být ověřené](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md#co-mus%C3%AD-b%C3%BDt-ov%C4%9B%C5%99en%C3%A9)
- [Obnova tokenu a přístup k API](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md#obnova-tokenu-a-p%C5%99%C3%ADstup-k-api)
- [Credential Manager, cloud a vlastní řešení](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md#credential-manager-cloud-a-vlastn%C3%AD-%C5%99e%C5%A1en%C3%AD)
- [Otázky k procvičení](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md#zdroje)

## Role v OAuth a rozdíl proti OIDC

**OAuth 2.0** řeší delegovanou autorizaci. **Resource owner** je uživatel, **client** mobilní aplikace, **authorization server** vydává tokeny a **resource server** poskytuje chráněné API. Autorizační a datový server mohou být součástí jednoho systému, ale mají odlišné role.

**OpenID Connect** přidává nad OAuth standardizovanou identitu uživatele. Požadavek zahrnuje scope `openid`; výsledkem může být ID token. Není správné vydávat libovolný access token bez dalšího za univerzální důkaz, kdo se přihlásil.

| Údaj | K čemu slouží | Pro koho je určen |
| --- | --- | --- |
| Autorizační kód | Krátkodobý mezikrok pro získání tokenů. | Klientovi pro výměnu u token endpointu. |
| Access token | Přístup k určitému API podle scope a platnosti. | Resource serveru. |
| Refresh token | Získání nového access tokenu bez celého přihlášení. | Token endpointu. |
| ID token | Ověřitelná informace o přihlášení uživatele. | Odpovídajícímu OIDC klientovi. |

Tokeny se liší účelem, publikem i životností. Refresh token se neposílá běžnému datovému API a ID token se automaticky nepoužívá místo access tokenu.

## Authorization Code Flow s PKCE

1. Aplikace připraví jednorázový náhodný **code verifier** a z něj **code challenge**, obvykle pomocí S256.
2. Otevře autorizační požadavek v externím prohlížeči či Custom Tab s client ID, redirect URI, scope, state a challenge.
3. Uživatel se ověří u poskytovatele a případně potvrdí oprávnění. Heslo se nezadává do vlastního formuláře, který by napodoboval poskytovatele.
4. Poskytovatel vrátí přes registrovaný redirect **kód** a příslušný stav požadavku.
5. Klient ověří souvislost odpovědi s původním požadavkem a u token endpointu vymění kód společně s verifierem.
6. Server ověří vztah verifieru a challenge a vrátí tokeny odpovídající protokolu a uděleným oprávněním.
7. Klient použije access token pro zamýšlené API a případně ověří výsledek OIDC přihlášení.

**PKCE váže výměnu kódu na původního klienta:** samotný odchycený kód nemá stačit. `state` pomáhá propojit požadavek a odpověď, `nonce` v OIDC váže příslušný ID token k autentizačnímu požadavku. Tyto hodnoty nemají zaměnitelný účel. Mobil je veřejný klient a univerzální `client_secret` vložený do APK nelze považovat za utajený.

## Co musí být ověřené

Redirect musí odpovídat registrované konfiguraci. U ID tokenu se podle pravidel poskytovatele ověřuje podpis a algoritmus, vydavatel `iss`, příjemce `aud`, platnost a očekávaná nonce, pokud je použita. **Dekódování payloadu nestačí.** Backend, který přebírá federovaný přihlašovací údaj, musí ověření provést sám; nesmí důvěřovat pouze tvrzení aplikace „uživatel je přihlášený“.

Protokolovou práci je vhodné svěřit odpovídající knihovně. **AppAuth** poskytuje konfiguraci endpointů či discovery, autorizační požadavek, externí prohlížeč, výměnu kódu a práci s autorizačním stavem. `AuthState` uchovává odpovědi a tokeny; jeho uložení je zároveň uložení citlivých údajů. Knihovna není náhradou serverových oprávnění a konfigurace. Viz [AppAuth for Android](https://github.com/openid/AppAuth-Android).

## Obnova tokenu a přístup k API

Bearer access token se typicky posílá v hlavičce `Authorization: Bearer ...`. Držitel tokenu má odpovídající přístup, takže token nesmí bezdůvodně končit v URL nebo logu. Jeho platnost není odvozena jen z lokálního času: server ho může odmítnout i dříve.

OkHttp interceptor může přidávat aktuální token. Authenticator může reagovat na `401` a provést omezenou obnovu. Více souběžných odmítnutí potřebuje koordinaci, aby každé nezahájilo vlastní refresh. Je-li token mezitím obnovený jinou úlohou, lze použít nový stav. Při neúspěšné obnově je potřeba vyžádat nové přihlášení, nikoli opakovat požadavek donekonečna.

**Odhlášení** může zahrnovat smazání lokálního stavu, zneplatnění tokenu podle možností služby a případné ukončení relace poskytovatele. Odstranění textu „přihlášen“ z UI samo neznamená zánik všech serverových relací.

## Credential Manager, cloud a vlastní řešení

Credential Manager sjednocuje hesla, passkeys a podporované federované přihlášení. U Google přihlášení může aplikace předat získaný ID token vlastnímu backendu, který ho ověří a vytvoří vlastní relaci; token určený jednomu systému nelze bez ověření použít v jiném.

Firebase Authentication, spravované identity služby a vlastní IdP typu Keycloak řeší různé potřeby provozu a správy uživatelů. Vlastní REST `/login` zase vyžaduje vlastní správu hesel, obnovy a oprávnění. Rozhodující není pouze snadnost formuláře, ale také MFA, odvolání přístupu, životnost tokenů a odpovědnost serveru. Přenos používá HTTPS; vypnutá kontrola certifikátu ruší důležitou část jeho ochrany.

## Otázky k procvičení

Jak se liší access, refresh a ID token? Co chrání PKCE a proč klient potřebuje správně registrovaný redirect? Co nastane, když několik požadavků současně obdrží 401?

## Zdroje

Hlavní zdroj: PDF 13, str. 7–12, 25–37; podpůrně PDF 10, str. 28–29, 48, 53. Doplňující zdroj: odkazovaný projekt AppAuth.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md#34-autentizace-spolupr%C3%A1ce-s-extern%C3%ADmi-syst%C3%A9my)

[← 33 - Autentizace a AccountManager](33%20-%20Autentizace%20a%20AccountManager.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [35 - Biometrické ověření →](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md)
