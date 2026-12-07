# 33. Autentizace, základní pojmy, AccountManager

[← 32 - Implementace widgetu](32%20-%20Implementace%20widgetu.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [34 - Autentizace s externími systémy →](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md)

**Předtermín:** Tento okruh je podle aktuálního zadání vynechaný (otázky 31–35).

**Identifikace** sděluje, za koho se uživatel vydává. **Autentizace** ověřuje, že tvrzení o identitě je oprávněné. **Autorizace** rozhoduje, co daná identita smí provést. Uživatel může být úspěšně přihlášený, ale nemusí mít právo smazat cizí dokument. Tyto tři kroky proto nejsou zaměnitelné.

## Obsah

- [Faktory a způsoby ověření](33%20-%20Autentizace%20a%20AccountManager.md#faktory-a-zp%C5%AFsoby-ov%C4%9B%C5%99en%C3%AD)
- [Úloha AccountManageru](33%20-%20Autentizace%20a%20AccountManager.md#%C3%BAloha-accountmanageru)
- [Autentikátor a průchod získání tokenu](33%20-%20Autentizace%20a%20AccountManager.md#autentik%C3%A1tor-a-pr%C5%AFchod-z%C3%ADsk%C3%A1n%C3%AD-tokenu)
- [Vlastní typ účtu v aplikaci](33%20-%20Autentizace%20a%20AccountManager.md#vlastn%C3%AD-typ-%C3%BA%C4%8Dtu-v-aplikaci)
- [Bezpečné uložení a rozdíl proti Credential Manageru](33%20-%20Autentizace%20a%20AccountManager.md#bezpe%C4%8Dn%C3%A9-ulo%C5%BEen%C3%AD-a-rozd%C3%ADl-proti-credential-manageru)
- [Otázky k procvičení](33%20-%20Autentizace%20a%20AccountManager.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](33%20-%20Autentizace%20a%20AccountManager.md#zdroje)

## Faktory a způsoby ověření

Faktor může být něco, co uživatel **zná** (heslo, PIN), **má** (bezpečnostní klíč, zařízení) nebo **čím je** (biometrie). Vícefaktorové ověření kombinuje různé kategorie; heslo plus další PIN jsou stále jen znalostní údaje. Kontext, například známé zařízení, může ovlivňovat hodnocení rizika.

Při práci s API se často po úvodním přihlášení používá token. U serverové session klient předkládá identifikátor relace a server hledá její stav. U přístupového tokenu server ověřuje token podle jeho typu a pravidel; podepsaný JWT lze ověřovat pomocí klíčů, neprůhledný token může vyžadovat dohledání nebo introspekci. **Token neznamená automaticky JWT ani automaticky bezstavový server.**

JWT běžně obsahuje hlavičku, payload s claims a podpis. `sub` označuje subjekt, `iss` vydavatele, `aud` příjemce a `exp` konec platnosti. Dekódování Base64URL zpřístupní obsah, ale neověří podpis. Běžný podepsaný JWT také není tímto podpisem zašifrován. Přečtený claim proto není sám o sobě důvěryhodný důkaz identity.

## Úloha AccountManageru

**AccountManager je systémová služba pro registr účtů a zprostředkování tokenů.** Objekt `Account` obsahuje jméno a **typ účtu**. Jedno zařízení může mít více účtů stejného typu a různé typy mohou obsluhovat různé aplikace. Účet je možné spravovat také v systémovém nastavení.

```kotlin
val manager = AccountManager.get(context)
val accountType = "cz.example.notes.account"
val ownAccounts = manager.getAccountsByType(accountType)
```

Výpis nepředstavuje volný přístup ke všem účtům telefonu. Systém omezuje jejich viditelnost a citlivé operace. Pro volbu účtu lze použít systémový dialog místo předpokladu, že aplikace smí bez souhlasu číst všechny cizí účty. Znalost jména účtu navíc neznamená oprávnění použít jeho token.

## Autentikátor a průchod získání tokenu

**Authenticator** je implementace, která zná postup pro konkrétní typ účtu a jeho server. Klient požádá `getAuthToken(account, tokenType, ...)`. AccountManager může vrátit token z cache; jinak požádá autentikátor. Ten provede obnovu nebo vyžádá přihlášení uživatele a vrátí odpovídající výsledek.

```text
Klient → AccountManager → cache tokenu
                         → Authenticator → server / přihlašovací UI
Klient ← token / chyba / potřebná uživatelská interakce
```

Operace může být asynchronní a vyžadovat UI. Není vhodné blokovat hlavní vlákno čekáním na výsledek. Typ tokenu také vyjadřuje konkrétní druh přístupu; token k jednomu účelu nemusí platit pro všechny služby.

Pokud server odmítne token jako neplatný, lze ho vyřadit ze systémové cache přes `invalidateAuthToken` a vyžádat nový. Opakování musí být omezené, jinak hrozí nekonečný cyklus odmítnutí a obnovy. Položka účtu může nadále existovat, i když její přihlašovací údaje už neplatí.

## Vlastní typ účtu v aplikaci

Integrace má čtyři důležité části:

1. Potomek **AbstractAccountAuthenticator** implementuje například `addAccount` a `getAuthToken`.
2. Služba vystaví jeho Binder systému.
3. XML metadata definují **accountType**, název a ikonu; manifest propojí metadata a službu.
4. Přihlašovací Activity zajistí případnou interakci a předání výsledku původnímu požadavku.

Po úspěšném ověření lze účet vytvořit přes `addAccountExplicitly` a uložit token přes `setAuthToken`, pokud to oprávnění dané aplikace dovolují. Název accountType musí být stejný při deklaraci i při práci s Account. Úložiště účtů je systémová integrace, nikoli server, který sám rozhoduje, zda uživatel smí vstoupit do naší vzdálené služby.

## Bezpečné uložení a rozdíl proti Credential Manageru

Heslo či token v běžném DataStore nejsou automaticky šifrované. **Android Keystore uchovává kryptografické klíče**, jejichž operace mohou mít další podmínky, například ověření uživatele. Token je možné uložit jako šifrovaný obsah mimo Keystore a v Keystore ponechat klíč. Hardwarové zajištění závisí na zařízení, klíči a podporovaných parametrech; není vhodné obecně slibovat, že každý klíč vždy leží v samostatném bezpečnostním čipu. Viz [Android Keystore](https://developer.android.com/privacy-and-security/keystore).

**Credential Manager** má jinou roli: sjednocuje předání hesel, passkeys a federovaných přihlašovacích údajů aplikaci. AccountManager integruje účty a jejich autentikátory do systému. Volba závisí na tom, zda potřebujeme systémový typ účtu, nebo uživatelské přihlášení do konkrétní aplikace.

## Otázky k procvičení

Jak se liší identifikace, autentizace a autorizace? Kdo skutečně zná způsob ověření daného typu účtu? Proč existující Account nemusí znamenat platný token?

## Zdroje

Hlavní zdroj: PDF 13, str. 4–23, 34. Doplňující upřesnění Keystore: odkazovaná oficiální dokumentace.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](33%20-%20Autentizace%20a%20AccountManager.md#33-autentizace-z%C3%A1kladn%C3%AD-pojmy-accountmanager)

[← 32 - Implementace widgetu](32%20-%20Implementace%20widgetu.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [34 - Autentizace s externími systémy →](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md)
