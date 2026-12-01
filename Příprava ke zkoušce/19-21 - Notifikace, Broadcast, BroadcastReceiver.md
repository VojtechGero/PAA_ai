# Otázky 19–21

[← Otázky 16–18](16-18%20-%20Integrace%20provideru%2C%20Service.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 22–24 →](22-24%20-%20Asynchronnost%2C%20korutiny%2C%20blokov%C3%A1n%C3%AD.md)

Každá otázka má vlastní výklad. Čísla odpovídají pořadí ve zkouškovém zadání. Ukázky jsou zkrácené a vynechávají importy nebo okolní projekt.

- [19. Notifikace, vytvoření, PendingIntent, priority](19-21%20-%20Notifikace%2C%20Broadcast%2C%20BroadcastReceiver.md#ot%C3%A1zka-19-notifikace-vytvo%C5%99en%C3%AD-pendingintent-priority)
- [20. Broadcast, vazba na manifest, princip činnosti](19-21%20-%20Notifikace%2C%20Broadcast%2C%20BroadcastReceiver.md#ot%C3%A1zka-20-broadcast-vazba-na-manifest-princip-%C4%8Dinnosti)
- [21. BroadcastReceiver, předávání a zachycení dat, oprávnění](19-21%20-%20Notifikace%2C%20Broadcast%2C%20BroadcastReceiver.md#ot%C3%A1zka-21-broadcastreceiver-p%C5%99ed%C3%A1v%C3%A1n%C3%AD-a-zachycen%C3%AD-dat-opr%C3%A1vn%C4%9Bn%C3%AD)

---

## Otázka 19: Notifikace, vytvoření, PendingIntent, priority

**Notifikace** sděluje informaci mimo vlastní obrazovku aplikace, například dokončené stažení nebo novou zprávu. Spravuje ji systém a uživatel může její zobrazování omezit. Notifikace může obsahovat akci, která otevře konkrétní detail aplikace.

### Postup vytvoření

1. Od API 26 vytvořit **NotificationChannel** se stabilním ID a významem pro uživatele.
2. Tam, kde je vyžadováno, získat runtime oprávnění `POST_NOTIFICATIONS` zavedené v API 33.
3. Připravit obsah, malou ikonu a případný PendingIntent.
4. Sestavit notifikaci a předat ji správci přes `notify(id, notification)`.

```kotlin
val openDetail = Intent(context, DetailActivity::class.java)
    .putExtra("noteId", 7L)
val pending = PendingIntent.getActivity(
    context, 7, openDetail,
    PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
)
val notification = NotificationCompat.Builder(context, "messages")
    .setSmallIcon(R.drawable.ic_notification)
    .setContentTitle("Nová poznámka")
    .setContentText("Klepnutím otevřeš detail.")
    .setContentIntent(pending)
    .setAutoCancel(true)
    .build()
// Po vytvoření kanálu a ověření oprávnění:
NotificationManagerCompat.from(context).notify(7, notification)
```

Ukázka vynechává vytvoření kanálu a žádost o oprávnění. Stejné ID notifikaci aktualizuje, jiné ID vytvoří další. `cancel(id)` ji odstraní.

### Co je PendingIntent

**PendingIntent** je systémem spravovaný token pro pozdější provedení připravené akce s oprávněními svého tvůrce. Systém ho může spustit po kliknutí, i když původní proces aplikace už neběží. `getActivity`, `getService` a `getBroadcast` určují typ akce.

`FLAG_IMMUTABLE` omezuje úpravy jiným příjemcem tokenu. `FLAG_UPDATE_CURRENT` umožní tvůrci aktualizovat extras existujícího tokenu. Samotná odlišná extras obecně nevytvářejí jinou identitu PendingIntentu; rozlišit ho lze například request kódem nebo datovým URI.

### Priorita a importance

Na starších systémech má význam priorita konkrétní notifikace. Od API 26 rozhoduje především **importance kanálu**, které ovlivňuje vyrušení, zvuk a další chování. Nastavení může změnit uživatel; aplikace nemůže předpokládat, že každé `notify` skutečně vyvolá zvuk nebo viditelné upozornění.

**Zkus si odpovědět:** Proč nestačí na novém Androidu zvýšit prioritu builderu, když má kanál nízkou importance?

*Podklady: PDF 7, str. 4–42; původní poznámky k notifikacím.*

[↑ Obsah tohoto souboru](19-21%20-%20Notifikace%2C%20Broadcast%2C%20BroadcastReceiver.md#ot%C3%A1zky-1921)

---

## Otázka 20: Broadcast, vazba na manifest, princip činnosti

**Broadcast** oznamuje událost pomocí Intentu. Odesílatel nemusí volat každého příjemce zvlášť: systém doručí zprávu receiverům, které pro ni splňují podmínky. Příkladem je událost startu zařízení nebo změna režimu systému.

### Registrace příjemce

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

### Doručování a varianty

`sendBroadcast(intent)` rozesílá běžný broadcast bez garantovaného pořadí zpracování. `sendOrderedBroadcast` doručuje uspořádaný broadcast postupně a umožňuje předávání výsledku. Pro obecnou aplikační logiku není vhodné stavět na pořadí různých aplikací.

Broadcast je oznámení, nikoli trvalá fronta úloh. Doručení může systém odložit a receiver má omezený čas na práci. Pro běžnou komunikaci mezi částmi vlastní aplikace může být vhodnější sdílený stav nebo Flow; pro spolehlivě plánovanou práci WorkManager.

**Zkus si odpovědět:** Kdy systém zná receiver bez spuštěné Activity a kdy receiver přestane dostávat události po odregistrování?

*Podklady: PDF 9, str. 3–23; omezení podle [přehledu broadcastů](https://developer.android.com/develop/background-work/background-tasks/broadcasts).*

[↑ Obsah tohoto souboru](19-21%20-%20Notifikace%2C%20Broadcast%2C%20BroadcastReceiver.md#ot%C3%A1zky-1921)

---

## Otázka 21: BroadcastReceiver, předávání a zachycení dat, oprávnění

**BroadcastReceiver** je komponenta, která přijímá broadcast Intenty. Přepisuje `onReceive(context, intent)`, rozpozná událost a krátce na ni zareaguje. Samotný callback není vhodný pro dlouhé stahování nebo trvalý výpočet.

### Odeslání a čtení dat

```kotlin
val intent = Intent("cz.example.notes.DATA_READY")
    .setPackage(context.packageName)
    .putExtra("count", 5)
context.sendBroadcast(intent)

// V implementaci receiveru:
override fun onReceive(context: Context, intent: Intent) {
    if (intent.action == "cz.example.notes.DATA_READY") {
        val count = intent.getIntExtra("count", 0)
        // Krátká reakce nebo předání práce plánovači.
    }
}
```

Akce určuje význam zprávy, **extras** doplňují malé hodnoty. Příjemce ověřuje akci i obsah, zejména pokud přijímá zprávy zvenčí. Velká data se předávají spíše odkazem, ID nebo URI.

### Dostupnost a oprávnění

`android:exported` u manifestového receiveru a registrační příznaky `RECEIVER_EXPORTED` / `RECEIVER_NOT_EXPORTED` u dynamického řídí dostupnost z jiných aplikací. `setPackage` omezuje cílový balíček; u citlivých zpráv je nutné řešit také důvěryhodnost odesílatele.

Směr oprávnění je důležitý:

- Oprávnění předané do `sendBroadcast(intent, permission)` musí mít **příjemce**.
- Oprávnění vyžadované receiverem musí mít **odesílatel**.

Pro komunikaci vlastních podepsaných aplikací může být vhodné vlastní oprávnění s úrovní `signature`.

### Čas na obsluhu

`onReceive` standardně běží na hlavním vlákně a má rychle skončit. `goAsync()` umožní dokončit krátkou práci po návratu z callbacku; vrácený `PendingResult` musí skončit voláním `finish()`. Ani tento postup neruší systémový časový limit.

Pro delší práci se předá požadavek například WorkManageru. Pouhé spuštění vlákna a návrat z `onReceive` nezajistí, že systém nechá proces dostatečně dlouho běžet.

**Zkus si odpovědět:** Kterou stranu omezuje oprávnění v `sendBroadcast` a proč dlouhá práce nepatří do `onReceive`?

*Podklady: PDF 9, str. 3–23; původní poznámky k datům a oprávněním receiveru.*

[↑ Obsah tohoto souboru](19-21%20-%20Notifikace%2C%20Broadcast%2C%20BroadcastReceiver.md#ot%C3%A1zky-1921)

---

[← Otázky 16–18](16-18%20-%20Integrace%20provideru%2C%20Service.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 22–24 →](22-24%20-%20Asynchronnost%2C%20korutiny%2C%20blokov%C3%A1n%C3%AD.md)
