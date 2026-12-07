# 35. Autentizace, biometrické ověření, varianty a implementace

[← 34 - Autentizace s externími systémy](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md)

**Předtermín:** Tento okruh je podle aktuálního zadání vynechaný (otázky 31–35).

**Biometrie ověřuje uživatele podle fyzických znaků**, například otisku prstu nebo obličeje. V aplikaci typicky umožní znovu otevřít chráněný obsah či použít klíč. Není to automaticky přihlášení k serverovému účtu: lokální rozpoznání a serverová autentizace jsou dvě navazující, ale samostatné věci.

## Obsah

- [Co vidí aplikace a jaké jsou varianty](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md#co-vid%C3%AD-aplikace-a-jak%C3%A9-jsou-varianty)
- [Kontrola dostupnosti před zobrazením dialogu](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md#kontrola-dostupnosti-p%C5%99ed-zobrazen%C3%ADm-dialogu)
- [BiometricPrompt a callbacky](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md#biometricprompt-a-callbacky)
- [CryptoObject a klíč v Keystore](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md#cryptoobject-a-kl%C3%AD%C4%8D-v-keystore)
- [První aktivace a následné odemknutí](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md#prvn%C3%AD-aktivace-a-n%C3%A1sledn%C3%A9-odemknut%C3%AD)
- [Otázky k procvičení](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md#zdroje)

## Co vidí aplikace a jaké jsou varianty

Systém zajišťuje porovnání s uloženou biometrickou šablonou. Aplikace používající **BiometricPrompt** dostane výsledek, případně prostředek ke kryptografické operaci, nikoli databázi otisků nebo obraz biometrické šablony. Biometrie je pravděpodobnostní metoda: může neoprávněného uživatele přijmout nebo oprávněného odmítnout. Tyto chyby se vyjadřují například mírami FAR a FRR.

Android rozlišuje bezpečnostní třídy. **Class 3 / BIOMETRIC_STRONG** umožňuje silnější scénáře včetně autentizačně vázaných kryptografických operací. **Class 2 / BIOMETRIC_WEAK** může stačit pro jiný rozsah lokálního ověření. Pohodlné systémové odemčení Class 1 není stejnou volbou pro aplikace. Samotné označení „obličej“ nerozhoduje o třídě: dvě různé implementace mohou mít různou odolnost.

**DEVICE_CREDENTIAL** znamená ověření zámkem zařízení, například PINem nebo heslem. Není to biometrie, ale může být vhodnou alternativou. Povolené autentikátory musí odpovídat požadované operaci a podpoře konkrétní verze systému.

## Kontrola dostupnosti před zobrazením dialogu

Přidáme AndroidX Biometric a potřebnou manifestovou deklaraci `USE_BIOMETRIC`. Přes `BiometricManager.canAuthenticate(...)` ověříme právě tu kombinaci autentikátorů, kterou chceme povolit. Ošetříme především:

- **Úspěch:** lze nabídnout požadovaný tok ověření.
- **Žádný hardware nebo dočasně nedostupný hardware:** nabídneme jinou cestu.
- **Nic není zaregistrované:** zařízení může podporovat biometrii, ale uživatel ji musí nastavit.
- **Nepodporovaná kombinace či potřebná bezpečnostní aktualizace:** nepředpokládáme, že dialog půjde bezpečně použít.

Dostupnost se může změnit, proto nejde o kontrolu platnou navždy od první instalace. `ACTION_BIOMETRIC_ENROLL` na podporovaných verzích otevře nastavení registrace.

## BiometricPrompt a callbacky

Prompt vytváříme s vhodnou Activity či Fragmentem, executorem pro callbacky a `PromptInfo`. Zkrácená varianta požadující silnou biometrii:

```kotlin
val callback = object : BiometricPrompt.AuthenticationCallback() {
    override fun onAuthenticationSucceeded(result: BiometricPrompt.AuthenticationResult) {
        unlockLocalScreen()
    }
    override fun onAuthenticationFailed() {
        // Pokus nebyl rozpoznán; dialog může pokračovat.
    }
    override fun onAuthenticationError(code: Int, message: CharSequence) {
        showAlternativeLogin()
    }
}
val prompt = BiometricPrompt(this, ContextCompat.getMainExecutor(this), callback)
val info = BiometricPrompt.PromptInfo.Builder()
    .setTitle("Odemknout poznámky")
    .setAllowedAuthenticators(BiometricManager.Authenticators.BIOMETRIC_STRONG)
    .setNegativeButtonText("Použít jiné přihlášení")
    .build()
prompt.authenticate(info)
```

Ukázka předpokládá hostitele vhodného pro AndroidX Biometric. **Neúspěšný pokus není totéž co ukončující chyba.** Zrušení uživatelem také není úspěch a nemá vyvolat násilné opakované otevírání promptu. U chyb typu lockout vysvětlíme stav a nabídneme odpovídající alternativu.

Pokud `PromptInfo` povolí `DEVICE_CREDENTIAL`, nekombinuje se to současně s vlastním negative button textem. Například `BIOMETRIC_STRONG or DEVICE_CREDENTIAL` také není stejným způsobem podporováno na všech starších verzích. Konfiguraci je nutné přizpůsobit podporovanému rozsahu, ne pouze zkopírovat novou ukázku bez podmínky. Viz [oficiální pravidla promptu](https://developer.android.com/identity/sign-in/biometric-auth).

## CryptoObject a klíč v Keystore

Pouhé `unlockLocalScreen()` mění aplikační logiku. Pro ochranu samotných šifrovaných dat můžeme mít v **Android Keystore** klíč s požadavkem na ověření uživatele. Připravíme odpovídající `Cipher` a předáme ho jako **BiometricPrompt.CryptoObject**. Po úspěchu použijeme autorizovaný cipher například k dešifrování tokenu.

Bez platného oprávnění k použití klíče pak nestačí změnit obyčejnou proměnnou `authenticated`. Parametry klíče a povolené autentikátory promptu musí být kompatibilní. Podle politiky se může vyžadovat ověření pro každou operaci nebo v určitém intervalu. Nejde o obecnou záruku bezpečnosti veškerého kódu na kompromitovaném zařízení, ale o konkrétní vazbu přístupu ke klíči na systémové ověření.

## První aktivace a následné odemknutí

Při první aktivaci se uživatel přihlásí k serveru běžným způsobem a aplikace získá token. Vytvoří klíč s vhodnými pravidly, po autorizované operaci uloží **šifrovaný token a potřebné parametry, například IV**. Samotný kryptografický klíč zůstane spravovaný Keystore.

Při dalším spuštění načte šifrovaný obsah, požádá o ověření, dešifruje potřebný údaj a podle serverového protokolu například obnoví access token. Biometrie tím zpřístupnila lokální prostředek; server stále rozhoduje, zda token platí a co s ním lze provést.

Změna biometrické registrace může podle nastavení klíč zneplatnit. **KeyPermanentlyInvalidatedException** není jen špatně přiložený prst: je potřeba obnovit vazbu po novém oprávněném přihlášení. Obdobně počítáme se ztrátou lokálních dat, chybějícím hardwarem a zrušením. Alternativní cesta nesmí obejít bezpečnost chráněné operace; například má znovu ověřit účet a založit novou lokální konfiguraci.

## Otázky k procvičení

Proč úspěšný prompt sám nepřihlásí uživatele k serveru? Co přidává CryptoObject oproti booleanu? Jak se liší nerozpoznaný pokus, lockout a trvale zneplatněný klíč?

## Zdroje

Hlavní zdroj: PDF 13, str. 10–11, 39–47. Upřesnění kompatibility promptu: odkazovaná oficiální dokumentace.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md#35-autentizace-biometrick%C3%A9-ov%C4%9B%C5%99en%C3%AD-varianty-a-implementace)

[← 34 - Autentizace s externími systémy](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md)
