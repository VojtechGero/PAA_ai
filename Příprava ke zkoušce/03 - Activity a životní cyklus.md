# 03. Aktivita, životní cyklus, důležité metody k překrytí

[← 02 - Komponenty manifest a oprávnění](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [04 - Resources a displeje →](04%20-%20Resources%20a%20displeje.md)

**Activity** je komponenta představující vstup do interakce s uživatelem. Typicky hostuje obrazovku nebo více obrazovek aplikace. O jejím životě rozhoduje systém podle toho, zda je viditelná, aktivní a zda potřebuje uvolnit prostředky.

## Obsah

- [Základní průchody životním cyklem](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md#z%C3%A1kladn%C3%AD-pr%C5%AFchody-%C5%BEivotn%C3%ADm-cyklem)
- [Rotace a obnova stavu](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md#rotace-a-obnova-stavu)
- [Rozlišuj návrat do instance a vytvoření nové](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md#rozli%C5%A1uj-n%C3%A1vrat-do-instance-a-vytvo%C5%99en%C3%AD-nov%C3%A9)
- [Který stav patří do které vrstvy](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md#kter%C3%BD-stav-pat%C5%99%C3%AD-do-kter%C3%A9-vrstvy)
- [Otázky k procvičení](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md#zdroje)

## Základní průchody životním cyklem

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

## Rotace a obnova stavu

Změna konfigurace, například otočení zařízení, běžně zničí starou instanci a vytvoří novou. Proměnná v Activity se tím ztratí. **ViewModel** přežije běžné znovuvytvoření kvůli konfiguraci, ale sám nepřežije ukončení procesu.

Malý obnovitelný stav UI, například rozepsaný filtr nebo ID otevřené položky, lze uložit přes `onSaveInstanceState` do `Bundle`, případně přes `SavedStateHandle`. Důležitá dlouhodobá data patří do persistentního úložiště.

```kotlin
override fun onSaveInstanceState(outState: Bundle) {
    outState.putString("filter", filter)
    super.onSaveInstanceState(outState)
}
```

Při nedostatku paměti může systém ukončit celý proces bez `onDestroy`. Ukládání dat proto nesmí záviset až na tomto callbacku. Ani `onSaveInstanceState` není univerzální potvrzení uložení obchodních dat.

## Rozlišuj návrat do instance a vytvoření nové

Překryje-li Activity jiné okno a původní zůstane pouze v Paused, při návratu pokračuje přes `onResume`. Pokud se dostala až do Stopped, návrat stejné instance vede přes `onRestart → onStart → onResume`. Jestliže ale proces mezitím zanikl, není k čemu zavolat `onRestart`: systém potřebuje novou instanci a začne přes `onCreate`.

Příklad: uživatel rozepsal vyhledávací dotaz a otočí telefon. V `onCreate(savedInstanceState)` nová instance obnoví malý stav a znovu napojí UI na ViewModel. View se stejnými ID mohou využít také automatickou obnovu svého podporovaného stavu. Načtená data nemusíme při každé rotaci bezdůvodně znovu stahovat, pokud je stále drží ViewModel.

Registrace a uvolnění prostředků mají tvořit pár: například sledování potřebné jen při viditelnosti začíná v `onStart` a končí v `onStop`. **Skrytí UI není zničení stromu View**; zkratku na str. 34 prezentace je potřeba chápat jako konec viditelnosti.

## Který stav patří do které vrstvy

U rozepsané poznámky rozlišuj **obsah dokumentu**, **stav obrazovky** a **pomocné objekty UI**. Obsah poznámky má přežít běžné ukončení aplikace, proto patří do databáze nebo souboru. Vybraný filtr a ID otevřené poznámky jsou malé údaje vhodné pro obnovu obrazovky. Binding a reference na tlačítka se znovu vytvářejí s konkrétní instancí UI.

ViewModel je vhodný pro načtená data a logiku obrazovky. Nemá držet starou Activity nebo její View, protože by tím bránil uvolnění zaniklé instance. Uložení ID do `SavedStateHandle` umožní po obnově znovu načíst vlastní obsah z persistentního zdroje; není nutné ukládat celý velký objekt do Bundle.

Rozdíl mezi rotací, návratem z jiné aplikace a definitivním `finish()` lze dobře ověřit logováním callbacků. Neuč se proto jen jednu přímku od `onCreate` k `onDestroy`: nejčastěji se opakují přechody mezi viditelností a popředím, zatímco původní instance zůstává zachována.

## Otázky k procvičení

Co se stane s Activity, ViewModelem a neuloženými daty při rotaci a co při ukončení procesu?

## Zdroje

Hlavní zdroje: PDF 3, str. 29–36; PDF 4, str. 21–23. Doplňující upřesnění: [životní cyklus Activity](https://developer.android.com/guide/components/activities/activity-lifecycle).

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md#03-aktivita-%C5%BEivotn%C3%AD-cyklus-d%C5%AFle%C5%BEit%C3%A9-metody-k-p%C5%99ekryt%C3%AD)

[← 02 - Komponenty manifest a oprávnění](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [04 - Resources a displeje →](04%20-%20Resources%20a%20displeje.md)
