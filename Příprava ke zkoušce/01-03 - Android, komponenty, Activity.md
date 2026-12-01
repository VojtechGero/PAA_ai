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

**Zkus si odpovědět:** Proč aplikace přeložená proti novému SDK nemusí umět použít nové API na starém telefonu?

*Podklady: PDF 1, str. 5–34; původní poznámky k platformě.*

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

**Zkus si odpovědět:** Jaký je rozdíl mezi deklarací komponenty, intent filtrem a oprávněním?

*Podklady: PDF 3, str. 4–56; [základy komponent](https://developer.android.com/guide/components/fundamentals).*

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

**Zkus si odpovědět:** Co se stane s Activity, ViewModelem a neuloženými daty při rotaci a co při ukončení procesu?

*Podklady: PDF 3, str. 4–56; původní poznámky k životnímu cyklu.*

[↑ Obsah tohoto souboru](01-03%20-%20Android%2C%20komponenty%2C%20Activity.md#ot%C3%A1zky-13)

---

[Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 4–6 →](04-06%20-%20Resources%2C%20UI%2C%20layouty.md)
