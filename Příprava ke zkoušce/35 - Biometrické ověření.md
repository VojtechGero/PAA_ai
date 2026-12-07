# 35. Autentizace, biometrické ověření, varianty a implementace

[← 34 - Autentizace s externími systémy](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md)

**Mimo předtermín** - podle zadání se otázky 31–35 na předtermínu nezkouší.

## Obsah

- [Biometrické ověření](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md#biometrick%C3%A9-ov%C4%9B%C5%99en%C3%AD)
- [Co zajišťuje systém](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md#co-zaji%C5%A1%C5%A5uje-syst%C3%A9m)
- [Varianty a síla ověření](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md#varianty-a-s%C3%ADla-ov%C4%9B%C5%99en%C3%AD)
- [Kontrola dostupnosti](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md#kontrola-dostupnosti)
- [BiometricPrompt](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md#biometricprompt)
- [Kompatibilita promptu](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md#kompatibilita-promptu)
- [CryptoObject a Keystore](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md#cryptoobject-a-keystore)
- [První aktivace a další odemknutí](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md#prvn%C3%AD-aktivace-a-dal%C5%A1%C3%AD-odemknut%C3%AD)
- [Zneplatněný klíč a náhradní cesta](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md#zneplatn%C4%9Bn%C3%BD-kl%C3%AD%C4%8D-a-n%C3%A1hradn%C3%AD-cesta)
- [Otázky k procvičení](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md#zdroje)

## Biometrické ověření

**Ověření podle fyzických znaků**, například otisku prstu nebo obličeje. V aplikaci typicky odemkne obsah nebo umožní použít kryptografický klíč.

Lokální biometrie a přihlášení k serverovému účtu jsou samostatné kroky. Server stále rozhoduje o platnosti tokenu a přístupu k API.

## Co zajišťuje systém

Systém porovná měření s uloženou biometrickou šablonou. Aplikace přes **BiometricPrompt** dostane výsledek, případně prostředek ke kryptografické operaci. Nedostává databázi otisků ani biometrickou šablonu.

Biometrie může chybně přijmout cizího uživatele nebo odmítnout správného. Tyto chyby popisují například FAR (chybné přijetí) a FRR (chybné odmítnutí).

## Varianty a síla ověření

- **Class 3 / BIOMETRIC_STRONG** - silnější scénáře, včetně autentizačně vázaných kryptografických operací.
- **Class 2 / BIOMETRIC_WEAK** - slabší úroveň pro odpovídající lokální použití.
- **Class 1** - pohodlné systémové odemčení, není stejnou volbou pro aplikace.
- **DEVICE_CREDENTIAL** - zámek zařízení, například PIN nebo heslo; alternativa k biometrickému ověření.

„Obličej“ sám neurčuje bezpečnostní třídu. Dvě implementace mohou mít jinou odolnost. Povolené autentikátory musí odpovídat požadované operaci i verzi systému.

## Kontrola dostupnosti

Přidám AndroidX Biometric a manifestovou deklaraci **USE_BIOMETRIC**. Přes **`canAuthenticate(...)`** ověřím přesně tu kombinaci, kterou chci nabídnout.

Ošetřím:

- Úspěch - požadovaný tok lze použít.
- Chybějící nebo dočasně nedostupný hardware - jiná cesta.
- Nic není zaregistrováno - uživatel musí nejprve nastavit biometrii.
- Nepodporovaná kombinace nebo potřebná aktualizace - nepředpokládám funkční ověření.

Dostupnost se může změnit. **ACTION_BIOMETRIC_ENROLL** na podporovaných verzích otevře registraci v nastavení.

## BiometricPrompt

Prompt potřebuje vhodnou Activity / Fragment, executor callbacků a PromptInfo.

```kotlin
val callback = object : BiometricPrompt.AuthenticationCallback() {
    override fun onAuthenticationSucceeded(result: BiometricPrompt.AuthenticationResult) {
        unlockLocalScreen()
    }
    override fun onAuthenticationFailed() {
        // Nerozpoznaný pokus; dialog může pokračovat.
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

Ukázka předpokládá vhodného hostitele pro AndroidX Biometric.

- **Succeeded** - úspěšné ověření.
- **Failed** - jeden nerozpoznaný pokus; nemusí ukončit celý dialog.
- **Error** - ukončující chyba, například lockout nebo zrušení.

Zrušení není úspěch a nemá vyvolat násilné opakované otevírání promptu. U lockoutu vysvětlím stav a nabídnu odpovídající alternativu.

## Kompatibilita promptu

Při povolení DEVICE_CREDENTIAL nekombinuju vlastní negative button text. Některé kombinace autentikátorů také nejsou stejně podporované na starších verzích.

Nastavení přizpůsobím podporovanému rozsahu systému. Viz [oficiální pravidla promptu](https://developer.android.com/identity/sign-in/biometric-auth).

## CryptoObject a Keystore

Obyčejné `unlockLocalScreen()` změní aplikační logiku. Pro ochranu samotných dat použiju **klíč v Android Keystore s požadavkem na ověření uživatele**.

1. Připravit odpovídající Cipher.
2. Předat ho jako BiometricPrompt.CryptoObject.
3. Po úspěchu použít autorizovaný cipher, například k dešifrování tokenu.

Změna booleanu `authenticated` tím sama nestačí k použití chráněného klíče. Parametry klíče a povolené autentikátory musí být kompatibilní. Ověření lze podle politiky vyžadovat pro operaci nebo v určitém intervalu.

## První aktivace a další odemknutí

**Poprvé:** běžné přihlášení k účtu → získání tokenu → vytvoření klíče → autorizované šifrování → uložit šifrovaný token a potřebné parametry, například IV. Klíč spravuje Keystore.

**Příště:** načíst šifrovaný obsah → biometrický prompt → dešifrovat → použít token, případně obnovit přístup podle serverového protokolu.

## Zneplatněný klíč a náhradní cesta

Změna biometrické registrace může podle nastavení klíč zneplatnit. **KeyPermanentlyInvalidatedException** znamená problém s platností klíče, ne jen špatně přiložený prst.

Je potřeba nové oprávněné přihlášení a obnovení lokální konfigurace. Náhradní cesta musí znovu ověřit účet; nemá obejít ochranu chráněných dat. Počítám také se ztrátou lokálních dat, chybějícím hardwarem a zrušením uživatelem.

## Otázky k procvičení

1. Jak se liší nerozpoznaný pokus, ukončující chyba a úspěch v callbackách BiometricPrompt?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p><code>onAuthenticationFailed</code> znamená jeden nerozpoznaný pokus a dialog může pokračovat. <code>onAuthenticationError</code> oznamuje ukončující chybu nebo zrušení, například lockout. <code>onAuthenticationSucceeded</code> znamená úspěch. Zrušení není úspěšné ověření a nemá vést k násilnému znovuotevření dialogu.</p>
   </details>

2. Co přidává CryptoObject s klíčem v Keystore oproti pouhému booleanu a co uděláš po trvalém zneplatnění klíče?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>CryptoObject propojí systémové ověření s použitím konkrétní kryptografické operace a klíče vyžadujícího autentizaci. Pouhá změna booleanu tak neumožní dešifrovat chráněná data. Při trvale zneplatněném klíči obnovím lokální konfiguraci až po novém oprávněném přihlášení; náhradní cesta nesmí ochranu obejít.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 13, str. 10–11, 39–47. Upřesnění kompatibility promptu: odkazovaná oficiální dokumentace.

[↑ Na začátek](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md#35-autentizace-biometrick%C3%A9-ov%C4%9B%C5%99en%C3%AD-varianty-a-implementace)

[← 34 - Autentizace s externími systémy](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md)
