# 02. Základní komponenty aplikace, manifest, oprávnění

[← 01 - Platforma Android](01%20-%20Platforma%20Android.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [03 - Activity a životní cyklus →](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md)

## Obsah

- [Základní komponenty](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#z%C3%A1kladn%C3%AD-komponenty)
- [Komponenta, proces, vlákno, task](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#komponenta-proces-vl%C3%A1kno-task)
- [AndroidManifest.xml](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#androidmanifestxml)
- [Intent filtry a exported](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#intent-filtry-a-exported)
- [Oprávnění](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#opr%C3%A1vn%C4%9Bn%C3%AD)
- [Application a Context](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#application-a-context)
- [Otázky k procvičení](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#zdroje)

## Základní komponenty

**Komponenta = část aplikace, kterou umí Android samostatně vytvořit a spustit.** Aplikace proto nemá jen jeden vstup přes `main()`.

- **Activity** - obrazovka nebo kontejner obrazovek. Řeší interakci s uživatelem.
- **Service** - činnost bez vlastního UI, například přehrávání hudby.
- **BroadcastReceiver** - krátká reakce na událost, například oznámení od systému.
- **ContentProvider** - zpřístupnění dat přes jednotné rozhraní a URI, například kontaktů.

Aplikace nemusí používat všechny čtyři. Pro databázi, kterou používá pouze vlastní aplikace, nemusím vytvářet ContentProvider.

## Komponenta, proces, vlákno, task

- **Komponenta** - co aplikace dělá a jak ji systém spouští.
- **Proces** - běžící instance programu s vlastní pamětí. Více komponent může běžet ve stejném procesu.
- **Vlákno** - vykonává kód uvnitř procesu. Service automaticky nevytvoří pracovní vlákno.
- **Task** - posloupnost aktivit, mezi kterými uživatel prochází.
- **Back stack** - zásobník aktivit v tasku. Tlačítko Zpět se běžně vrací k předchozí aktivitě.

## AndroidManifest.xml

**Popis aplikace pro Android.** Systém z něj zjistí, které komponenty existují a co aplikace potřebuje.

Obsahuje hlavně:

- Deklarace Activity, Service, ContentProvider a případně receiverů.
- Požadovaná oprávnění.
- Požadovaný hardware a další schopnosti zařízení.
- Intent filtry, metadata a nastavení aplikace.

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.INTERNET" />
    <application>
        <activity android:name=".DetailActivity"
            android:exported="false" />
    </application>
</manifest>
```

Deklarace pouze řekne systému, že komponenta existuje. Konkrétní činnost implementuju v Kotlinu; samotný zápis Service do manifestu ji nespustí.

## Intent filtry a exported

- **`<intent-filter>`** - na jaké požadavky komponenta reaguje, například otevření určitého typu odkazu.
- **`android:exported`** - zda je komponenta dostupná ostatním aplikacím.
- Filtr slouží k nalezení vhodné komponenty. Přístup chráním nastavením dostupnosti a oprávněními.
- Spouštěcí Activity má typicky akci **`MAIN`** a kategorii **`LAUNCHER`**.

Proces lze spustit také přes receiver, službu nebo provider. Ikona v launcheru tedy není jediný vstup do aplikace.

## Oprávnění

- **`<uses-permission>`** - aplikace chce použít oprávnění.
- **`<permission>`** - aplikace definuje vlastní oprávnění pro ochranu svého rozhraní.
- **Běžná oprávnění** - například `INTERNET`; bez potvrzovacího dialogu za běhu.
- **Nebezpečná oprávnění** - například kamera; u příslušných verzí Androidu také runtime souhlas uživatele.

Postup: ověřit souhlas → požádat při použití funkce → ošetřit odmítnutí. Řádek v manifestu sám o sobě runtime souhlas nezajistí. Uživatel může oprávnění později odebrat.

**`<uses-feature>`** říká, jaký hardware aplikace potřebuje. `required="false"` označuje volitelnou funkci. Dostupná kamera a oprávnění ji použít jsou dvě samostatné podmínky.

## Application a Context

**Application** - objekt společný pro běžící proces aplikace. Hodí se pro inicializaci závislostí nebo loggeru.

- Žije déle než konkrétní Activity, ale zanikne s procesem.
- Hodnoty v něm nejsou trvale uložená data.
- **Context** umožňuje přístup k resources a systémovým službám.
- Pro dlouhodobý objekt, například databázi, se hodí `applicationContext`. Reference na starou Activity by ji mohla zbytečně držet v paměti.

## Otázky k procvičení

1. K čemu slouží Activity, Service, BroadcastReceiver a ContentProvider?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Activity zajišťuje interakci s uživatelem. Service obsluhuje probíhající činnost nebo klienty bez vlastního UI. BroadcastReceiver krátce reaguje na oznámenou událost. ContentProvider poskytuje data přes systémové rozhraní a URI.</p>
   </details>

2. Jaký je rozdíl mezi deklarací uses-feature a uses-permission? Stačí pro použití kamery zápis do manifestu?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p><code>uses-feature</code> popisuje potřebnou schopnost zařízení, například přítomnost kamery. <code>uses-permission</code> žádá oprávnění k použití chráněné funkce. U kamery je kromě manifestu potřeba příslušný runtime souhlas; dostupný hardware sám souhlas neznamená.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 3, str. 4–17, 38–56. Doplňující upřesnění: [základy komponent](https://developer.android.com/guide/components/fundamentals).

[↑ Na začátek](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#02-z%C3%A1kladn%C3%AD-komponenty-aplikace-manifest-opr%C3%A1vn%C4%9Bn%C3%AD)

[← 01 - Platforma Android](01%20-%20Platforma%20Android.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [03 - Activity a životní cyklus →](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md)
