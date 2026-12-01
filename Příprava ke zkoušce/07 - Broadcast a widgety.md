# Broadcast a widgety

[← Předchozí téma](06%20-%20Content%20Provider%20slu%C5%BEby%20a%20notifikace.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [Úvod repozitáře](../README.md) · [Další téma →](08%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20korutiny%20a%20Flow.md)

**Okruhy 20–21, 30–31** · přibližně 2 minuty

Broadcast: PDF 9, str. 3–23. **Widgety jsou doplněné z oficiální dokumentace**, v dodaných PDF nemají vlastní výklad.

## Broadcast a registrace příjemců

Broadcast je oznámení události přes Intent: například „telefon dokončil start“. Funguje jako **publish–subscribe** — odesílatel a příjemci se nemusí přímo znát.

- **Staticky:** `<receiver>` a intent-filter v manifestu. Systém může spustit proces příjemce; většina implicitních broadcastů má od API 26 omezení, existují výjimky.
- **Dynamicky:** registrace v kódu přes `registerReceiver`, příjem během registrace. Musím zavolat `unregisterReceiver`, typicky pár onStart/onStop.

**Normal:** `sendBroadcast`, bez definovaného pořadí příjemců. **Ordered:** `sendOrderedBroadcast`, postupné zpracování s výsledkem a možností přerušení. Podle přednášky od Androidu 16 nelze spoléhat na priority mezi různými procesy.

## Data oprávnění a životnost receiveru

Receiver přepisuje **`onReceive(context, intent)`**. Akci čte z `intent.action`, hodnoty z extras, například `getIntExtra`. Volání standardně běží na hlavním vlákně a musí být krátké.

`goAsync()` dovolí krátké dokončení mimo callback, ale vyžaduje `finish()` a neruší časový limit. Delší práci předám WorkManageru; obyčejně spuštěné vlákno po návratu z receiveru nezaručuje život procesu.

**Zabezpečení:** `setPackage` omezí doručení na balíček; `exported` / registrační EXPORTED či NOT_EXPORTED řídí vnější dostupnost. Oprávnění u `sendBroadcast` omezuje **příjemce**, oprávnění vyžadované receiverem omezuje **odesílatele**. Pro interní stav je často jednodušší Flow než broadcast.

## Widgety na domovské obrazovce

App widget je **malý přehled či ovládání aplikace na ploše**, třeba počasí nebo přehrávač. Není to obyčejný Button uvnitř Activity.

Typy: **informační** (počasí), **kolekční** (seznam úkolů), **ovládací** (play/pause), **hybridní** (kombinace). Hostem je typicky launcher. [Přehled widgetů](https://developer.android.com/develop/ui/views/appwidgets/overview).

## Implementace widgetu

1. Připravit XML vzhled v `res/layout` — podporované prvky pro **RemoteViews**.
2. Přidat metadata **AppWidgetProviderInfo** v `res/xml`: velikost, layout, aktualizace.
3. Implementovat **AppWidgetProvider**, potomka BroadcastReceiveru; zejména `onUpdate`.
4. Zaregistrovat `<receiver>` s akcí APPWIDGET_UPDATE a metadata odkazem v manifestu.
5. Naplnit RemoteViews a předat je `AppWidgetManager.updateAppWidget`. Kliknutí řešit PendingIntentem.

Základ a omezení RemoteViews: [Create a basic widget](https://developer.android.com/develop/ui/views/appwidgets).

`onEnabled` reaguje na první instanci, `onDeleted` na odstranění instance, `onDisabled` na odstranění poslední. Dlouhá práce nepatří do receiveru. `updatePeriodMillis` nepodporuje interval pod 30 minut; nula vypne pravidelné aktualizace. [Aktualizace widgetů](https://developer.android.com/develop/ui/views/appwidgets/advanced).

Alternativa **Jetpack Glance** umožňuje popsat widget Kotlin API ve stylu Compose; nejde o libovolné Compose UI z Activity. [Glance](https://developer.android.com/develop/ui/compose/glance).

---

[← Předchozí téma](06%20-%20Content%20Provider%20slu%C5%BEby%20a%20notifikace.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [Úvod repozitáře](../README.md) · [Další téma →](08%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20korutiny%20a%20Flow.md)
