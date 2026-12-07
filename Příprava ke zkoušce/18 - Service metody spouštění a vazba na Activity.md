# 18. Service, metody, spouštění, návratové hodnoty, flags, vazba na Activity

[← 17 - Service princip a životní cyklus](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [19 - Notifikace a PendingIntent →](19%20-%20Notifikace%20a%20PendingIntent.md)

## Obsah

- [Spuštění a ukončení](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md#spu%C5%A1t%C4%9Bn%C3%AD-a-ukon%C4%8Den%C3%AD)
- [onCreate a onStartCommand](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md#oncreate-a-onstartcommand)
- [Návratové hodnoty onStartCommand](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md#n%C3%A1vratov%C3%A9-hodnoty-onstartcommand)
- [Flags a startId](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md#flags-a-startid)
- [Připojení Activity](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md#p%C5%99ipojen%C3%AD-activity)
- [onUnbind a onRebind](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md#onunbind-a-onrebind)
- [Binder a předání výsledků](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md#binder-a-p%C5%99ed%C3%A1n%C3%AD-v%C3%BDsledk%C5%AF)
- [Otázky k procvičení](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md#zdroje)

## Spuštění a ukončení

- **`startService(intent)`** - požadavek na start služby tam, kde to systém dovolí.
- **`startForegroundService(intent)`** - start s očekáváním foreground režimu. Služba musí v systémovém limitu zavolat `startForeground` s notifikací.
- **`stopService(intent)`** - zastavení z klienta.
- **`stopSelf()`** - služba ukončí svou started činnost sama.

Službu oslovuju explicitním Intentem. Stejná instance může přijmout více startů.

## onCreate a onStartCommand

- **`onCreate()`** - příprava nové instance, jednou pro její vznik.
- **`onStartCommand(intent, flags, startId)`** - každý startovací požadavek.
- **Intent** - co se má provést a s jakými daty.
- **Flags** - okolnosti doručení požadavku.
- **StartId** - identifikátor startovacího požadavku.
- **Návratová konstanta** - jak se systém má pokusit službu obnovit po ukončení procesu.

## Návratové hodnoty onStartCommand

- **`START_NOT_STICKY`** - bez dalších požadavků službu běžně znovu nevytvářet.
- **`START_STICKY`** - pokusit se službu obnovit; při obnově může být Intent `null`.
- **`START_REDELIVER_INTENT`** - pokusit se o obnovu a znovudoručení nedokončeného Intentu.

Nejde o záruku dokončení úlohy. Znovudoručená operace se může provést opakovaně.

Příklad: „nastav hlasitost na 30 %“ lze opakovat bez dalšího zvýšení. „Přičti jednu objednávku“ by při opakování mohlo vytvořit duplicitu; potřebuji identitu operace a kontrolu výsledku.

## Flags a startId

- **`START_FLAG_REDELIVERY`** - znovudoručení Intentu.
- **`START_FLAG_RETRY`** - opakovaný pokus.
- **`stopSelf(startId)`** - zastaví službu jen při odpovídajícím nejnovějším startu. Dokončení staršího požadavku tak nemusí zastavit novější práci.

`START_STICKY` je návrat z callbacku, `START_FLAG_RETRY` vstupní okolnost a `BIND_AUTO_CREATE` příznak připojení. Každý patří do jiné části API.

## Připojení Activity

**Bound služba poskytuje rozhraní přes IBinder.** Klient používá ServiceConnection.

```text
Activity: bindService(intent, connection, BIND_AUTO_CREATE)
Service:  onBind(intent) → IBinder
Activity: onServiceConnected(name, binder)
          používání rozhraní
Activity: unbindService(connection)
```

- Připojení je asynchronní. Službu používám až po `onServiceConnected`.
- **`BIND_AUTO_CREATE`** - umožní vytvoření služby pro vazbu. Nenahrazuje started požadavek a samo nevolá `onStartCommand`.
- **`onServiceDisconnected`** - neočekávaná ztráta spojení; ne potvrzení běžného unbind.
- Bind a unbind páruju podle potřebné životnosti klienta.

## onUnbind a onRebind

`onUnbind` přijde po odpojení všech klientů. Pokud služba dál žije a metoda vrátí `true`, další připojení může vyvolat `onRebind`.

Started služba může pokračovat bez klienta. Naopak odpojení posledního klienta u čistě bound služby běžně vede k jejímu zániku.

## Binder a předání výsledků

- **Lokální Binder** - zpřístupní metody ve stejném procesu. Volání samo o sobě není asynchronní.
- **Mezi procesy** - potřebuju IPC, například AIDL nebo Messenger.
- **Stav zpět do UI** - listener, StateFlow nebo sdílená databáze pozorovaná obrazovkou.
- Listener odregistruju, aby služba nedržela starou Activity.
- Pracovní scope služby zruším při řádném ukončení.

Samostatně řeším start práce, připojení klienta, odběr výsledků a podmínku ukončení.

## Otázky k procvičení

1. Jak se liší návratová hodnota onStartCommand, jeho flags a startId?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Návratová konstanta, například <code>START_STICKY</code>, určuje pravidla pokusu o obnovu služby. Flags popisují okolnosti doručení, například znovudoručení. StartId identifikuje konkrétní startovací požadavek a lze ho využít v <code>stopSelf(startId)</code>, aby dokončení starší práce nezastavilo novější požadavek.</p>
   </details>

2. Proč po bindService nemůžeš službu hned používat a který callback oznámí připravené spojení?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Připojení je asynchronní, takže po návratu z <code>bindService</code> ještě nemusím mít dostupný Binder. Na připravené spojení upozorní <code>ServiceConnection.onServiceConnected</code>. Do té doby klient například nepovolí tlačítka ovládající službu; vazbu později ukončí přes <code>unbindService</code>.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 7, str. 23–29.

[↑ Na začátek](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md#18-service-metody-spou%C5%A1t%C4%9Bn%C3%AD-n%C3%A1vratov%C3%A9-hodnoty-flags-vazba-na-activity)

[← 17 - Service princip a životní cyklus](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [19 - Notifikace a PendingIntent →](19%20-%20Notifikace%20a%20PendingIntent.md)
