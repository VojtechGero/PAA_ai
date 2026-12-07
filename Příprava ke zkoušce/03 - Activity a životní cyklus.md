# 03. Aktivita, životní cyklus, důležité metody k překrytí

[← 02 - Komponenty manifest a oprávnění](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [04 - Resources a displeje →](04%20-%20Resources%20a%20displeje.md)

## Obsah

- [Activity](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md#activity)
- [Metody životního cyklu](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md#metody-%C5%BEivotn%C3%ADho-cyklu)
- [Typické průchody](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md#typick%C3%A9-pr%C5%AFchody)
- [Rotace a změna konfigurace](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md#rotace-a-zm%C4%9Bna-konfigurace)
- [Uložení a obnova stavu](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md#ulo%C5%BEen%C3%AD-a-obnova-stavu)
- [Ukončení procesu](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md#ukon%C4%8Den%C3%AD-procesu)
- [Otázky k procvičení](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md#zdroje)

## Activity

**Komponenta pro interakci s uživatelem.** Typicky obsahuje UI jedné obrazovky nebo hostuje více obrazovek přes fragmenty či Compose.

Životní cyklus řídí Android. Podle stavu Activity volá jednotlivé metody - aplikace do nich doplní přípravu, reakci na návrat a úklid.

## Metody životního cyklu

- **`onCreate()`** - vznik instance. Vytvoření UI, připojení listenerů, obnova uloženého stavu.
- **`onStart()`** - Activity se stává viditelnou.
- **`onResume()`** - Activity přechází do popředí, uživatel s ní pracuje.
- **`onPause()`** - ztráta popředí. Rychle pozastavím činnosti vázané na interakci.
- **`onStop()`** - Activity už není viditelná. Ukončím práci potřebnou jen pro viditelnou obrazovku.
- **`onRestart()`** - návrat existující instance ze stavu Stopped.
- **`onDestroy()`** - zánik instance, pokud systém callback zavolá.

Metody přepisuju přes `override` a volám příslušné `super`. Registraci a odregistraci páruju: například `onStart` / `onStop` pro odběr dat potřebný při viditelnosti.

## Typické průchody

```text
První otevření:       onCreate → onStart → onResume
Částečné překrytí:    onPause
Návrat z Paused:      onResume
Úplné skrytí:         onPause → onStop
Návrat stejné instance ze Stopped:
                     onRestart → onStart → onResume
```

**Paused neznamená nutně neviditelná.** Například jiné okno může Activity jen částečně překrýt.

**Stopped neznamená zničená.** Instance může dál existovat v paměti a při návratu pokračovat.

## Rotace a změna konfigurace

Při běžné změně konfigurace Android zničí starou Activity a vytvoří novou. Nová instance znovu projde `onCreate → onStart → onResume`.

- Běžné proměnné staré Activity se ztratí.
- UI a binding se vytvoří znovu.
- **ViewModel** běžné znovuvytvoření kvůli konfiguraci přežije. Může dál držet načtená data.
- Reference na starou Activity nebo její View do ViewModelu nepatří - bránila by jejich uvolnění.

## Uložení a obnova stavu

**Malý stav obrazovky** - filtr, pozice nebo ID otevřené položky. Lze uložit do `Bundle` přes `onSaveInstanceState`, případně použít `SavedStateHandle`.

```kotlin
override fun onSaveInstanceState(outState: Bundle) {
    outState.putString("filter", filter)
    super.onSaveInstanceState(outState)
}
```

Nová instance stav přečte v `onCreate(savedInstanceState)`. Některá View obnoví podporovaný stav automaticky, pokud mají stabilní ID.

**Trvalá data** - například obsah poznámky. Patří do databáze nebo souboru; velký dokument není vhodné cpát do Bundle.

## Ukončení procesu

Android může proces na pozadí ukončit kvůli paměti. Nemusí přitom zavolat `onDestroy()`.

- Zanikne Activity i její ViewModel.
- Při návratu vznikne nový proces a nová Activity. Návrat začne přes `onCreate`, nikoli `onRestart` staré instance.
- Uložený stav pomůže obnovit obrazovku; vlastní data znovu načtu z persistentního úložiště.
- Důležitá data ukládám průběžně. Spoléhat až na `onDestroy` je pozdě.

Příklad s poznámkou: text uložím do databáze, ID poznámky do obnovitelného stavu, data pro aktuální obrazovku drží ViewModel a tlačítka se vytvoří znovu s UI.

## Otázky k procvičení

1. Co se stane s Activity, ViewModelem a neuloženými daty při rotaci a co při ukončení procesu?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Při běžné rotaci zanikne původní Activity a její View, ale ViewModel zůstane. Nová Activity obnoví malý uložený stav a vytvoří UI znovu. Při ukončení procesu zanikne i ViewModel a všechny hodnoty jen v RAM; po návratu je potřeba nová instance a obnova z uloženého stavu a persistentních dat.</p>
   </details>

2. Které callbacky použiješ pro zahájení a ukončení sledování potřebného jen po dobu viditelnosti Activity?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Pro práci potřebnou po dobu viditelnosti tvoří pár <code>onStart</code> a <code>onStop</code>: v prvním sledování zahájím, v druhém ukončím. <code>onResume</code> a <code>onPause</code> používám pro činnost vázanou na interaktivní popředí. Na samotné <code>onDestroy</code> nespoléhám.</p>
   </details>

## Zdroje

Hlavní zdroje: PDF 3, str. 29–36; PDF 4, str. 21–23. Doplňující upřesnění: [životní cyklus Activity](https://developer.android.com/guide/components/activities/activity-lifecycle).

[↑ Na začátek](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md#03-aktivita-%C5%BEivotn%C3%AD-cyklus-d%C5%AFle%C5%BEit%C3%A9-metody-k-p%C5%99ekryt%C3%AD)

[← 02 - Komponenty manifest a oprávnění](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [04 - Resources a displeje →](04%20-%20Resources%20a%20displeje.md)
