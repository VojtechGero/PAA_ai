# Otázka 34

[← Otázky 31–33](31-33%20-%20Implementace%20widgetu%2C%20AccountManager%2C%20extern%C3%AD%20p%C5%99ihl%C3%A1%C5%A1en%C3%AD.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md)

Každá otázka má vlastní výklad. Čísla odpovídají pořadí ve zkouškovém zadání. Ukázky jsou zkrácené a vynechávají importy nebo okolní projekt.

- [34. Autentizace, biometrické ověření, varianty a implementace](34%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md#ot%C3%A1zka-34-autentizace-biometrick%C3%A9-ov%C4%9B%C5%99en%C3%AD-varianty-a-implementace)

---

## Otázka 34: Autentizace, biometrické ověření, varianty a implementace

**Biometrické ověření** používá například otisk prstu nebo obličej. Aplikace požádá systém o ověření a dostane výsledek; nezískává samotnou biometrickou šablonu. Pro implementaci slouží **AndroidX Biometric** a systémový dialog **BiometricPrompt**.

### Varianty

Rozlišují se **silné biometrické prostředky** (`BIOMETRIC_STRONG`) a **slabší prostředky** (`BIOMETRIC_WEAK`) podle bezpečnostní třídy. Volba `DEVICE_CREDENTIAL` umožňuje ověření zámkem zařízení, například PINem; sama není biometrií. Podporované kombinace závisí na verzi systému.

### Postup implementace

1. Přidat potřebnou knihovnu a manifestové oprávnění `USE_BIOMETRIC`.
2. Přes `BiometricManager.canAuthenticate(...)` ověřit dostupnost požadovaného způsobu.
3. Ošetřit chybějící hardware nebo nenastavené ověření.
4. Vytvořit `BiometricPrompt` s callbacky a `PromptInfo` s povolenými autentikátory.
5. Zavolat `authenticate(...)` a zpracovat výsledek.

`onAuthenticationSucceeded` znamená úspěch, `onAuthenticationFailed` neúspěšný pokus a `onAuthenticationError` ukončující chybu nebo zrušení. Pro kryptografickou operaci lze využít **CryptoObject** propojený s klíčem vyžadujícím ověření.

### Rozsah ověření

Lokální biometrický dialog sám o sobě nevytváří přihlášení k serverovému účtu. Typicky chrání opětovné otevření aplikace nebo použití lokálního klíče; vzdálená služba má vlastní ověřovací protokol.

### Výsledek dialogu a kryptografická ochrana

Neúspěšně rozpoznaný prst není automaticky konec celé relace: `onAuthenticationFailed` umožňuje zpracovat pokus, zatímco `onAuthenticationError` označuje ukončující problém nebo zrušení. Po chybě proto nesmíme odemknout obsah jen proto, že už se dialog nezobrazuje.

Pro silnější vazbu na chráněnou operaci může aplikace použít klíč v **Android Keystore**, jehož použití vyžaduje ověření, a předat odpovídající **CryptoObject** do BiometricPrompt. Po úspěchu provede právě povolenou kryptografickou operaci, například dešifrování. Pouhé uložení booleanu `authenticated = true` stejnou vazbu na použití klíče nevytváří. Podporované kryptografické objekty a podmínky shrnuje [API CryptoObject](https://developer.android.com/reference/androidx/biometric/BiometricPrompt.CryptoObject).

Konkrétní biometrická modalita musí splňovat požadovanou bezpečnostní třídu; samotné označení „obličej“ nebo „otisk“ neurčuje všechny bezpečnostní vlastnosti. Ověření schopností přes BiometricManager proto předchází nabídce operace a aplikace musí umět vysvětlit, co má uživatel nastavit, pokud požadovaný způsob není dostupný.

**Zkus si odpovědět:** Co aplikace dostane po úspěšném BiometricPrompt a proč to není heslo k serveru?

*Kontext v prezentacích: PDF 1, str. 10 uvádí biometrické možnosti zařízení. Implementaci a callbacky doplňuje [biometrický dialog](https://developer.android.com/identity/sign-in/biometric-auth) a [CryptoObject](https://developer.android.com/reference/androidx/biometric/BiometricPrompt.CryptoObject); postup implementace v dodaných PDF není rozvedený.*

[↑ Obsah tohoto souboru](34%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md#ot%C3%A1zka-34)

---

[← Otázky 31–33](31-33%20-%20Implementace%20widgetu%2C%20AccountManager%2C%20extern%C3%AD%20p%C5%99ihl%C3%A1%C5%A1en%C3%AD.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md)
