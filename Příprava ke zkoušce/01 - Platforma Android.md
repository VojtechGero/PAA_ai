# 01. Platforma Android, verze, architektura, nástroje pro vývoj

[Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [02 - Komponenty manifest a oprávnění →](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md)

Android je operační systém pro mobilní a další zařízení postavený na linuxovém jádře. Otevřený základ se jmenuje **AOSP**. Služby Google a Obchod Play tvoří další vrstvu, kterou zařízení s Androidem nemusí obsahovat. Pro vývoj je důležitá **fragmentace**: aplikace poběží na různých verzích systému, displejích i hardwaru.

## Obsah

- [Verze systému a kompatibilita aplikace](01%20-%20Platforma%20Android.md#verze-syst%C3%A9mu-a-kompatibilita-aplikace)
- [Architektura od hardwaru k aplikaci](01%20-%20Platforma%20Android.md#architektura-od-hardwaru-k-aplikaci)
- [Vývojové nástroje](01%20-%20Platforma%20Android.md#v%C3%BDvojov%C3%A9-n%C3%A1stroje)
- [Co z architektury plyne pro vývoj](01%20-%20Platforma%20Android.md#co-z-architektury-plyne-pro-v%C3%BDvoj)
- [Příklad rozhodování o kompatibilitě](01%20-%20Platforma%20Android.md#p%C5%99%C3%ADklad-rozhodov%C3%A1n%C3%AD-o-kompatibilit%C4%9B)
- [Otázky k procvičení](01%20-%20Platforma%20Android.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](01%20-%20Platforma%20Android.md#zdroje)

## Verze systému a kompatibilita aplikace

Verzi dostupného systémového API vyjadřuje **API level**. Například Android 13 má API 33 a Android 14 API 34. V nastavení projektu rozlišujeme:

| Nastavení | Význam |
| --- | --- |
| `minSdk` | Nejnižší API, na kterém lze aplikaci instalovat. |
| `compileSdk` | API použité při překladu; určuje, které systémové symboly zná překladač. |
| `targetSdk` | API, pro jehož chování je aplikace připravená; ovlivňuje pravidla kompatibility. |

Vyšší `compileSdk` nedodá novou funkci starému telefonu. Její dostupnost musím ověřit za běhu nebo použít kompatibilní řešení. `targetSdk` neomezuje nejvyšší verzi systému, na které aplikace poběží.

## Architektura od hardwaru k aplikaci

1. **Linux Kernel** zajišťuje procesy, paměť, ovladače a základ zabezpečení.
2. **HAL** sjednocuje přístup k hardwaru různých výrobců.
3. **Nativní knihovny a Android Runtime (ART)** poskytují například SQLite, grafiku a běhové prostředí aplikací. ART nahradil starší Dalvik.
4. **Application Framework** zpřístupňuje služby systému: aktivity, resources, notifikace nebo správu senzorů.
5. **Aplikace** tyto služby používají přes API.

Aplikace běžně běží pod vlastním UID v sandboxu. **Zygote** je předem připravený proces, ze kterého vznikají procesy aplikací.

## Vývojové nástroje

**Android Studio** obsahuje editor, debugger, Logcat a profilery. **SDK** dodává platformní API a nástroje, **Gradle** řídí sestavení a závislosti. **ADB** propojuje počítač se zařízením pro instalaci, logy a shell. Emulátor používá konfiguraci virtuálního zařízení **AVD**.

**APK** je instalační balíček; **AAB** slouží k distribuci, ze které se vytvářejí vhodná APK. `versionCode` je interní číslo vydání, `versionName` označení zobrazované uživateli.

## Co z architektury plyne pro vývoj

Mobil má omezenou baterii, paměť a možnost chlazení. Dlouhodobá maximální zátěž vede k zahřívání a omezení výkonu; síť se může kdykoli přerušit. Proto nestačí ověřit, že aplikace funguje na rychlém emulátoru: potřebujeme zkoušet i slabší zařízení, různé displeje a návrat po ukončení procesu. HAL vývojáři umožňuje používat stejné API nad různým hardwarem, ale nezaručuje přítomnost každého senzoru.

Při vývoji rozlišujeme **chybu programu**, kterou hledáme debuggerem a Logcatem, a **výkonnostní problém**, který měříme profilerem. `adb devices` ověří spojení se zařízením, `adb install app.apk` instaluje balíček a `adb logcat` zobrazí logy.

Vydání aplikace zahrnuje sestavení, **digitální podpis** a distribuci. Podpis umožňuje ověřit původ a návaznost aktualizací. Oproti úpravě webu uživatel získá nový kód až instalací aktualizace; starší klienti proto musí umět rozumně spolupracovat se serverem i po jeho změně.

## Příklad rozhodování o kompatibilitě

Představ si projekt s `minSdk = 24`, `compileSdk = 34` a `targetSdk = 34`. Lze ho nainstalovat na zařízení s API 24 a vyšším. Překladač zná symboly API 34, ale telefon s API 24 je nemusí obsahovat. Chceme-li použít funkci zavedenou později, potřebujeme kontrolu verze nebo kompatibilní knihovnu. AndroidX dokáže některé funkce doplnit či sjednotit; nedokáže dodat telefonu neexistující hardware nebo všechny nové systémové schopnosti.

`targetSdk` navíc oznamuje systému, s jakými pravidly aplikace počítá. Zvýšení targetu proto není jen změna čísla při překladu: je potřeba ověřit dopad na oprávnění, práci na pozadí a další chování. Tato nastavení nesouvisejí s pořadím vydání aplikace vyjádřeným `versionCode`.

Při ústní odpovědi je vhodné propojit vrstvy systému s konkrétní akcí: aplikace požádá framework o senzor, framework využije systémové služby a HAL a výrobce dodá implementaci pro konkrétní čip. Vývojář používá stejné vysokoúrovňové API, přesto musí zjistit dostupnost a vlastnosti zařízení.

## Otázky k procvičení

Proč aplikace přeložená proti novému SDK nemusí umět použít nové API na starém telefonu?

## Zdroje

Hlavní zdroj: PDF 1, str. 5–34.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](01%20-%20Platforma%20Android.md#01-platforma-android-verze-architektura-n%C3%A1stroje-pro-v%C3%BDvoj)

[Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [02 - Komponenty manifest a oprávnění →](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md)
