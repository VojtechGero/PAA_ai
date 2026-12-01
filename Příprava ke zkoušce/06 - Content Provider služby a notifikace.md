# Content Provider, služby a notifikace

[← Předchozí téma](05%20-%20Persistence%20soubory%20SQLite%20a%20Room.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [Úvod repozitáře](../README.md) · [Další téma →](07%20-%20Broadcast%20a%20widgety.md)

**Okruhy 15–19** · přibližně 2 minuty

Zdroj: PDF 7, str. 4–42.

## Content Provider a Content Resolver

**Provider data poskytuje, Resolver je klient.** Jiná aplikace neotevírá cizí soukromou databázi, ale zavolá `context.contentResolver.query(...)`. Příklady jsou kontakty a MediaStore.

`content://cz.example.provider/notes/7` znamená schéma **content**, identifikátor provideru **authority**, kolekci **notes** a ID **7**. Není to internetová URL.

**UriMatcher** přiřazuje vzorům kódy: `notes` = kolekce, `notes/#` = číselné ID, `*` = textová část. Provider podle kódu rozhodne, co obsloužit.

## Integrace provideru s daty a pozorování změn

Provider implementuje `onCreate`, `query`, `insert`, `update`, `delete`, `getType`. Uvnitř může používat SQLite/Room, soubory i jiné zdroje; klient jejich implementaci nezná.

`query` vrací **Cursor**, `insert` URI nového záznamu, update/delete počet změněných řádků. Provider je v manifestu jako `<provider>` s authority; přístup chrání export a oprávnění. Po změně volá `notifyChange`, klient reaguje přes **ContentObserver**. Dotazy mimo UI vlákno, Cursor zavřít.

## Service

Service je komponenta **bez vlastního UI**, například pro přehrávání hudby. **Není to vlákno:** její callbacky běží standardně na main threadu; dlouhou práci musím přesunout jinam. Deklaruje se jako `<service>` v manifestu.

- **Started:** `startService` → `onCreate` → `onStartCommand`; končí `stopSelf`/`stopService`.
- **Bound:** `bindService` → `onCreate` → `onBind`; žije podle připojených klientů.
- **Foreground:** uživatelsky patrná činnost s notifikací; vyšší důležitost, ne nesmrtelnost. Startování na pozadí má omezení.

## Řízení a vazba služby na Activity

`onStartCommand(intent, flags, startId)` dostane každý startovací požadavek; další start nevytváří další instanci.

| Návrat | Chování po ukončení systémem |
| --- | --- |
| START_NOT_STICKY | Obvykle neobnovovat bez dalších požadavků |
| START_STICKY | Pokusit se obnovit; Intent může být null |
| START_REDELIVER_INTENT | Obnovit a znovu doručit nedokončený požadavek |

`flags` obsahují například `START_FLAG_REDELIVERY` (znovudoručení) nebo `START_FLAG_RETRY` (opakovaný pokus). `startId` rozlišuje požadavky. Žádná varianta není absolutní záruka dokončení.

Vázání: `bindService(..., BIND_AUTO_CREATE)` → **ServiceConnection.onServiceConnected** dostane **IBinder**. Activity se odpojí přes `unbindService`; poslední odpojení může službu ukončit, pokud není také started. `onDestroy` slouží k úklidu. Odložitelnou práci přežívající proces řeší WorkManager.

## Notifikace a PendingIntent

Notifikace upozorní uživatele mimo obrazovku aplikace. Postup: vytvořit **NotificationChannel** (API 26+), zajistit `POST_NOTIFICATIONS` (běžně runtime od API 33), sestavit `NotificationCompat.Builder` s ikonou/titulkem/textem a zavolat `notify(id, notification)`.

**PendingIntent** je systémový token pro pozdější provedení Intentu pod identitou tvůrce — třeba otevření detailu po kliknutí. Varianty: `getActivity`, `getService`, `getBroadcast`. Běžně `FLAG_IMMUTABLE`; `FLAG_UPDATE_CURRENT` aktualizuje extras existujícího tokenu.

**Priority** řídí starší notifikace, od API 26 je zásadní **importance kanálu**, které může upravit uživatel. Stejné ID aktualizuje notifikaci, jiné vytvoří další.

---

[← Předchozí téma](05%20-%20Persistence%20soubory%20SQLite%20a%20Room.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [Úvod repozitáře](../README.md) · [Další téma →](07%20-%20Broadcast%20a%20widgety.md)
