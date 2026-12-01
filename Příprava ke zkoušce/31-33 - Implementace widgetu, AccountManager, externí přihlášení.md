# Otázky 31–33

[← Otázky 28–30](28-30%20-%20Retrofit%2C%20senzory%2C%20widgety.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 34 →](34%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md)

Každá otázka má vlastní výklad. Čísla odpovídají pořadí ve zkouškovém zadání. Ukázky jsou zkrácené a vynechávají importy nebo okolní projekt.

- [31. Widgety, kroky potřebné pro implementaci](31-33%20-%20Implementace%20widgetu%2C%20AccountManager%2C%20extern%C3%AD%20p%C5%99ihl%C3%A1%C5%A1en%C3%AD.md#ot%C3%A1zka-31-widgety-kroky-pot%C5%99ebn%C3%A9-pro-implementaci)
- [32. Autentizace, základní pojmy, AccountManager](31-33%20-%20Implementace%20widgetu%2C%20AccountManager%2C%20extern%C3%AD%20p%C5%99ihl%C3%A1%C5%A1en%C3%AD.md#ot%C3%A1zka-32-autentizace-z%C3%A1kladn%C3%AD-pojmy-accountmanager)
- [33. Autentizace, spolupráce s externími systémy](31-33%20-%20Implementace%20widgetu%2C%20AccountManager%2C%20extern%C3%AD%20p%C5%99ihl%C3%A1%C5%A1en%C3%AD.md#ot%C3%A1zka-33-autentizace-spolupr%C3%A1ce-s-extern%C3%ADmi-syst%C3%A9my)

---

## Otázka 31: Widgety, kroky potřebné pro implementaci

Klasický app widget propojuje **rozvržení, metadata, receiver a systémovou aktualizaci**. Hostitelský launcher zobrazí obsah, který mu aplikace poskytne přes RemoteViews.

### Postup implementace

1. V `res/layout` vytvořit vzhled z prvků podporovaných RemoteViews.
2. V `res/xml` vytvořit **AppWidgetProviderInfo** s rozměry, odkazem na layout a nastavením aktualizací.
3. Implementovat **AppWidgetProvider**, potomka BroadcastReceiveru, zejména metodu `onUpdate`.
4. V manifestu deklarovat `<receiver>` s filtrem `android.appwidget.action.APPWIDGET_UPDATE` a metadata odkazem na konfigurační XML.
5. Pro každé `appWidgetId` připravit RemoteViews a zavolat `AppWidgetManager.updateAppWidget`.
6. Kliknutí propojit s **PendingIntent**, například pro otevření detailu.

```kotlin
val views = RemoteViews(context.packageName, R.layout.widget_note)
views.setTextViewText(R.id.title, "Dnešní úkoly")
appWidgetManager.updateAppWidget(appWidgetId, views)
```

Ukázka předpokládá existující layout, ID a instanci správce. Každá instance widgetu má vlastní identifikátor; uloženou konfiguraci je potřeba vázat na něj.

### Životní události a aktualizace

`onEnabled` reaguje na první instanci, `onDeleted` na odstranění konkrétní instance a `onDisabled` na odstranění poslední. Dlouhá práce nepatří do callbacku receiveru.

**Zkus si odpovědět:** Jaké soubory a deklarace musí existovat, aby launcher widget vůbec nabídl?

*Doplňující výklad podle [vytvoření widgetu](https://developer.android.com/develop/ui/views/appwidgets). Pravidelné aktualizace mají [systémová omezení](https://developer.android.com/develop/ui/views/appwidgets/advanced): `updatePeriodMillis` nepodporuje interval kratší než 30 minut, nula pravidelné aktualizace vypne. [Jetpack Glance](https://developer.android.com/develop/ui/compose/glance) nabízí Kotlin API ve stylu Compose pro widgety.*

[↑ Obsah tohoto souboru](31-33%20-%20Implementace%20widgetu%2C%20AccountManager%2C%20extern%C3%AD%20p%C5%99ihl%C3%A1%C5%A1en%C3%AD.md#ot%C3%A1zky-3133)

---

## Otázka 32: Autentizace, základní pojmy, AccountManager

**Identifikace** říká, za koho se uživatel vydává. **Autentizace** ověřuje jeho identitu, **autorizace** určuje povolené operace. Přihlašovací údaj může být něco, co uživatel zná, vlastní nebo čím je. **Token** představuje údaj používaný pro přístup; nemusí být heslem.

### AccountManager

**AccountManager** zpřístupňuje centrální registr účtů v Androidu. Účet reprezentuje objekt `Account` se jménem a typem. Pro jednotlivé typy účtů pracuje správce s odpovídajícím **authenticatorem**, který řeší konkrétní autentizační postup.

```kotlin
val manager = AccountManager.get(context)
val accounts = manager.getAccountsByType("cz.example.account")
```

Aplikace vidí jen účty, ke kterým má podle systémových pravidel přístup. Důležité operace zahrnují `addAccount`, `getAuthToken` a `invalidateAuthToken`. Získání tokenu může vyžadovat interakci s uživatelem. Vlastní typ účtu vyžaduje implementaci a registraci authenticatoru.

AccountManager sjednocuje správu účtů a získávání přístupových údajů; sám nepředstavuje server, který ověří uživatele libovolné služby. Podrobnosti této integrace popisuje [API AccountManager](https://developer.android.com/reference/android/accounts/AccountManager).

### Přihlašování do aplikace

Pro nové přihlašovací toky Android nabízí **Credential Manager**, který sjednocuje práci s hesly, passkeys a federovaným přihlášením. AccountManager a Credential Manager mají odlišné role: systémový registr účtů oproti výměně přihlašovacích údajů pro aplikaci. Viz [Credential Manager](https://developer.android.com/identity/credential-manager).

**Zkus si odpovědět:** Proč úspěšná autentizace ještě neznamená oprávnění smazat libovolný záznam?

*Doplňující výklad z uvedené oficiální dokumentace; dodané prezentace tento okruh nepokrývají.*

[↑ Obsah tohoto souboru](31-33%20-%20Implementace%20widgetu%2C%20AccountManager%2C%20extern%C3%AD%20p%C5%99ihl%C3%A1%C5%A1en%C3%AD.md#ot%C3%A1zky-3133)

---

## Otázka 33: Autentizace, spolupráce s externími systémy

Externí přihlášení umožňuje využít identitu ověřenou poskytovatelem, například firemním identity serverem. Aplikace přebírá výsledek standardizovaného toku, místo aby sama sbírala heslo k cizímu účtu.

### OAuth 2.0 a OpenID Connect

**OAuth 2.0** řeší delegované oprávnění k prostředkům. **OpenID Connect (OIDC)** nad ním přidává ověření identity uživatele a **ID token**. **Access token** slouží k přístupu k API, **refresh token** může sloužit k získání nového access tokenu. ID token se neposílá libovolnému API jako náhrada jeho access tokenu. Význam identity a tokenů vychází z [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html).

### Typický mobilní tok

1. Aplikace vytvoří přihlašovací požadavek a parametry **PKCE**.
2. Otevře přihlášení u poskytovatele v externím uživatelském agentu, typicky prohlížeči nebo Custom Tab.
3. Uživatel se ověří u poskytovatele.
4. Registrovaný redirect vrátí aplikaci autorizační kód.
5. Klient vymění kód spolu s PKCE verifierem za tokeny.
6. Access token použije pro odpovídající API.

PKCE brání zneužití zachyceného autorizačního kódu jiným klientem. Nativní aplikace je veřejný klient a nelze v ní bezpečně skrýt univerzální client secret. Doporučený tok a použití externího prohlížeče popisuje [RFC 8252](https://www.rfc-editor.org/rfc/rfc8252).

**Zkus si odpovědět:** Jakou roli má PKCE a čím se liší access token od ID tokenu?

*Doplňující výklad z uvedených specifikací; dodané prezentace tento okruh nepokrývají.*

[↑ Obsah tohoto souboru](31-33%20-%20Implementace%20widgetu%2C%20AccountManager%2C%20extern%C3%AD%20p%C5%99ihl%C3%A1%C5%A1en%C3%AD.md#ot%C3%A1zky-3133)

---

[← Otázky 28–30](28-30%20-%20Retrofit%2C%20senzory%2C%20widgety.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 34 →](34%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md)
