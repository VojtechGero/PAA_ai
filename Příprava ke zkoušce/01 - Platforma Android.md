# 01. Platforma Android, verze, architektura, nástroje pro vývoj

[Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [02 - Komponenty manifest a oprávnění →](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md)

## Obsah

- [Android](01%20-%20Platforma%20Android.md#android)
- [Verze a API level](01%20-%20Platforma%20Android.md#verze-a-api-level)
- [Architektura Androidu](01%20-%20Platforma%20Android.md#architektura-androidu)
- [Procesy a zabezpečení](01%20-%20Platforma%20Android.md#procesy-a-zabezpe%C4%8Den%C3%AD)
- [Nástroje pro vývoj](01%20-%20Platforma%20Android.md#n%C3%A1stroje-pro-v%C3%BDvoj)
- [Sestavení a distribuce](01%20-%20Platforma%20Android.md#sestaven%C3%AD-a-distribuce)
- [Otázky k procvičení](01%20-%20Platforma%20Android.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](01%20-%20Platforma%20Android.md#zdroje)

## Android

**Operační systém postavený na linuxovém jádře.** Používá se v telefonech, tabletech a dalších zařízeních.

- **AOSP** (Android Open Source Project) - otevřený základ Androidu.
- **Google služby a Google Play** - další software; zařízení s Androidem je nemusí obsahovat.
- **Fragmentace** - různé verze systému, displeje a hardware. Aplikace se musí přizpůsobit tomu, na čem běží.

## Verze a API level

**API level = číslo verze systémového rozhraní.** Říká, které funkce Android nabízí. Například Android 13 má API 33, Android 14 API 34.

- **`minSdk`** - nejnižší podporované API. Starší zařízení aplikaci nenainstaluje.
- **`compileSdk`** - API použité při překladu. Určuje, které třídy a metody zná překladač.
- **`targetSdk`** - verze API, pro jejíž pravidla je aplikace připravená. Ovlivňuje například chování oprávnění.

Příklad: `minSdk = 24`, `compileSdk = 34`, `targetSdk = 34`.

- Instalace možná od API 24.
- V kódu můžu použít názvy z API 34, ale starý telefon tyto funkce nemusí mít.
- Před použitím novější funkce ověřím verzi systému nebo použiju kompatibilní řešení.
- `targetSdk` neříká nejvyšší povolenou verzi Androidu.

## Architektura Androidu

Vrstvy od hardwaru k aplikaci:

1. **Linux Kernel** - procesy, paměť, ovladače, zabezpečení.
2. **HAL** (Hardware Abstraction Layer) - společné rozhraní k hardwaru různých výrobců.
3. **Nativní knihovny + ART** - například SQLite, grafika a běhové prostředí aplikací. ART nahradil starší Dalvik.
4. **Application Framework** - systémové služby dostupné aplikacím: Activity, notifikace, resources, senzory.
5. **Aplikace** - vlastní programy používající framework.

Příklad se senzorem: aplikace požádá framework o měření → systém použije HAL → implementace výrobce obslouží konkrétní čip. Stejné API tedy funguje na různých telefonech. Přítomnost senzoru si aplikace musí ověřit.

## Procesy a zabezpečení

- Aplikace běžně dostane vlastní **UID** a běží v **sandboxu** - nemá automatický přístup k datům ostatních aplikací.
- **Zygote** - předem připravený proces, ze kterého vznikají procesy aplikací.
- Proces může systém ukončit kvůli paměti. Důležitá data proto nestačí držet v proměnné.

## Nástroje pro vývoj

- **Android Studio** - IDE, editor, debugger, Logcat, profilery.
- **SDK** - platformní API a vývojové nástroje.
- **Gradle** - sestavení projektu a správa závislostí.
- **ADB** - komunikace počítače se zařízením. `adb devices` vypíše zařízení, `adb install` instaluje APK, `adb logcat` čte logy.
- **Emulátor + AVD** - virtuální zařízení s vybraným systémem a hardwarem.
- **AndroidX** - knihovny pro společné funkce a kompatibilitu. Nedoplní chybějící hardware.

Chybu v programu hledám debuggerem a logy. Pomalou aplikaci zkoumám profilerem - měřím CPU, paměť a další zdroje.

## Sestavení a distribuce

- **APK** - instalační balíček.
- **AAB** - distribuční balíček, ze kterého se připravují APK pro konkrétní zařízení.
- **`versionCode`** - interní číslo vydání.
- **`versionName`** - označení verze pro uživatele.
- **Digitální podpis** - ověření původu a návaznosti aktualizací.

Při testování počítám se slabším hardwarem, výpadkem sítě a omezenou baterií. Nový kód dostane uživatel až aktualizací aplikace, takže server musí počítat i se staršími klienty.

## Otázky k procvičení

1. Co určuje minSdk, compileSdk a targetSdk?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p><code>minSdk</code> určuje nejnižší API, na kterém lze aplikaci instalovat. <code>compileSdk</code> určuje API známé při překladu. <code>targetSdk</code> říká, pro jaká pravidla chování je aplikace připravená; neurčuje nejvyšší povolenou verzi systému.</p>
   </details>

2. Aplikace má compileSdk 34 a běží na API 24. Proč nemůže bez kontroly použít každou funkci z API 34?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Překladač zná API 34, ale telefon s API 24 novější systémové funkce nemusí obsahovat. Před jejich použitím je nutná kontrola verze nebo kompatibilní řešení. Vyšší <code>compileSdk</code> samo nové funkce do starého systému nedoplní.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 1, str. 5–34.

[↑ Na začátek](01%20-%20Platforma%20Android.md#01-platforma-android-verze-architektura-n%C3%A1stroje-pro-v%C3%BDvoj)

[Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [02 - Komponenty manifest a oprávnění →](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md)
