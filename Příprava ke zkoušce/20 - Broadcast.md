# 20. Broadcast, vazba na manifest, princip činnosti

[← 19 - Notifikace a PendingIntent](19%20-%20Notifikace%20a%20PendingIntent.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [21 - BroadcastReceiver data a oprávnění →](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md)

**Broadcast** oznamuje událost pomocí Intentu. Odesílatel nemusí volat každého příjemce zvlášť: systém doručí zprávu receiverům, které pro ni splňují podmínky. Příkladem je událost startu zařízení nebo změna režimu systému.

## Obsah

- [Registrace příjemce](20%20-%20Broadcast.md#registrace-p%C5%99%C3%ADjemce)
- [Doručování a varianty](20%20-%20Broadcast.md#doru%C4%8Dov%C3%A1n%C3%AD-a-varianty)
- [Oznámení události a aktuální stav nejsou totéž](20%20-%20Broadcast.md#ozn%C3%A1men%C3%AD-ud%C3%A1losti-a-aktu%C3%A1ln%C3%AD-stav-nejsou-tot%C3%A9%C5%BE)
- [Explicitní adresa a registrace jsou dvě různé podmínky](20%20-%20Broadcast.md#explicitn%C3%AD-adresa-a-registrace-jsou-dv%C4%9B-r%C5%AFzn%C3%A9-podm%C3%ADnky)
- [Otázky k procvičení](20%20-%20Broadcast.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](20%20-%20Broadcast.md#zdroje)

## Registrace příjemce

**Statická registrace** je v `AndroidManifest.xml`. Systém zná receiver i bez běžící Activity a pro povolenou událost může spustit jeho proces.

```xml
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
<!-- Uvnitř application: -->
<receiver android:name=".BootReceiver" android:exported="false">
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED" />
    </intent-filter>
</receiver>
```

**Dynamická registrace** vzniká v kódu pomocí `registerReceiver` nebo `ContextCompat.registerReceiver`. Příjemce žije jen po dobu registrace. Registraci párujeme s `unregisterReceiver`, například v `onStart` a `onStop`, pokud reakci potřebujeme pouze při viditelné obrazovce.

Od API 26 je u aplikací s odpovídajícím targetem omezena manifestová registrace pro většinu implicitních broadcastů; existují výjimky, například některé systémové události. Nelze tedy očekávat, že libovolný intent-filter bude fungovat na pozadí stejně na všech verzích.

## Doručování a varianty

`sendBroadcast(intent)` rozesílá běžný broadcast bez garantovaného pořadí zpracování. `sendOrderedBroadcast` doručuje uspořádaný broadcast postupně a umožňuje předávání výsledku. Pro obecnou aplikační logiku není vhodné stavět na pořadí různých aplikací.

Broadcast je oznámení, nikoli trvalá fronta úloh. Doručení může systém odložit a receiver má omezený čas na práci. Pro běžnou komunikaci mezi částmi vlastní aplikace může být vhodnější sdílený stav nebo Flow; pro spolehlivě plánovanou práci WorkManager.

## Oznámení události a aktuální stav nejsou totéž

Receiver zaregistrovaný až po určité události nemusí dostat její staré oznámení. Potřebujeme-li vědět, zda je zařízení nyní připojené k síti, je vhodné použít příslušné systémové API a sledování změn, například **ConnectivityManager.NetworkCallback**. Broadcast sám není databáze posledního stavu.

Volba registračního Contextu ovlivňuje dobu platnosti. Registrace navázaná na Activity se má uvolnit, když ji obrazovka nepotřebuje. Registrace přes `applicationContext` může žít po dobu procesu, ale tím vzniká i odpovědnost za její úklid. Registrace za běhu neumí přijmout zprávu, když její proces vůbec neběží.

U ordered broadcastu lze předávat **result code, result data a result extras** a v přípustných situacích další doručování zastavit. Nesmí se zaměňovat tento měnitelný výsledek řetězce s původními extras zprávy. Novější pravidla navíc omezují význam priorit mezi procesy, takže na pořadí cizích aplikací nelze stavět spolehlivý pracovní postup.

## Explicitní adresa a registrace jsou dvě různé podmínky

Implicitní broadcast popisuje akci a potenciálně vyhovuje více receiverům. Explicitní Intent jmenuje konkrétní komponentu. `setPackage` omezuje balíček příjemce, ale stále nejmenuje konkrétní třídu. Tyto varianty je potřeba odlišovat při vysvětlování toho, kdo zprávu dostane a jaká omezení registrace se uplatní.

Při manifestové registraci systém zná deklaraci i bez běžící Activity a může pro povolené doručení vytvořit proces. Dynamická registrace existuje pouze v paměti registrovaného procesu. U obrazovky sledující stav nabíjení proto dává smysl registrovat příjem během jejího použití, zatímco reakce na povolenou startovací událost zařízení potřebuje jinou životnost.

Odeslání broadcastu neznamená, že odesílatel synchronně zavolal metodu všech příjemců a získal jejich hotové výsledky. Systém doručení řídí. Pokud potřebujeme trvalý pracovní požadavek, výsledek konkrétní služby nebo aktuální sdílený stav, může být vhodnější plánovač práce, Binder rozhraní nebo repository s Flow.

## Otázky k procvičení

Kdy systém zná receiver bez spuštěné Activity a kdy receiver přestane dostávat události po odregistrování?

## Zdroje

Hlavní zdroj: PDF 9, str. 3–5, 9–12, 15–17. Doplňující upřesnění: [omezení broadcastů](https://developer.android.com/develop/background-work/background-tasks/broadcasts).

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](20%20-%20Broadcast.md#20-broadcast-vazba-na-manifest-princip-%C4%8Dinnosti)

[← 19 - Notifikace a PendingIntent](19%20-%20Notifikace%20a%20PendingIntent.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [21 - BroadcastReceiver data a oprávnění →](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md)
