# 19. Notifikace, vytvoření, PendingIntent, priority

[← 18 - Service metody spouštění a vazba na Activity](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [20 - Broadcast →](20%20-%20Broadcast.md)

## Obsah

- [Notifikace](19%20-%20Notifikace%20a%20PendingIntent.md#notifikace)
- [Postup vytvoření](19%20-%20Notifikace%20a%20PendingIntent.md#postup-vytvo%C5%99en%C3%AD)
- [NotificationChannel](19%20-%20Notifikace%20a%20PendingIntent.md#notificationchannel)
- [Priorita a importance](19%20-%20Notifikace%20a%20PendingIntent.md#priorita-a-importance)
- [PendingIntent](19%20-%20Notifikace%20a%20PendingIntent.md#pendingintent)
- [Identita PendingIntentu](19%20-%20Notifikace%20a%20PendingIntent.md#identita-pendingintentu)
- [Průběh a podoba obsahu](19%20-%20Notifikace%20a%20PendingIntent.md#pr%C5%AFb%C4%9Bh-a-podoba-obsahu)
- [Otázky k procvičení](19%20-%20Notifikace%20a%20PendingIntent.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](19%20-%20Notifikace%20a%20PendingIntent.md#zdroje)

## Notifikace

**Informace zobrazená systémem mimo vlastní obrazovku aplikace.** Například nová zpráva, průběh stahování nebo probíhající přehrávání.

Může mít text, obrázek, průběh a akce. Uživatel její zobrazování nebo zvuk může omezit.

## Postup vytvoření

1. Od API 26 vytvořit **NotificationChannel**.
2. Kde je potřeba, získat runtime souhlas **POST_NOTIFICATIONS** zavedený v API 33.
3. Připravit malou ikonu, obsah a případné akce.
4. Sestavit notifikaci builderem.
5. Zobrazit ji přes `notify(id, notification)`.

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
    .setContentText("Otevřít detail")
    .setContentIntent(pending)
    .setAutoCancel(true)
    .build()
NotificationManagerCompat.from(context).notify(7, notification)
```

Ukázka předpokládá existující kanál `messages` a potřebné oprávnění. Stejné ID notifikaci aktualizuje, jiné ID vytvoří další. `cancel(id)` ji odstraní.

## NotificationChannel

**Kanál = druh upozornění**, například zprávy nebo dokončená stahování.

- Má stabilní ID a název pro uživatele.
- Nevytvářím nový kanál pro každou zprávu.
- Uživatel může upravit důležitost, zvuk nebo kanál vypnout.
- Opětovné vytvoření stejného kanálu nepřepíše uživatelovu volbu.

## Priorita a importance

- **Starší systémy** - důležitá je priorita konkrétní notifikace.
- **Od API 26** - způsob vyrušení určuje hlavně **importance kanálu**.
- Zvýšení priority builderu neobejde nízkou importance nebo uživatelovo vypnutí upozornění.
- Správný obsah builderu nenahradí chybějící kanál ani oprávnění.

Volání `notify` proto nezaručuje zvuk nebo viditelné vyrušení za každých okolností.

## PendingIntent

**Systémový token pro pozdější provedení připravené akce s oprávněními tvůrce.** Například systém po kliknutí otevře detail i tehdy, když původní proces už neběží.

- **`getActivity`** - otevření Activity.
- **`getService`** - požadavek službě.
- **`getBroadcast`** - broadcast receiveru.
- **`FLAG_IMMUTABLE`** - příjemce tokenu nemůže běžně upravovat připravenou akci.
- **`FLAG_UPDATE_CURRENT`** - tvůrce může aktualizovat extras existujícího tokenu.

Pro některé akce, například přímou odpověď, může být potřeba mutable varianta.

## Identita PendingIntentu

**Různá extras sama obecně nevytvoří jiný token.** Identitu odliším například request kódem nebo datovým URI.

Příklad chyby: dvě notifikace pro různé poznámky mají stejný token, liší se jen extra `noteId`. Aktualizace tokenu přepíše ID a obě pak otevřou poslední poznámku.

**ID notifikace** určuje, které upozornění se aktualizuje. **Identita PendingIntentu** určuje připravenou akci. Různá ID upozornění sama různé akce nezaručují.

## Průběh a podoba obsahu

- `setProgress(...)` - stav stahování.
- `setOnlyAlertOnce(true)` - omezí opakované vyrušení při aktualizaci.
- `BigTextStyle`, `BigPictureStyle`, `MessagingStyle` - rozbalený obsah.
- Kliknutí na obsah a akční tlačítko mohou mít různé PendingIntenty.

Uživatel může notifikaci odstranit. Důležitá data proto uchovávám i v aplikaci, ne pouze v upozornění.

## Otázky k procvičení

1. Proč na Androidu od API 26 nemusí zvýšení priority notifikace změnit zvuk nebo vyrušení?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Od API 26 způsob vyrušení určuje hlavně importance kanálu a jeho uživatelské nastavení. Priorita konkrétního builderu nepřepíše nízkou importance ani vypnutý zvuk. Aplikace musí mít správný kanál a potřebné oprávnění, ale konečné nastavení může upravit uživatel.</p>
   </details>

2. Dvě notifikace mají různá ID, ale otevírají stejnou poznámku. Jakou roli může mít identita PendingIntentu a jak ji odlišíš?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>ID notifikace určuje zobrazené upozornění, ale identita PendingIntentu určuje akci kliknutí. Různá extras sama obecně nevytvoří jiný token, takže aktualizace může oběma akcím přepsat noteId. PendingIntenty odliším například request kódem nebo datovým URI.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 7, str. 35–42.

[↑ Na začátek](19%20-%20Notifikace%20a%20PendingIntent.md#19-notifikace-vytvo%C5%99en%C3%AD-pendingintent-priority)

[← 18 - Service metody spouštění a vazba na Activity](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [20 - Broadcast →](20%20-%20Broadcast.md)
