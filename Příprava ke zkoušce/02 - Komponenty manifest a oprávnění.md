# 02. Základní komponenty aplikace, manifest, oprávnění

[← 01 - Platforma Android](01%20-%20Platforma%20Android.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [03 - Activity a životní cyklus →](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md)

Android aplikaci netvoří jen jedna funkce `main`. Systém podle potřeby vytváří a spouští její **komponenty**. Může například otevřít obrazovku, doručit událost nebo zpřístupnit data jiné aplikaci.

## Obsah

- [Čtyři základní komponenty](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#%C4%8Dty%C5%99i-z%C3%A1kladn%C3%AD-komponenty)
- [K čemu slouží manifest](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#k-%C4%8Demu-slou%C5%BE%C3%AD-manifest)
- [Oprávnění](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#opr%C3%A1vn%C4%9Bn%C3%AD)
- [Application a vstup do aplikace](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#application-a-vstup-do-aplikace)
- [Jak spolu části spolupracují](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#jak-spolu-%C4%8D%C3%A1sti-spolupracuj%C3%AD)
- [Otázky k procvičení](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#zdroje)

## Čtyři základní komponenty

| Komponenta | Úloha a příklad |
| --- | --- |
| **Activity** | Vstupní bod pro interakci s uživatelem, například obrazovka detailu. |
| **Service** | Činnost bez vlastního UI, například přehrávání hudby. |
| **BroadcastReceiver** | Krátká reakce na oznámenou událost, například dokončení startu zařízení. |
| **ContentProvider** | Poskytování dat přes jednotné rozhraní a URI, například kontakty. |

Komponenta není totéž co proces nebo vlákno. Více komponent může běžet ve stejném procesu. Service si automaticky nevytvoří pracovní vlákno. **Task** je uživatelská posloupnost aktivit a jejich **back stack** umožňuje návrat tlačítkem Zpět.

## K čemu slouží manifest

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

## Oprávnění

`<uses-permission>` žádá použití oprávnění; `<permission>` definuje vlastní oprávnění. **Běžná oprávnění**, například `INTERNET`, nevyžadují runtime dialog. **Nebezpečná oprávnění**, například přístup ke kameře, vyžadují u odpovídajících verzí systému také souhlas za běhu.

Postup je ověřit oprávnění, v potřebném kontextu o ně požádat a ošetřit odmítnutí. Samotný řádek v manifestu neznamená, že uživatel přístup udělil. Aplikace má fungovat rozumně i při odmítnutí nebo pozdějším odebrání oprávnění.

## Application a vstup do aplikace

Třída **Application** představuje prostředí celého procesu. Vlastní potomka lze uvést v `android:name` elementu `<application>` a využít ho pro inicializaci loggeru nebo sdílených závislostí. Její životnost není totéž co životnost konkrétní Activity. Data uložená jen v Application přesto zmizí se zánikem procesu; pro databázovou instanci je vhodný dlouhodobý `applicationContext`, který nedrží zaniklou obrazovku.

Ikona aplikace v launcheru běžně míří na Activity s akcí **`MAIN`** a kategorií **`LAUNCHER`** v intent filtru. Nejde ale o jedinou cestu do procesu: systém může vstoupit také přes receiver, službu nebo provider. Android aplikace tedy nemusí mít vlastní spouštěcí obrazovku.

`<uses-feature>` popisuje požadovaný hardware, například kameru. Atribut `required` určuje, zda je funkce pro aplikaci nezbytná. **Požadavek na zařízení a oprávnění k použití jsou různé věci**: přítomná kamera neznamená automatický souhlas uživatele s jejím použitím.

## Jak spolu části spolupracují

Například aplikace pro poznámky může mít Activity pro seznam, Service pro uživatelsky spuštěnou kontinuální činnost, receiver pro povolenou systémovou událost a provider pro zpřístupnění vybraných dat jiným aplikacím. Aplikace ovšem nemusí používat všechny čtyři typy. Pro soukromou databázi, ke které přistupuje jen vlastní UI, není potřeba vytvářet ContentProvider pouze proto, že ukládáme data.

Manifest obsahuje **deklarace**, zatímco Kotlin implementuje **chování**. Deklarovaná služba se sama nerozběhne a položka oprávnění sama neprovede chráněnou operaci. Systém potřebuje vědět, kterou třídu může vytvořit, ale teprve konkrétní událost nebo požadavek vyvolá její callbacky.

U žádosti o oprávnění nejprve posoudíme, zda lze funkci splnit jiným systémovým tokem. Výběr jednoho dokumentu může například proběhnout přes uživatelský výběr bez širokého přístupu k úložišti. Pokud přístup potřebujeme, požádáme o něj v okamžiku použití funkce a odmítnutí převedeme na srozumitelný stav UI. Oprávnění může být později odebráno, proto se dřívější souhlas nesmí považovat za trvalou konstantu.

## Otázky k procvičení

Jaký je rozdíl mezi deklarací komponenty, intent filtrem a oprávněním?

## Zdroje

Hlavní zdroj: PDF 3, str. 4–17, 38–56. Doplňující upřesnění: [základy komponent](https://developer.android.com/guide/components/fundamentals).

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#02-z%C3%A1kladn%C3%AD-komponenty-aplikace-manifest-opr%C3%A1vn%C4%9Bn%C3%AD)

[← 01 - Platforma Android](01%20-%20Platforma%20Android.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [03 - Activity a životní cyklus →](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md)
