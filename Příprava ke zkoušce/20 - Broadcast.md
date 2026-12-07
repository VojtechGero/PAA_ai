# 20. Broadcast, vazba na manifest, princip činnosti

[← 19 - Notifikace a PendingIntent](19%20-%20Notifikace%20a%20PendingIntent.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [21 - BroadcastReceiver data a oprávnění →](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md)

## Obsah

- [Broadcast](20%20-%20Broadcast.md#broadcast)
- [Statická registrace v manifestu](20%20-%20Broadcast.md#statick%C3%A1-registrace-v-manifestu)
- [Dynamická registrace](20%20-%20Broadcast.md#dynamick%C3%A1-registrace)
- [Implicitní a explicitní broadcast](20%20-%20Broadcast.md#implicitn%C3%AD-a-explicitn%C3%AD-broadcast)
- [Běžný a ordered broadcast](20%20-%20Broadcast.md#b%C4%9B%C5%BEn%C3%BD-a-ordered-broadcast)
- [Událost vs aktuální stav](20%20-%20Broadcast.md#ud%C3%A1lost-vs-aktu%C3%A1ln%C3%AD-stav)
- [Omezení a volba mechanismu](20%20-%20Broadcast.md#omezen%C3%AD-a-volba-mechanismu)
- [Otázky k procvičení](20%20-%20Broadcast.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](20%20-%20Broadcast.md#zdroje)

## Broadcast

**Oznámení události pomocí Intentu.** Android ho doručí receiverům splňujícím podmínky.

Příklad: dokončení startu zařízení nebo vlastní oznámení aplikace. Odesílatel nemusí zvlášť volat metodu každého příjemce.

```text
Odesílatel → broadcast Intent → systém → registrovaní příjemci
```

## Statická registrace v manifestu

**Systém zná receiver i bez běžící Activity.** U povolené události může vytvořit jeho proces.

```xml
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
<!-- Uvnitř application: -->
<receiver android:name=".BootReceiver" android:exported="false">
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED" />
    </intent-filter>
</receiver>
```

Intent filtr určuje přijímané akce. Export a oprávnění určují dostupnost a ochranu přístupu.

Od API 26 je u odpovídajícího targetu manifestová registrace pro většinu implicitních broadcastů omezená. Existují výjimky pro některé systémové události. Libovolný filtr tedy nemusí zajistit příjem na pozadí.

## Dynamická registrace

**Receiver zaregistruju za běhu v kódu.** Existuje jen po dobu registrace a běhu procesu.

- Registrace přes `registerReceiver` nebo `ContextCompat.registerReceiver`.
- Ukončení přes `unregisterReceiver`.
- Pro viditelnou obrazovku lze párovat `onStart` / `onStop`.
- `applicationContext` umožní jinou životnost než konkrétní Activity, stále ale jen v běžícím procesu.
- Zapomenutá registrace může držet zaniklou Activity.

Po odregistrování příjemce nové události nedostává. Dynamická registrace také nepřijme zprávu v procesu, který vůbec neběží.

## Implicitní a explicitní broadcast

- **Implicitní** - action a další popis; může vyhovovat více receiverům.
- **Explicitní** - jmenuje konkrétní komponentu.
- **`setPackage(...)`** - omezí balíček příjemce, ale neurčuje konkrétní třídu.

Výběr adresáta a způsob registrace jsou samostatné věci. Výslovné uvedení komponenty samo nenahrazuje potřebná přístupová práva.

## Běžný a ordered broadcast

- **`sendBroadcast`** - bez garantovaného pořadí zpracování.
- **`sendOrderedBroadcast`** - postupné doručování s možností předávat výsledek.
- Výsledek řetězce: **result code, result data, result extras**.
- V přípustných situacích lze další doručování zastavit.

Result extras jsou výsledek řetězce, původní extras jsou vstup zprávy. Na pořadí různých aplikací nestavím spolehlivý pracovní postup; systémová pravidla ho mohou omezovat.

## Událost vs aktuální stav

**Broadcast oznamuje, že se něco stalo. Není automaticky uloženou historií ani aktuálním stavem.** Receiver připojený později nemusí dostat staré oznámení.

Například pro současné připojení k síti použiju odpovídající API a sledování přes `ConnectivityManager.NetworkCallback`. Samotný příjem oznámení nenahrazuje dotaz na stav.

## Omezení a volba mechanismu

- Receiver má omezený čas a doručení může systém odložit.
- Odeslání není synchronní volání všech příjemců s hotovými výsledky.
- Broadcast není trvalá fronta práce.
- **Stav uvnitř aplikace** - repository, Flow.
- **Rozhraní služby** - Binder.
- **Odložitelná plánovaná práce** - WorkManager.

Receiver má krátce reagovat nebo práci předat dál.

## Otázky k procvičení

1. Jak se liší manifestová a dynamická registrace receiveru z hlediska životnosti a spuštění procesu?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Manifestový receiver zná systém i bez běžící Activity a pro povolenou událost může spustit jeho proces; platí přitom systémová omezení doručování. Dynamický receiver existuje jen po dobu registrace v běžícím procesu. Po odregistrování nebo zániku procesu už nové zprávy nepřijímá.</p>
   </details>

2. Proč receiver zaregistrovaný později nemusí znát aktuální stav zařízení a jak tento stav zjistíš?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Broadcast oznamuje událost, ale nemusí uchovávat historii ani dodat poslední stav pozdě připojenému receiveru. Aktuální stav zjistím příslušným systémovým API a dál sleduju jeho změny. Pro síť lze použít ConnectivityManager a NetworkCallback.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 9, str. 3–5, 9–12, 15–17. Doplňující upřesnění: [omezení broadcastů](https://developer.android.com/develop/background-work/background-tasks/broadcasts).

[↑ Na začátek](20%20-%20Broadcast.md#20-broadcast-vazba-na-manifest-princip-%C4%8Dinnosti)

[← 19 - Notifikace a PendingIntent](19%20-%20Notifikace%20a%20PendingIntent.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [21 - BroadcastReceiver data a oprávnění →](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md)
