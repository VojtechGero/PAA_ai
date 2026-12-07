# 21. BroadcastReceiver, předávání a zachycení dat, oprávnění

[← 20 - Broadcast](20%20-%20Broadcast.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [22 - Asynchronní zpracování a preempce →](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md)

## Obsah

- [BroadcastReceiver](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#broadcastreceiver)
- [Odeslání a zachycení dat](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#odesl%C3%A1n%C3%AD-a-zachycen%C3%AD-dat)
- [Registrace a dostupnost](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#registrace-a-dostupnost)
- [Směr oprávnění](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#sm%C4%9Br-opr%C3%A1vn%C4%9Bn%C3%AD)
- [Čas na onReceive](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#%C4%8Das-na-onreceive)
- [goAsync](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#goasync)
- [Napojení na Flow nebo Compose](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#napojen%C3%AD-na-flow-nebo-compose)
- [Otázky k procvičení](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#zdroje)

## BroadcastReceiver

**Komponenta přijímající broadcast Intenty.** Přepíše `onReceive(context, intent)`, rozpozná akci a krátce zareaguje.

Typické použití: aktualizace stavu po události nebo předání delší práce plánovači. Není určený pro dlouhé stahování přímo v callbacku.

## Odeslání a zachycení dat

```kotlin
val intent = Intent("cz.example.notes.DATA_READY")
    .setPackage(context.packageName)
    .putExtra("count", 5)
context.sendBroadcast(intent)

// V receiveru:
override fun onReceive(context: Context, intent: Intent) {
    if (intent.action == "cz.example.notes.DATA_READY") {
        val count = intent.getIntExtra("count", 0)
        // Krátká reakce.
    }
}
```

- **Action** - význam zprávy. Odesílatel a filtr musí použít stejný řetězec.
- **Extras** - malé hodnoty pod klíči; shodnout se musí klíč i typ.
- Pro velká data předám ID nebo URI.
- Vlastní action pojmenuju podle balíčku, aby nekolidovala s jinou aplikací.
- Příjemce ověří akci, povolené hodnoty i chybějící data.

## Registrace a dostupnost

- Manifestový receiver používá **`android:exported`**.
- Dynamický receiver používá podle situace příznaky **`RECEIVER_EXPORTED` / `RECEIVER_NOT_EXPORTED`**.
- **`setPackage`** omezí cíl odesílané zprávy.
- Samotný známý název action neověřuje odesílatele. Jiná aplikace může znát stejný řetězec.

U komunikace s jinými aplikacemi proto řeším přístupová práva a validaci vstupů u receiveru.

## Směr oprávnění

**Oprávnění u odeslání:**

`sendBroadcast(intent, permission)` → požadované oprávnění musí mít **příjemce**. Omezím, komu smí být zpráva doručena.

**Oprávnění vyžadované receiverem:**

Požadované oprávnění musí mít **odesílatel**. Omezím, kdo smí receiver oslovit.

Pro vlastní aplikace podepsané stejným certifikátem lze použít vlastní oprávnění s úrovní **signature**. Právo přijmout zprávu a právo ji poslat jsou odlišné směry kontroly.

## Čas na onReceive

- Standardně běží na hlavním vlákně.
- Musí rychle skončit; dlouhá práce může zablokovat UI nebo překročit časový limit.
- Pouhé spuštění vlákna nezaručí, že proces zůstane po návratu z callbacku živý.
- Pro delší práci zadám úlohu například WorkManageru.

Příklad: receiver přijme „obnov data“, ověří parametry a naplánuje práci. Návrat z `onReceive` neznamená, že už byla data stažena.

## goAsync

**Umožní dokončit krátkou práci po návratu z onReceive.** Vrátí PendingResult.

- Po dokončení musím zavolat `finish()`.
- I při chybě, typicky ve `finally`.
- Časový limit receiveru tím nezmizí.
- Nehodí se pro půlhodinové stahování.

## Napojení na Flow nebo Compose

- **callbackFlow** - při sběru registrovat receiver, v callbacku `trySend`, v `awaitClose` odregistrovat.
- **repeatOnLifecycle** - řídit sběr podle životního cyklu UI.
- **DisposableEffect** v Compose - registrace a úklid v `onDispose`.

Vždy je jasné, kdo registraci vlastní a kdy končí. Převod na Flow nemění omezený čas samotného `onReceive`.

## Otázky k procvičení

1. Kdo musí mít oprávnění předané do sendBroadcast a kdo oprávnění vyžadované receiverem?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Oprávnění předané do <code>sendBroadcast(intent, permission)</code> musí mít příjemce. Oprávnění vyžadované receiverem musí mít odesílatel. První varianta omezuje, kdo zprávu dostane, druhá, kdo může chráněný receiver oslovit.</p>
   </details>

2. Co umožňuje goAsync, proč musí skončit finish a proč se nehodí pro dlouhé stahování?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p><code>goAsync()</code> dovolí dokončit krátkou práci po návratu z onReceive a vrátí PendingResult. Ten musím ukončit přes <code>finish()</code>, i při chybě například ve finally. Časový limit receiveru zůstává, takže dlouhé stahování předám například WorkManageru.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 9, str. 7–13, 16–22.

[↑ Na začátek](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md#21-broadcastreceiver-p%C5%99ed%C3%A1v%C3%A1n%C3%AD-a-zachycen%C3%AD-dat-opr%C3%A1vn%C4%9Bn%C3%AD)

[← 20 - Broadcast](20%20-%20Broadcast.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [22 - Asynchronní zpracování a preempce →](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md)
