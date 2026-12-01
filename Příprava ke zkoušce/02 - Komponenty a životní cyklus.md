# Komponenty a životní cyklus

[← Předchozí téma](01%20-%20Platforma%20a%20Kotlin.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [Úvod repozitáře](../README.md) · [Další téma →](03%20-%20Resources%20a%20klasick%C3%A9%20UI.md)

**Okruhy 2, 3, 10** · přibližně 2 minuty

Zdroj: PDF 3, str. 4–56.

## Základní komponenty aplikace

| Komponenta | Co dělá |
| --- | --- |
| Activity | Obrazovka a interakce s uživatelem |
| Service | Činnost bez vlastního UI, například přehrávání |
| BroadcastReceiver | Krátká reakce na událost |
| ContentProvider | Poskytuje data přes jednotné rozhraní a URI |

**Proces** je běžící prostředí s pamětí. **Task** je posloupnost aktivit při uživatelově činnosti; **back stack** je jejich zásobník pro návrat Zpět.

## Aktivita a její životní cyklus

Systém aktivitu vytváří, skrývá a může zničit. O změnách informují callbacky:

```text
Start:    onCreate → onStart → onResume
Odchod:   onPause → onStop
Návrat:   onRestart → onStart → onResume
Zničení:  onDestroy, pokud jej systém stihne zavolat
```

- `onCreate`: připravit UI, listenery a obnovit stav.
- `onStart`: aktivita se stává viditelnou; `onResume`: je aktivní.
- `onPause`: ztrácí popředí, ještě může být vidět; `onStop`: není vidět.
- `onDestroy`: úklid instance. **Při zabití procesu nemusí přijít.**

Metody přepisujeme přes `override` a voláme `super`. Při rotaci se aktivita běžně vytvoří znovu. **ViewModel přežije rotaci, ale ne zánik procesu.** Bundle / `onSaveInstanceState` slouží k obnově malého UI stavu; důležitá data patří na disk.

## Manifest a oprávnění

Manifest je „průkaz aplikace“: deklaruje komponenty, metadata a požadavky. `<intent-filter>` popisuje přijímané akce, `android:exported` dostupnost komponenty z jiných aplikací.

`<uses-permission>` žádá oprávnění, `<permission>` definuje vlastní. Běžné oprávnění jako `INTERNET` nemá runtime dialog. Nebezpečné, například kamera, vyžaduje také souhlas za běhu. **Deklarace není automatické udělení.** Před použitím ověřím stav, případně požádám a ošetřím odmítnutí.

## Intenty

Intent je **zpráva popisující akci**, nikoli běžící komponenta.

- **Explicitní:** jmenuje konkrétní komponentu, například DetailActivity.
- **Implicitní:** popisuje akci a data, například otevřít web; příjemce najde systém.

Obsahuje action, data `Uri`, případně MIME typ, categories, extras a flags. Extras přenášejí menší hodnoty klíč–hodnota, třeba ID poznámky.

Použití: `startActivity`, `startService`, `bindService`, `sendBroadcast`. Provider se oslovuje přes **ContentResolver**. Výsledek aktivity získám přes **Activity Result API**; cílová aktivita použije `setResult` a `finish`.

> **Pozor:** Pozor
> `onStop` automaticky nezničí View. Neukládej data až v `onDestroy`. Intent-filter nenahrazuje oprávnění. Aplikace může existovat i bez vlastního UI — upřesnění podle [Android dokumentace](https://developer.android.com/guide/components/fundamentals).

---

[← Předchozí téma](01%20-%20Platforma%20a%20Kotlin.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [Úvod repozitáře](../README.md) · [Další téma →](03%20-%20Resources%20a%20klasick%C3%A9%20UI.md)
