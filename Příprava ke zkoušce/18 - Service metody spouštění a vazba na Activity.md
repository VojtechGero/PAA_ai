# 18. Service, metody, spouštění, návratové hodnoty, flags, vazba na Activity

[← 17 - Service princip a životní cyklus](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [19 - Notifikace a PendingIntent →](19%20-%20Notifikace%20a%20PendingIntent.md)

Službu lze **spustit požadavkem** nebo se k ní **připojit jako klient**. Started služba přijímá Intenty v `onStartCommand`; bound služba vystavuje rozhraní v `onBind`. Jeden objekt služby může současně obsluhovat oba způsoby.

## Obsah

- [Start a důležité metody](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md#start-a-d%C5%AFle%C5%BEit%C3%A9-metody)
- [Vazba na Activity](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md#vazba-na-activity)
- [Asynchronní připojení a cesta výsledku zpět](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md#asynchronn%C3%AD-p%C5%99ipojen%C3%AD-a-cesta-v%C3%BDsledku-zp%C4%9Bt)
- [StartId, flags a návrat popisují různé věci](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md#startid-flags-a-n%C3%A1vrat-popisuj%C3%AD-r%C5%AFzn%C3%A9-v%C4%9Bci)
- [Otázky k procvičení](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md#zdroje)

## Start a důležité metody

`startService(explicitIntent)` požádá o start tam, kde to systém dovolí. Pro foreground službu existuje `startForegroundService`; služba pak musí v systémovém limitu zavolat `startForeground` s notifikací.

`onCreate` připraví novou instanci. **`onStartCommand(intent, flags, startId)`** dostává jednotlivé požadavky a vrací způsob případné obnovy po ukončení procesu systémem.

| Návratová konstanta | Smysl |
| --- | --- |
| `START_NOT_STICKY` | Bez dalších požadavků službu běžně znovu nevytvářet. |
| `START_STICKY` | Pokusit se službu obnovit; při obnově může být Intent `null`. |
| `START_REDELIVER_INTENT` | Pokusit se o obnovu a znovudoručení nedokončeného Intentu. |

Tyto hodnoty nejsou záruka dokončení. Vstupní **`flags`** popisují okolnosti doručení: `START_FLAG_REDELIVERY` znovudoručení a `START_FLAG_RETRY` opakovaný pokus. **`startId`** identifikuje požadavek. `stopSelf(startId)` pomáhá zabránit zastavení služby kvůli dokončení staršího požadavku, když už přišel novější.

## Vazba na Activity

```text
Activity: bindService(intent, connection, BIND_AUTO_CREATE)
Service:  onBind(intent) → IBinder
Activity: onServiceConnected(name, binder)
          ... volání rozhraní služby ...
Activity: unbindService(connection)
```

**ServiceConnection** informuje klienta o spojení. Pro lokální službu může vlastní Binder zpřístupnit její metody; mezi procesy je potřeba odpovídající IPC rozhraní. Samotné volání lokální metody přes Binder z něj neudělá asynchronní práci.

Připojení je nutné párovat s odpojením, například podle viditelnosti Activity. `onServiceDisconnected` slouží pro neočekávanou ztrátu spojení, ne jako potvrzení vlastního `unbindService`. Pokud je služba zároveň started, odpojení posledního klienta samo o sobě její started život neukončí.

## Asynchronní připojení a cesta výsledku zpět

Po `bindService` ještě nemusí být služba dostupná. Ovládací prvky klienta mají počkat na **`onServiceConnected`**, případně do té doby zobrazit nepřipravený stav. `BIND_AUTO_CREATE` může vytvořit instanci služby, ale nepředstavuje started požadavek a nevolá místo něj `onStartCommand`.

`onUnbind` oznamuje odpojení všech klientů. Pokud služba dále žije a `onUnbind` vrátí `true`, další připojení může vést do `onRebind`. Běžný lokální Binder předává reference jen v rámci stejného procesu; pro oddělené procesy potřebujeme IPC, například AIDL nebo Messenger.

Zpátky do Activity lze stav předat listenerem nebo StateFlow. Listener je nutné odregistrovat, aby služba nedržela zaniklou Activity. Jinou možností je sdílené repository: služba zapisuje do databáze a obrazovka pozoruje stejné údaje. Ve službě je také nutné spravovat vlastní pracovní scope a při řádném zániku zrušit jeho úlohy.

## StartId, flags a návrat popisují různé věci

`startId` identifikuje konkrétní startovací požadavek. `flags` říká, za jakých okolností byl požadavek doručen. Návratová konstanta z `onStartCommand` dává systému instrukci pro případnou obnovu. Zaměnit tyto tři role znamená například očekávat, že `START_STICKY` je příznak předávaný do `bindService`, přestože jde o úplně jinou část API.

Při znovudoručení může být stejná operace provedena znovu. U akce „nastav hlasitost na 30 %“ je opakování přirozeně jiné než u „zvyš počet objednávek o jedna“. Pokud znovudoručení nesmí vytvořit duplicitu, musí návrh znát identitu operace a uložený výsledek. Restart režim sám tuto aplikační logiku nezařídí.

Také Binder připojení není vlastnictví started části služby. Klient může ukončit spojení a služba dál běží; naopak pouhé navázání nemusí spustit činnost očekávanou v `onStartCommand`. Při návrhu se proto zvlášť popisuje spuštění práce, vystavení rozhraní, odběr stavu a podmínka definitivního ukončení.

## Otázky k procvičení

Jaký je rozdíl mezi návratem `START_STICKY`, parametrem `flags` a příznakem `BIND_AUTO_CREATE`?

## Zdroje

Hlavní zdroj: PDF 7, str. 23–29.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md#18-service-metody-spou%C5%A1t%C4%9Bn%C3%AD-n%C3%A1vratov%C3%A9-hodnoty-flags-vazba-na-activity)

[← 17 - Service princip a životní cyklus](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [19 - Notifikace a PendingIntent →](19%20-%20Notifikace%20a%20PendingIntent.md)
