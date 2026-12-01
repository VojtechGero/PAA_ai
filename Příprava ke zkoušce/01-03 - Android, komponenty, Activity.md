# Otázky 1–3

[Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 4–6 →](04-06%20-%20Resources%2C%20UI%2C%20layouty.md)

Každá otázka má vlastní výklad. Čísla odpovídají pořadí ve zkouškovém zadání. Ukázky jsou zkrácené a vynechávají importy nebo okolní projekt.

- [1. Platforma Android, verze, architektura, nástroje pro vývoj](01-03%20-%20Android%2C%20komponenty%2C%20Activity.md#ot%C3%A1zka-01-platforma-android-verze-architektura-n%C3%A1stroje-pro-v%C3%BDvoj)
- [2. Základní komponenty aplikace, manifest, oprávnění](01-03%20-%20Android%2C%20komponenty%2C%20Activity.md#ot%C3%A1zka-02-z%C3%A1kladn%C3%AD-komponenty-aplikace-manifest-opr%C3%A1vn%C4%9Bn%C3%AD)
- [3. Aktivita, životní cyklus, důležité metody k překrytí](01-03%20-%20Android%2C%20komponenty%2C%20Activity.md#ot%C3%A1zka-03-aktivita-%C5%BEivotn%C3%AD-cyklus-d%C5%AFle%C5%BEit%C3%A9-metody-k-p%C5%99ekryt%C3%AD)

---

## Otázka 01: Platforma Android, verze, architektura, nástroje pro vývoj

Android je operační systém pro mobilní a další zařízení postavený na linuxovém jádře. Otevřený základ se jmenuje **AOSP**. Služby Google a Obchod Play tvoří další vrstvu, kterou zařízení s Androidem nemusí obsahovat. Pro vývoj je důležitá **fragmentace**: aplikace poběží na různých verzích systému, displejích i hardwaru.

### Verze systému a kompatibilita aplikace

Verzi dostupného systémového API vyjadřuje **API level**. Například Android 13 má API 33 a Android 14 API 34. V nastavení projektu rozlišujeme:

| Nastavení | Význam |
| --- | --- |
| `minSdk` | Nejnižší API, na kterém lze aplikaci instalovat. |
| `compileSdk` | API použité při překladu; určuje, které systémové symboly zná překladač. |
| `targetSdk` | API, pro jehož chování je aplikace připravená; ovlivňuje pravidla kompatibility. |

Vyšší `compileSdk` nedodá novou funkci starému telefonu. Její dostupnost musím ověřit za běhu nebo použít kompatibilní řešení. `targetSdk` neomezuje nejvyšší verzi systému, na které aplikace poběží.

### Architektura od hardwaru k aplikaci

1. **Linux Kernel** zajišťuje procesy, paměť, ovladače a základ zabezpečení.
2. **HAL** sjednocuje přístup k hardwaru různých výrobců.
3. **Nativní knihovny a Android Runtime (ART)** poskytují například SQLite, grafiku a běhové prostředí aplikací. ART nahradil starší Dalvik.
4. **Application Framework** zpřístupňuje služby systému: aktivity, resources, notifikace nebo správu senzorů.
5. **Aplikace** tyto služby používají přes API.

Aplikace běžně běží pod vlastním UID v sandboxu. **Zygote** je předem připravený proces, ze kterého vznikají procesy aplikací.

### Vývojové nástroje

**Android Studio** obsahuje editor, debugger, Logcat a profilery. **SDK** dodává platformní API a nástroje, **Gradle** řídí sestavení a závislosti. **ADB** propojuje počítač se zařízením pro instalaci, logy a shell. Emulátor používá konfiguraci virtuálního zařízení **AVD**.

**APK** je instalační balíček; **AAB** slouží k distribuci, ze které se vytvářejí vhodná APK. `versionCode` je interní číslo vydání, `versionName` označení zobrazované uživateli.

### Co z architektury plyne pro vývoj

Mobil má omezenou baterii, paměť a možnost chlazení. Dlouhodobá maximální zátěž vede k zahřívání a omezení výkonu; síť se může kdykoli přerušit. Proto nestačí ověřit, že aplikace funguje na rychlém emulátoru: potřebujeme zkoušet i slabší zařízení, různé displeje a návrat po ukončení procesu. HAL vývojáři umožňuje používat stejné API nad různým hardwarem, ale nezaručuje přítomnost každého senzoru.

Při vývoji rozlišujeme **chybu programu**, kterou hledáme debuggerem a Logcatem, a **výkonnostní problém**, který měříme profilerem. `adb devices` ověří spojení se zařízením, `adb install app.apk` instaluje balíček a `adb logcat` zobrazí logy.

Vydání aplikace zahrnuje sestavení, **digitální podpis** a distribuci. Podpis umožňuje ověřit původ a návaznost aktualizací. Oproti úpravě webu uživatel získá nový kód až instalací aktualizace; starší klienti proto musí umět rozumně spolupracovat se serverem i po jeho změně.

**Zkus si odpovědět:** Proč aplikace přeložená proti novému SDK nemusí umět použít nové API na starém telefonu?

*Hlavní zdroj: PDF 1, str. 5–34.*

[↑ Obsah tohoto souboru](01-03%20-%20Android%2C%20komponenty%2C%20Activity.md#ot%C3%A1zky-13)

---

## Otázka 02: Základní komponenty aplikace, manifest, oprávnění

Android aplikaci netvoří jen jedna funkce `main`. Systém podle potřeby vytváří a spouští její **komponenty**. Může například otevřít obrazovku, doručit událost nebo zpřístupnit data jiné aplikaci.

### Čtyři základní komponenty

| Komponenta | Úloha a příklad |
| --- | --- |
| **Activity** | Vstupní bod pro interakci s uživatelem, například obrazovka detailu. |
| **Service** | Činnost bez vlastního UI, například přehrávání hudby. |
| **BroadcastReceiver** | Krátká reakce na oznámenou událost, například dokončení startu zařízení. |
| **ContentProvider** | Poskytování dat přes jednotné rozhraní a URI, například kontakty. |

Komponenta není totéž co proces nebo vlákno. Více komponent může běžet ve stejném procesu. Service si automaticky nevytvoří pracovní vlákno. **Task** je uživatelská posloupnost aktivit a jejich **back stack** umožňuje návrat tlačítkem Zpět.

### K čemu slouží manifest

`AndroidManifest.xml` popisuje aplikaci pro systém. Obsahuje deklarace komponent, oprávnění, požadované funkce zařízení a metadata. Activity, Service a ContentProvider se deklarují v manifestu; receiver lze registrovat také za běhu.

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.INTERNET" />
    <application>
        <activity android:name=".DetailActivity" android:exported="false" />
    </application>
</manifest>
```

`<intent-filter>` popisuje akce, na které komponenta umí reagovat. `android:exported` určuje její vnější dostupnost. Filtr sám o sobě nepředstavuje zabezpečení přístupu.

### Oprávnění

`<uses-permission>` žádá použití oprávnění; `<permission>` definuje vlastní oprávnění. **Běžná oprávnění**, například `INTERNET`, nevyžadují runtime dialog. **Nebezpečná oprávnění**, například přístup ke kameře, vyžadují u odpovídajících verzí systému také souhlas za běhu.

Postup je ověřit oprávnění, v potřebném kontextu o ně požádat a ošetřit odmítnutí. Samotný řádek v manifestu neznamená, že uživatel přístup udělil. Aplikace má fungovat rozumně i při odmítnutí nebo pozdějším odebrání oprávnění.

### Application a vstup do aplikace

Třída **Application** představuje prostředí celého procesu. Vlastní potomka lze uvést v `android:name` elementu `<application>` a využít ho pro inicializaci loggeru nebo sdílených závislostí. Její životnost není totéž co životnost konkrétní Activity. Data uložená jen v Application přesto zmizí se zánikem procesu; pro databázovou instanci je vhodný dlouhodobý `applicationContext`, který nedrží zaniklou obrazovku.

Ikona aplikace v launcheru běžně míří na Activity s akcí **`MAIN`** a kategorií **`LAUNCHER`** v intent filtru. Nejde ale o jedinou cestu do procesu: systém může vstoupit také přes receiver, službu nebo provider. Android aplikace tedy nemusí mít vlastní spouštěcí obrazovku.

`<uses-feature>` popisuje požadovaný hardware, například kameru. Atribut `required` určuje, zda je funkce pro aplikaci nezbytná. **Požadavek na zařízení a oprávnění k použití jsou různé věci**: přítomná kamera neznamená automatický souhlas uživatele s jejím použitím.

**Zkus si odpovědět:** Jaký je rozdíl mezi deklarací komponenty, intent filtrem a oprávněním?

*Hlavní zdroj: PDF 3, str. 4–17, 38–56. Doplňující upřesnění: [základy komponent](https://developer.android.com/guide/components/fundamentals).*

[↑ Obsah tohoto souboru](01-03%20-%20Android%2C%20komponenty%2C%20Activity.md#ot%C3%A1zky-13)

---

## Otázka 03: Aktivita, životní cyklus, důležité metody k překrytí

**Activity** je komponenta představující vstup do interakce s uživatelem. Typicky hostuje obrazovku nebo více obrazovek aplikace. O jejím životě rozhoduje systém podle toho, zda je viditelná, aktivní a zda potřebuje uvolnit prostředky.

### Základní průchody životním cyklem

```text
První otevření: onCreate → onStart → onResume
Ztráta popředí: onPause
Úplné skrytí:   onPause → onStop
Návrat ze Stop: onRestart → onStart → onResume
Zánik instance: onDestroy, pokud jej systém zavolá
```

| Metoda | Co do ní typicky patří |
| --- | --- |
| `onCreate` | Vytvoření UI, nastavení listenerů, obnova uloženého stavu. |
| `onStart` | Zapojení činností potřebných po dobu viditelnosti. |
| `onResume` | Obsluha interaktivního popředí. |
| `onPause` | Rychlé pozastavení činností vázaných na popředí. |
| `onStop` | Uvolnění prostředků nepotřebných při skrytí. |
| `onDestroy` | Úklid zanikající instance. |

Metody přepisujeme pomocí `override` a respektujeme volání rodiče přes `super`. `onPause` neznamená nutně úplnou neviditelnost: aktivitu může částečně překrývat jiné okno. `onStop` automaticky neznamená zničení instance.

### Rotace a obnova stavu

Změna konfigurace, například otočení zařízení, běžně zničí starou instanci a vytvoří novou. Proměnná v Activity se tím ztratí. **ViewModel** přežije běžné znovuvytvoření kvůli konfiguraci, ale sám nepřežije ukončení procesu.

Malý obnovitelný stav UI, například rozepsaný filtr nebo ID otevřené položky, lze uložit přes `onSaveInstanceState` do `Bundle`, případně přes `SavedStateHandle`. Důležitá dlouhodobá data patří do persistentního úložiště.

```kotlin
override fun onSaveInstanceState(outState: Bundle) {
    outState.putString("filter", filter)
    super.onSaveInstanceState(outState)
}
```

Při nedostatku paměti může systém ukončit celý proces bez `onDestroy`. Ukládání dat proto nesmí záviset až na tomto callbacku. Ani `onSaveInstanceState` není univerzální potvrzení uložení obchodních dat.

### Rozlišuj návrat do instance a vytvoření nové

Překryje-li Activity jiné okno a původní zůstane pouze v Paused, při návratu pokračuje přes `onResume`. Pokud se dostala až do Stopped, návrat stejné instance vede přes `onRestart → onStart → onResume`. Jestliže ale proces mezitím zanikl, není k čemu zavolat `onRestart`: systém potřebuje novou instanci a začne přes `onCreate`.

Příklad: uživatel rozepsal vyhledávací dotaz a otočí telefon. V `onCreate(savedInstanceState)` nová instance obnoví malý stav a znovu napojí UI na ViewModel. View se stejnými ID mohou využít také automatickou obnovu svého podporovaného stavu. Načtená data nemusíme při každé rotaci bezdůvodně znovu stahovat, pokud je stále drží ViewModel.

Registrace a uvolnění prostředků mají tvořit pár: například sledování potřebné jen při viditelnosti začíná v `onStart` a končí v `onStop`. **Skrytí UI není zničení stromu View**; zkratku na str. 34 prezentace je potřeba chápat jako konec viditelnosti.

**Zkus si odpovědět:** Co se stane s Activity, ViewModelem a neuloženými daty při rotaci a co při ukončení procesu?

*Hlavní zdroje: PDF 3, str. 29–36; PDF 4, str. 21–23. Doplňující upřesnění: [životní cyklus Activity](https://developer.android.com/guide/components/activities/activity-lifecycle).*

[↑ Obsah tohoto souboru](01-03%20-%20Android%2C%20komponenty%2C%20Activity.md#ot%C3%A1zky-13)

---

[Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 4–6 →](04-06%20-%20Resources%2C%20UI%2C%20layouty.md)
