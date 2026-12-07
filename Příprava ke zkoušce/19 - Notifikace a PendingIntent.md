# 19. Notifikace, vytvoření, PendingIntent, priority

[← 18 - Service metody spouštění a vazba na Activity](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [20 - Broadcast →](20%20-%20Broadcast.md)

**Notifikace** sděluje informaci mimo vlastní obrazovku aplikace, například dokončené stažení nebo novou zprávu. Spravuje ji systém a uživatel může její zobrazování omezit. Notifikace může obsahovat akci, která otevře konkrétní detail aplikace.

## Obsah

- [Postup vytvoření](19%20-%20Notifikace%20a%20PendingIntent.md#postup-vytvo%C5%99en%C3%AD)
- [Co je PendingIntent](19%20-%20Notifikace%20a%20PendingIntent.md#co-je-pendingintent)
- [Priorita a importance](19%20-%20Notifikace%20a%20PendingIntent.md#priorita-a-importance)
- [Kanál, obsah a opakovaná aktualizace](19%20-%20Notifikace%20a%20PendingIntent.md#kan%C3%A1l-obsah-a-opakovan%C3%A1-aktualizace)
- [Proč se dva různé detaily mohou otevřít stejně](19%20-%20Notifikace%20a%20PendingIntent.md#pro%C4%8D-se-dva-r%C5%AFzn%C3%A9-detaily-mohou-otev%C5%99%C3%ADt-stejn%C4%9B)
- [Otázky k procvičení](19%20-%20Notifikace%20a%20PendingIntent.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](19%20-%20Notifikace%20a%20PendingIntent.md#zdroje)

## Postup vytvoření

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

## Co je PendingIntent

**PendingIntent** je systémem spravovaný token pro pozdější provedení připravené akce s oprávněními svého tvůrce. Systém ho může spustit po kliknutí, i když původní proces aplikace už neběží. `getActivity`, `getService` a `getBroadcast` určují typ akce.

`FLAG_IMMUTABLE` omezuje úpravy jiným příjemcem tokenu. `FLAG_UPDATE_CURRENT` umožní tvůrci aktualizovat extras existujícího tokenu. Samotná odlišná extras obecně nevytvářejí jinou identitu PendingIntentu; rozlišit ho lze například request kódem nebo datovým URI.

## Priorita a importance

Na starších systémech má význam priorita konkrétní notifikace. Od API 26 rozhoduje především **importance kanálu**, které ovlivňuje vyrušení, zvuk a další chování. Nastavení může změnit uživatel; aplikace nemůže předpokládat, že každé `notify` skutečně vyvolá zvuk nebo viditelné upozornění.

## Kanál, obsah a opakovaná aktualizace

Kanál odpovídá druhu upozornění, například zprávám nebo dokončeným stahováním. Nevytváříme nový kanál pro každou jednotlivou zprávu. Jeho vytvoření se stejným ID lze opakovat, ale aplikace tím nepřepíše uživatelovu volbu důležitosti nebo zvuku. Proto mají kanály mít stabilní a srozumitelný význam.

U stahování opakovaně posíláme notifikaci se stejným ID a měníme **`setProgress(max, progress, false)`**. `setOnlyAlertOnce(true)` omezí opakované vyrušení při průběžných změnách. Po dokončení lze průběh odstranit a nabídnout otevření souboru. `BigTextStyle`, `BigPictureStyle` nebo `MessagingStyle` určují podobu rozbaleného obsahu.

Kliknutí na celé upozornění a jeho tlačítka mohou mít různé PendingIntenty. Tlačítko Pozastavit například pošle broadcast, zatímco obsah otevře Activity. Pro přímou odpověď může systém potřebovat **mutable** PendingIntent; u běžného otevření detailu je vhodná neměnná varianta. Příznaky proto vybíráme podle skutečné potřebné akce.

## Proč se dva různé detaily mohou otevřít stejně

Představ si dvě notifikace, každá pro jinou poznámku. Pokud jejich PendingIntenty mají shodnou identitu a liší se jen extras, systém je může chápat jako stejný token. `FLAG_UPDATE_CURRENT` pak přepíše extras a obě upozornění mohou otevřít poslední poznámku. Řešením je rozlišit identitu akce například request kódem nebo vhodným datovým URI.

**ID notifikace a identita PendingIntentu jsou odlišné mechanismy.** Různá ID zobrazí dvě upozornění, ale sama ještě nezaručují dvě nezávislé cílové akce. Obráceně lze jednou notifikací zobrazovat průběh a postupně aktualizovat její obsah se stejným ID.

Vytvoření kanálu, získání oprávnění a sestavení obsahu představují další samostatné kroky. Správný builder neopraví neexistující kanál a zvýšení priority neobejde uživatelovo vypnutí upozornění. Kliknutí také není jediný způsob odstranění: uživatel může upozornění odsunout a aplikace ho může zrušit programově. Důležitá data proto nesmějí existovat jen uvnitř právě zobrazené notifikace.

## Otázky k procvičení

Proč nestačí na novém Androidu zvýšit prioritu builderu, když má kanál nízkou importance?

## Zdroje

Hlavní zdroj: PDF 7, str. 35–42.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](19%20-%20Notifikace%20a%20PendingIntent.md#19-notifikace-vytvo%C5%99en%C3%AD-pendingintent-priority)

[← 18 - Service metody spouštění a vazba na Activity](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [20 - Broadcast →](20%20-%20Broadcast.md)
