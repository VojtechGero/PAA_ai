# Otázky 16–18

[← Otázky 13–15](13-15%20-%20SQLite%2C%20Room%2C%20UriMatcher.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 19–21 →](19-21%20-%20Notifikace%2C%20Broadcast%2C%20BroadcastReceiver.md)

Každá otázka má vlastní výklad. Čísla odpovídají pořadí ve zkouškovém zadání. Ukázky jsou zkrácené a vynechávají importy nebo okolní projekt.

- [16. Content Provider / Resolver, integrace s datovými zdroji](16-18%20-%20Integrace%20provideru%2C%20Service.md#ot%C3%A1zka-16-content-provider--resolver-integrace-s-datov%C3%BDmi-zdroji)
- [17. Service, rozdíl oproti ostatním komponentám, životní cyklus, manifest](16-18%20-%20Integrace%20provideru%2C%20Service.md#ot%C3%A1zka-17-service-rozd%C3%ADl-oproti-ostatn%C3%ADm-komponent%C3%A1m-%C5%BEivotn%C3%AD-cyklus-manifest)
- [18. Service, metody, spouštění, návratové hodnoty, flags, vazba na Activity](16-18%20-%20Integrace%20provideru%2C%20Service.md#ot%C3%A1zka-18-service-metody-spou%C5%A1t%C4%9Bn%C3%AD-n%C3%A1vratov%C3%A9-hodnoty-flags-vazba-na-activity)

---

## Otázka 16: Content Provider / Resolver, integrace s datovými zdroji

ContentProvider odděluje **veřejné rozhraní dat** od jejich vnitřního uložení. Klient používá content URI a operace resolveru, zatímco provider může uvnitř pracovat se SQLite, Room, soubory nebo jiným zdrojem.

### Cesta požadavku

```text
Klient → ContentResolver → ContentProvider → konkrétní úložiště
Klient ← Cursor / URI / počet změněných řádků ← Provider
```

Provider dědí z `ContentProvider` a implementuje základní metody:

| Metoda | Úloha a výsledek |
| --- | --- |
| `onCreate` | Inicializace provideru. |
| `query` | Výběr dat; vrací Cursor. |
| `insert` | Vložení; při úspěchu vrací URI nového záznamu. |
| `update`, `delete` | Změna nebo odstranění; vrací počet ovlivněných řádků. |
| `getType` | MIME typ dat adresovaných URI. |

`query` může přijmout **projection** pro výběr sloupců, podmínku s argumenty a řazení. Například položkové URI přeloží provider na dotaz s podmínkou podle ID. Pokud uvnitř používá Room, musí jeho objekty či dotazy přizpůsobit rozhraní provideru; klient stále očekává Cursor.

### Manifest a ochrana přístupu

```xml
<provider
    android:name=".NotesProvider"
    android:authorities="cz.example.notes"
    android:exported="false" />
```

Zpřístupnění jiným aplikacím vyžaduje vědomě nastavit export, oprávnění nebo dočasné granty pro URI. Provider ověřuje i vstupní data, sloupce a povolené operace. Kdo smí číst, nemusí automaticky smět zapisovat.

### Oznámení změn

Po zápisu může provider zavolat `contentResolver.notifyChange(uri, null)`. Klient si přes **ContentObserver** zaregistruje zájem o změny a data znovu načte. U Cursoru lze nastavit notifikační URI, aby sledování odpovídalo konkrétním datům.

Dotazy mohou být pomalé, proto je klient nemá provádět na UI vlákně. Cursor musí po použití zavřít. Provider musí počítat se souběžnými požadavky a nesmí dlouho inicializovat své prostředky na hlavním vlákně.

### Jak přeložit požadavek na databázovou operaci

Při `query` kolekce provider vybere tabulku, povolené sloupce, podmínku a řazení. Při položkovém URI přidá omezení podle ID. **Projection** je seznam vracených sloupců, **selection** podmínka a **selectionArgs** její parametry. Pokud klient potřebuje jen názvy, nemusí provider vracet všechny velké sloupce.

Po úspěšném zápisu vzniká dvojice kroků: uložit změnu a **oznámit změněné URI**. Dotazovaný Cursor může mít nastavené notifikační URI a klientův ContentObserver díky tomu ví, co znovu načíst. Observer však obvykle nepřenáší celý nový seznam; oznámení znamená, že dříve načtený stav může být neaktuální.

Implementace musí zvládat souběžná volání, například dva klienty měnící stejnou kolekci. Nestačí chránit jen obrazovku, ze které zápis vzniká. Systémová komunikace také automaticky neudělá klientovo volání asynchronním: čekání na IPC a disk stále může blokovat volající vlákno. Registraci observeru proto vážeme na životní cyklus a dotaz přesouváme mimo UI.

**Zkus si odpovědět:** Jak se klient dozví, že se data změnila, aniž by znal použitou databázi?

*Hlavní zdroj: PDF 7, str. 13–19.*

[↑ Obsah tohoto souboru](16-18%20-%20Integrace%20provideru%2C%20Service.md#ot%C3%A1zky-1618)

---

## Otázka 17: Service, rozdíl oproti ostatním komponentám, životní cyklus, manifest

**Service** je komponenta pro činnost bez vlastního UI. Může například zajišťovat přehrávání, ke kterému se obrazovka jen připojuje. Activity řeší interakci, receiver krátce reaguje na událost a provider poskytuje data; služba má vlastní životní cyklus pro probíhající činnost nebo obsluhu klientů.

### Started, bound a foreground

**Started service** obdrží startovací požadavek. Může pokračovat i po odchodu volající Activity a musí být ukončena přes `stopSelf()` nebo `stopService()`.

**Bound service** poskytuje rozhraní připojeným klientům přes `IBinder`. Pokud není zároveň started, obvykle zanikne po odpojení posledního klienta.

**Foreground service** provádí činnost patrnou uživateli a je spojena s notifikací. Jde o režim důležitosti, který lze kombinovat se startem a vázáním. Neznamená trvalou záruku běhu. Spouštění služeb z pozadí a foreground režim mají podle verze systému další pravidla a požadavky.

### Životní cyklus

```text
Started: první start → onCreate → onStartCommand
         další starty → další onStartCommand
         zastavení → onDestroy

Bound:   první připojení → onCreate → onBind
         odpojení posledního klienta → onUnbind
         zánik, pokud služba není také started → onDestroy
```

`onCreate` se volá pro novou instanci, nikoli při každém startovacím požadavku. Po ukončení procesu nemusí `onDestroy` přijít.

### Deklarace a vykonávání práce

```xml
<service
    android:name=".PlaybackService"
    android:exported="false" />
```

Foreground služba může vyžadovat také odpovídající typ a oprávnění. **Service není pracovní vlákno.** Callbacky standardně běží na hlavním vlákně svého procesu, proto blokující práci přesouváme na vhodný dispatcher nebo pracovní vlákno.

Pro odložitelnou práci, kterou lze naplánovat a která má přežít proces, například synchronizaci při dostupné síti, se často hodí **WorkManager**. Samotné založení služby problém dlouhé práce automaticky nevyřeší.

### Přehrávač jako příklad kombinované služby

Uživatel zahájí přehrávání a služba zůstává **started**, aby hudba pokračovala po zavření obrazovky. Activity se k ní naváže, získá ovládání a zobrazuje stav. Když Activity zmizí, odpojí se, ale přehrávání tím nekončí. Při explicitním zastavení přehrávání se ukončí started činnost; pokud zůstává navázaný klient, je potřeba zohlednit i tuto vazbu.

Foreground režim vyjadřuje, že uživatel o probíhající činnosti ví. Neřeší vlastní vykonávání výpočtu ani automatickou persistenci rozpracovaných dat. Typ služby v manifestu má odpovídat činnosti, například přehrávání nebo poloze; odlišné činnosti mají odlišná oprávnění a systémová omezení.

Pro krátké načtení detailu na obrazovce je obvykle vhodná korutina ve ViewModelu, pro odloženou synchronizaci WorkManager a pro průběžnou uživatelsky patrnou činnost odpovídající služba. **Životnost úlohy, viditelnost pro uživatele a volba vlákna jsou tři samostatná rozhodnutí.**

**Zkus si odpovědět:** Proč síťový požadavek spuštěný přímo v callbacku služby stále může zablokovat UI?

*Hlavní zdroj: PDF 7, str. 21–25, 30–33. Doplňující upřesnění: [služby](https://developer.android.com/develop/background-work/services).*

[↑ Obsah tohoto souboru](16-18%20-%20Integrace%20provideru%2C%20Service.md#ot%C3%A1zky-1618)

---

## Otázka 18: Service, metody, spouštění, návratové hodnoty, flags, vazba na Activity

Službu lze **spustit požadavkem** nebo se k ní **připojit jako klient**. Started služba přijímá Intenty v `onStartCommand`; bound služba vystavuje rozhraní v `onBind`. Jeden objekt služby může současně obsluhovat oba způsoby.

### Start a důležité metody

`startService(explicitIntent)` požádá o start tam, kde to systém dovolí. Pro foreground službu existuje `startForegroundService`; služba pak musí v systémovém limitu zavolat `startForeground` s notifikací.

`onCreate` připraví novou instanci. **`onStartCommand(intent, flags, startId)`** dostává jednotlivé požadavky a vrací způsob případné obnovy po ukončení procesu systémem.

| Návratová konstanta | Smysl |
| --- | --- |
| `START_NOT_STICKY` | Bez dalších požadavků službu běžně znovu nevytvářet. |
| `START_STICKY` | Pokusit se službu obnovit; při obnově může být Intent `null`. |
| `START_REDELIVER_INTENT` | Pokusit se o obnovu a znovudoručení nedokončeného Intentu. |

Tyto hodnoty nejsou záruka dokončení. Vstupní **`flags`** popisují okolnosti doručení: `START_FLAG_REDELIVERY` znovudoručení a `START_FLAG_RETRY` opakovaný pokus. **`startId`** identifikuje požadavek. `stopSelf(startId)` pomáhá zabránit zastavení služby kvůli dokončení staršího požadavku, když už přišel novější.

### Vazba na Activity

```text
Activity: bindService(intent, connection, BIND_AUTO_CREATE)
Service:  onBind(intent) → IBinder
Activity: onServiceConnected(name, binder)
          ... volání rozhraní služby ...
Activity: unbindService(connection)
```

**ServiceConnection** informuje klienta o spojení. Pro lokální službu může vlastní Binder zpřístupnit její metody; mezi procesy je potřeba odpovídající IPC rozhraní. Samotné volání lokální metody přes Binder z něj neudělá asynchronní práci.

Připojení je nutné párovat s odpojením, například podle viditelnosti Activity. `onServiceDisconnected` slouží pro neočekávanou ztrátu spojení, ne jako potvrzení vlastního `unbindService`. Pokud je služba zároveň started, odpojení posledního klienta samo o sobě její started život neukončí.

### Asynchronní připojení a cesta výsledku zpět

Po `bindService` ještě nemusí být služba dostupná. Ovládací prvky klienta mají počkat na **`onServiceConnected`**, případně do té doby zobrazit nepřipravený stav. `BIND_AUTO_CREATE` může vytvořit instanci služby, ale nepředstavuje started požadavek a nevolá místo něj `onStartCommand`.

`onUnbind` oznamuje odpojení všech klientů. Pokud služba dále žije a `onUnbind` vrátí `true`, další připojení může vést do `onRebind`. Běžný lokální Binder předává reference jen v rámci stejného procesu; pro oddělené procesy potřebujeme IPC, například AIDL nebo Messenger.

Zpátky do Activity lze stav předat listenerem nebo StateFlow. Listener je nutné odregistrovat, aby služba nedržela zaniklou Activity. Jinou možností je sdílené repository: služba zapisuje do databáze a obrazovka pozoruje stejné údaje. Ve službě je také nutné spravovat vlastní pracovní scope a při řádném zániku zrušit jeho úlohy.

**Zkus si odpovědět:** Jaký je rozdíl mezi návratem `START_STICKY`, parametrem `flags` a příznakem `BIND_AUTO_CREATE`?

*Hlavní zdroj: PDF 7, str. 23–29.*

[↑ Obsah tohoto souboru](16-18%20-%20Integrace%20provideru%2C%20Service.md#ot%C3%A1zky-1618)

---

[← Otázky 13–15](13-15%20-%20SQLite%2C%20Room%2C%20UriMatcher.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 19–21 →](19-21%20-%20Notifikace%2C%20Broadcast%2C%20BroadcastReceiver.md)
