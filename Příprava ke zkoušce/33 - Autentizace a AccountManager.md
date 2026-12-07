# 33. Autentizace, základní pojmy, AccountManager

[← 32 - Implementace widgetu](32%20-%20Implementace%20widgetu.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [34 - Autentizace s externími systémy →](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md)

**Mimo předtermín** - podle zadání se otázky 31–35 na předtermínu nezkouší.

## Obsah

- [Identifikace, autentizace, autorizace](33%20-%20Autentizace%20a%20AccountManager.md#identifikace-autentizace-autorizace)
- [Faktory ověření](33%20-%20Autentizace%20a%20AccountManager.md#faktory-ov%C4%9B%C5%99en%C3%AD)
- [Session a token](33%20-%20Autentizace%20a%20AccountManager.md#session-a-token)
- [JWT](33%20-%20Autentizace%20a%20AccountManager.md#jwt)
- [AccountManager](33%20-%20Autentizace%20a%20AccountManager.md#accountmanager)
- [Authenticator a získání tokenu](33%20-%20Autentizace%20a%20AccountManager.md#authenticator-a-z%C3%ADsk%C3%A1n%C3%AD-tokenu)
- [Vlastní typ účtu](33%20-%20Autentizace%20a%20AccountManager.md#vlastn%C3%AD-typ-%C3%BA%C4%8Dtu)
- [Keystore a Credential Manager](33%20-%20Autentizace%20a%20AccountManager.md#keystore-a-credential-manager)
- [Otázky k procvičení](33%20-%20Autentizace%20a%20AccountManager.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](33%20-%20Autentizace%20a%20AccountManager.md#zdroje)

## Identifikace, autentizace, autorizace

- **Identifikace** - za koho se vydávám. Například zadám uživatelské jméno.
- **Autentizace** - ověření, že jsem to opravdu já. Například správné heslo.
- **Autorizace** - co smím dělat. Například upravit vlastní, ale ne cizí dokument.

Úspěšné přihlášení tedy samo neznamená právo provést všechny operace.

## Faktory ověření

- **Něco znám** - heslo, PIN.
- **Něco mám** - bezpečnostní klíč, zařízení.
- **Něčím jsem** - biometrie.

Vícefaktorové ověření kombinuje různé kategorie. Heslo a další PIN jsou pořád znalostní údaje. Kontext, například známé zařízení, může pomoci vyhodnotit riziko.

## Session a token

- **Serverová session** - klient posílá ID relace, server podle něj hledá stav přihlášení.
- **Token** - údaj, kterým klient prokazuje přístup k API podle pravidel jeho vydavatele.
- Token může být neprůhledný řetězec nebo například JWT.
- Token sám neznamená automaticky JWT ani zcela bezstavový server.

## JWT

Obvykle **hlavička, payload s claims, podpis**.

- **Sub** - subjekt, například uživatel.
- **Iss** - vydavatel.
- **Aud** - zamýšlený příjemce.
- **Exp** - konec platnosti.

Dekódování Base64URL zpřístupní obsah. Teprve ověření podpisu a claims určí důvěryhodnost. Běžný podepsaný JWT není podpisem zašifrovaný; obsah nemá sloužit pro tajné údaje jen proto, že je v tokenu.

## AccountManager

**Systémová služba pro evidenci účtů a zprostředkování tokenů.** Account obsahuje jméno a typ účtu.

```kotlin
val manager = AccountManager.get(context)
val type = "cz.example.notes.account"
val accounts = manager.getAccountsByType(type)
```

- Zařízení může mít více účtů stejného typu.
- Různé typy obsluhují různí autentikátoři.
- Účty lze integrovat do systémového nastavení.
- Android omezuje viditelnost a citlivé operace. Výpis není volný přístup ke všem účtům.
- Znalost jména účtu nedává automaticky právo použít jeho token.

## Authenticator a získání tokenu

**Authenticator zná postup pro konkrétní typ účtu a jeho server.**

```text
Klient → AccountManager → cache
                       → Authenticator → server / přihlašovací UI
Klient ← token / chyba / požadavek na interakci uživatele
```

Klient zavolá `getAuthToken(account, tokenType, ...)`. AccountManager může použít cache nebo požádat autentikátor o obnovu či přihlášení.

- Operace může být asynchronní a vyžadovat UI.
- Čekáním nesmím blokovat main thread.
- Typ tokenu vyjadřuje konkrétní druh přístupu.
- Neplatný token lze vyřadit přes `invalidateAuthToken` a vyžádat nový.
- Obnovu omezím počtem pokusů. Existující Account neznamená stále platné přihlášení.

## Vlastní typ účtu

1. **AbstractAccountAuthenticator** - implementace například addAccount a getAuthToken.
2. **Služba** - vystaví jeho Binder systému.
3. **XML metadata + manifest** - typ účtu, název, ikona a propojení se službou.
4. **Přihlašovací Activity** - interakce a předání výsledku.

Po ověření lze podle oprávnění použít `addAccountExplicitly` a `setAuthToken`. AccountType musí být stejný v deklaraci i kódu. O přístupu ke vzdálenému API dál rozhoduje server.

## Keystore a Credential Manager

**Android Keystore** spravuje kryptografické klíče. Token mohu uložit šifrovaný mimo Keystore a klíč nechat v něm. Běžné preferences ani DataStore automaticky nešifrují.

Hardwarová ochrana závisí na zařízení a parametrech klíče. Viz [Keystore](https://developer.android.com/privacy-and-security/keystore).

**Credential Manager** sjednocuje předání hesel, passkeys a federovaných přihlašovacích údajů aplikaci. **AccountManager** integruje systémové účty a jejich autentikátory. Volím podle toho, jakou integraci potřebuji.

## Otázky k procvičení

1. Jak se liší identifikace, autentizace a autorizace na příkladu práce s dokumentem?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Identifikace je tvrzení, za koho se vydávám, například uživatelské jméno. Autentizace ověří toto tvrzení, například heslem. Autorizace rozhodne, zda daná identita smí provést konkrétní akci. Přihlášený uživatel tak může upravit vlastní dokument, ale nemusí mít právo upravit cizí.</p>
   </details>

2. Jak spolupracují AccountManager a Authenticator při získání tokenu a proč existující Account nezaručuje platné přihlášení?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Klient požádá AccountManager o token pro účet a účel. AccountManager může použít cache nebo oslovit Authenticator, který zná přihlášení a obnovu pro daný typ účtu. Položka Account může existovat i po vypršení či odmítnutí tokenu; může být potřeba obnova nebo nové přihlášení.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 13, str. 4–23, 34. Doplňující upřesnění Keystore: odkazovaná oficiální dokumentace.

[↑ Na začátek](33%20-%20Autentizace%20a%20AccountManager.md#33-autentizace-z%C3%A1kladn%C3%AD-pojmy-accountmanager)

[← 32 - Implementace widgetu](32%20-%20Implementace%20widgetu.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [34 - Autentizace s externími systémy →](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md)
