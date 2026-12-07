# 21. BroadcastReceiver, předávání a zachycení dat, oprávnění

[← 20 - Broadcast](20%20-%20Broadcast.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [22 - Asynchronní zpracování a preempce →](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md)

**BroadcastReceiver** je komponenta, která přijímá broadcast Intenty. Přepisuje `onReceive(context, intent)`, rozpozná událost a krátce na ni zareaguje. Samotný callback není vhodný pro dlouhé stahování nebo trvalý výpočet.

## Obsah

- [Odeslání a čtení dat](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#odesl%C3%A1n%C3%AD-a-%C4%8Dten%C3%AD-dat)
- [Dostupnost a oprávnění](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#dostupnost-a-opr%C3%A1vn%C4%9Bn%C3%AD)
- [Čas na obsluhu](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#%C4%8Das-na-obsluhu)
- [Vlastní akce a bezpečná registrace](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#vlastn%C3%AD-akce-a-bezpe%C4%8Dn%C3%A1-registrace)
- [Krátká reakce a skutečné dokončení úlohy](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#kr%C3%A1tk%C3%A1-reakce-a-skute%C4%8Dn%C3%A9-dokon%C4%8Den%C3%AD-%C3%BAlohy)
- [Otázky k procvičení](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#zdroje)

## Odeslání a čtení dat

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

## Dostupnost a oprávnění

`android:exported` u manifestového receiveru a registrační příznaky `RECEIVER_EXPORTED` / `RECEIVER_NOT_EXPORTED` u dynamického řídí dostupnost z jiných aplikací. `setPackage` omezuje cílový balíček; u citlivých zpráv je nutné řešit také důvěryhodnost odesílatele.

Směr oprávnění je důležitý:

- Oprávnění předané do `sendBroadcast(intent, permission)` musí mít **příjemce**.
- Oprávnění vyžadované receiverem musí mít **odesílatel**.

Pro komunikaci vlastních podepsaných aplikací může být vhodné vlastní oprávnění s úrovní `signature`.

## Čas na obsluhu

`onReceive` standardně běží na hlavním vlákně a má rychle skončit. `goAsync()` umožní dokončit krátkou práci po návratu z callbacku; vrácený `PendingResult` musí skončit voláním `finish()`. Ani tento postup neruší systémový časový limit.

Pro delší práci se předá požadavek například WorkManageru. Pouhé spuštění vlákna a návrat z `onReceive` nezajistí, že systém nechá proces dostatečně dlouho běžet.

## Vlastní akce a bezpečná registrace

Vlastní action je vhodné pojmenovat jednoznačně podle balíčku, například `cz.example.notes.DATA_READY`, aby nekolidovala s jinou aplikací. Odesílatel a filtr příjemce musí používat shodný řetězec. `setPackage` omezuje adresáta, ale samo nepotvrzuje původ zprávy přijaté exportovaným receiverem; ten potřebuje odpovídající kontrolu přístupu.

Moderní adaptace může převést receiver na **`callbackFlow`**: při zahájení sběru ho zaregistruje, v `onReceive` použije `trySend` a v `awaitClose` ho odregistruje. Sběr přes `repeatOnLifecycle` potom sváže příjem s viditelností UI. Nevytváří se tím delší časový limit pro samotné zpracování broadcastu.

V Compose lze registraci párovat přes **DisposableEffect** a `onDispose`. V obou přístupech jde o stejný princip: vznik registrace musí mít jasného vlastníka a odpovídající konec. Po převzetí zprávy má receiver provést krátkou reakci nebo předat práci plánovači, ne udržovat vlastní nekonečnou smyčku.

## Krátká reakce a skutečné dokončení úlohy

Receiver může přijmout akci „obnov data“, ověřit parametry a zadat požadavek WorkManageru. Tím jeho okamžitá odpovědnost končí; dlouhou operaci dokončí pracovní mechanismus s vlastními pravidly. Návrat z `onReceive` tedy není totéž co úspěšně stažený a uložený nový obsah.

U `goAsync` musí být volání `finish()` zajištěné i při chybě, typicky ve `finally`. Jinak systém čeká na nedokončenou obsluhu. Zvolený mechanismus také stále podléhá časovému limitu receiveru: není vhodné do něj schovat půlhodinové stahování jen proto, že už callback mezitím vrátil řízení.

Bezpečnostně je důležité neplést **známý text akce** s **ověřeným odesílatelem**. Jiná aplikace může znát řetězec `cz.example.DATA_READY`. Pokud receiver přijímá cizí zprávy, chráníme potřebné operace oprávněním nebo dalším vhodným systémovým mechanismem. Data validujeme i po ověření přístupu: chybějící extra nebo nepovolené ID není automaticky legitimní žádost o práci se všemi záznamy.

## Otázky k procvičení

Kterou stranu omezuje oprávnění v `sendBroadcast` a proč dlouhá práce nepatří do `onReceive`?

## Zdroje

Hlavní zdroj: PDF 9, str. 7–13, 16–22.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#21-broadcastreceiver-p%C5%99ed%C3%A1v%C3%A1n%C3%AD-a-zachycen%C3%AD-dat-opr%C3%A1vn%C4%9Bn%C3%AD)

[← 20 - Broadcast](20%20-%20Broadcast.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [22 - Asynchronní zpracování a preempce →](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md)
