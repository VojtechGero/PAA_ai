# 34. Autentizace, spolupráce s externími systémy

[← 33 - Autentizace a AccountManager](33%20-%20Autentizace%20a%20AccountManager.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [35 - Biometrické ověření →](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md)

**Mimo předtermín** - podle zadání se otázky 31–35 na předtermínu nezkouší.

## Obsah

- [Externí přihlášení](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md#extern%C3%AD-p%C5%99ihl%C3%A1%C5%A1en%C3%AD)
- [OAuth 2.0 a role](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md#oauth-20-a-role)
- [OpenID Connect - OIDC](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md#openid-connect---oidc)
- [Kód a druhy tokenů](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md#k%C3%B3d-a-druhy-token%C5%AF)
- [Authorization Code Flow s PKCE](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md#authorization-code-flow-s-pkce)
- [State, nonce, redirect](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md#state-nonce-redirect)
- [Ověření výsledku](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md#ov%C4%9B%C5%99en%C3%AD-v%C3%BDsledku)
- [Použití a obnova tokenů](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md#pou%C5%BEit%C3%AD-a-obnova-token%C5%AF)
- [Odhlášení a další řešení](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md#odhl%C3%A1%C5%A1en%C3%AD-a-dal%C5%A1%C3%AD-%C5%99e%C5%A1en%C3%AD)
- [Otázky k procvičení](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md#zdroje)

## Externí přihlášení

**Uživatele ověřuje jiný poskytovatel**, například firemní identity server, Google, Microsoft nebo vlastní služba.

Aplikace potřebuje ověřitelný výsledek a přístup ke správnému API. Pouhé zobrazení jména externího účtu nestačí.

## OAuth 2.0 a role

**OAuth řeší delegovanou autorizaci** - aplikace dostane vymezený přístup ke službě.

- **Resource owner** - uživatel.
- **Client** - mobilní aplikace.
- **Authorization server** - ověří oprávnění a vydá tokeny.
- **Resource server** - chráněné API.
- **Scope** - požadovaný rozsah přístupu.

Autorizační server a API mohou patřit jednomu systému, ale plní různé role.

## OpenID Connect - OIDC

**Vrstva identity nad OAuth.** Standardizuje výsledek přihlášení uživatele.

Požadavek používá scope `openid`; výsledkem může být **ID token**. Samotný libovolný access token nelze automaticky považovat za důkaz identity pro každou aplikaci.

## Kód a druhy tokenů

- **Autorizační kód** - krátkodobý mezikrok. Klient ho vymění u token endpointu.
- **Access token** - přístup k určitému API podle scope a platnosti. Posílá se resource serveru.
- **Refresh token** - získání nového access tokenu bez celého přihlášení. Posílá se token endpointu.
- **ID token** - informace o přihlášení určená odpovídajícímu OIDC klientovi.

Refresh token nepatří do běžného datového API. ID token automaticky nenahrazuje access token - účel a příjemce jsou jiné.

## Authorization Code Flow s PKCE

1. Aplikace vytvoří náhodný **code verifier**.
2. Z něj odvodí **code challenge**, obvykle metodou S256.
3. V externím prohlížeči / Custom Tab otevře požadavek: client ID, redirect URI, scope, state, challenge.
4. Uživatel se přihlásí u poskytovatele a případně potvrdí přístup.
5. Poskytovatel vrátí přes registrovaný redirect autorizační kód.
6. Klient ověří, že odpověď patří k jeho požadavku.
7. U token endpointu vymění kód spolu s verifierem.
8. Server ověří vazbu na challenge a vrátí odpovídající tokeny.

**PKCE váže výměnu kódu na původního klienta.** Samotný odchycený kód nemá stačit k získání tokenů.

Mobil je veřejný klient. Univerzální client secret zabudovaný do APK nelze považovat za utajený.

## State, nonce, redirect

- **State** - propojí odpověď s původním požadavkem.
- **Nonce v OIDC** - propojí příslušný ID token s autentizačním požadavkem.
- **Redirect URI** - místo návratu do aplikace; musí odpovídat registrované konfiguraci.

Tyto hodnoty mají odlišné role. Heslo poskytovatele uživatel zadává v jeho ověřeném toku, ne do našeho napodobujícího formuláře.

## Ověření výsledku

U ID tokenu se podle protokolu ověřuje podpis a algoritmus, vydavatel iss, příjemce aud, platnost a očekávaná nonce, pokud je použita.

**Dekódování payloadu neověří token.** Vlastní backend přebírající federovaný údaj musí kontrolu udělat sám; tvrzení aplikace „uživatel je přihlášený“ nestačí.

**AppAuth** pomáhá s endpointy / discovery, požadavkem, prohlížečem, výměnou kódu a AuthState. Uložený AuthState může obsahovat citlivé tokeny. Viz [AppAuth for Android](https://github.com/openid/AppAuth-Android).

## Použití a obnova tokenů

Access token se typicky posílá jako **`Authorization: Bearer ...`**. Držitel tokenu má daný přístup, takže token nepatří do běžných logů nebo zbytečně do URL.

- OkHttp interceptor může přidat aktuální token.
- Authenticator může reagovat na 401 a provést omezenou obnovu.
- Souběžné 401 koordinuju - nemá každý požadavek spouštět vlastní refresh.
- Pokud už token obnovila jiná úloha, použiju nový stav.
- Neúspěšná obnova vede k novému přihlášení, ne k nekonečné smyčce.

Server může token odmítnout i dříve, než podle lokálního času vyprší.

## Odhlášení a další řešení

Odhlášení může zahrnovat smazání lokálního stavu, zneplatnění tokenů a ukončení relace poskytovatele. Pouhá změna textu v UI tyto kroky neprovede.

Credential Manager sjednocuje hesla, passkeys a podporované federované přihlášení. Firebase Authentication, spravované služby nebo vlastní IdP typu Keycloak řeší různé provozní potřeby.

Vlastní `/login` znamená také vlastní správu hesel, obnovy, MFA a oprávnění. Přenos používá HTTPS s funkční kontrolou certifikátů.

## Otázky k procvičení

1. K čemu slouží access token, refresh token a ID token a komu je každý určen?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Access token slouží pro přístup k chráněnému API a předkládá se resource serveru. Refresh token slouží k získání nového access tokenu u token endpointu. ID token sděluje výsledek OIDC přihlášení odpovídajícímu klientovi. Liší se účelem i příjemcem a nelze je libovolně zaměňovat.</p>
   </details>

2. Popiš Authorization Code Flow s PKCE: jakou roli mají verifier, challenge, state a redirect?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Klient vytvoří tajný jednorázový verifier a odvozenou challenge pošle v autorizačním požadavku. Poskytovatel vrátí kód přes registrovaný redirect a klient ověří state, který propojuje odpověď s požadavkem. Kód potom vymění spolu s verifierem; server ověří vztah k challenge. Samotný zachycený kód tak nemá stačit k získání tokenů.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 13, str. 7–12, 25–37; podpůrně PDF 10, str. 28–29, 48, 53. Doplňující zdroj: odkazovaný projekt AppAuth.

[↑ Na začátek](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md#34-autentizace-spolupr%C3%A1ce-s-extern%C3%ADmi-syst%C3%A9my)

[← 33 - Autentizace a AccountManager](33%20-%20Autentizace%20a%20AccountManager.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [35 - Biometrické ověření →](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md)
