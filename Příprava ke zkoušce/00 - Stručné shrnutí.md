[← Rozcestník](00%20-%20Rozcestn%C3%ADk.md)

**Předtermín: otázky 1–30.** Otázky 31–35 jsou mimo předtermín. Nadpis otevře podrobný výklad se zdroji.

# 01. [Platforma Android, verze, architektura, nástroje pro vývoj](01%20-%20Platforma%20Android.md)

Android je systém na linuxovém jádře. Jeho otevřený základ je AOSP, Google služby jsou další vrstva.

Verze:

- `compileSdk` – verze API, proti které kompiluju.
- `targetSdk` – chování systému, se kterým aplikace počítá, třeba u oprávnění.
- `minSdk` – nejstarší podporované API. Na starším telefonu musím hlídat dostupnost novějších metod.

Architektura:

Linux → HAL (abstrakce hardwaru) → nativní knihovny + ART → framework → aplikace.

Nástroje a balíčky:

- Android Studio – vývoj, ladění, logy.
- Gradle – sestavení a závislosti.
- ADB – spojení počítače s mobilem.
- APK se instaluje, AAB je bundle pro vytvoření vhodných APK.

# 02. [Základní komponenty aplikace, manifest, oprávnění](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md)

Komponenta je část aplikace, kterou umí Android vytvořit a spustit.

- Activity – UI a interakce.
- Service – bez vlastního UI, třeba přehrávání hudby.
- BroadcastReceiver – krátká reakce na událost.
- ContentProvider – zpřístupní data přes URI.

## AndroidManifest.xml

Obsahuje deklarace komponent a požadavky aplikace. Receiver můžu registrovat také za běhu.

- `uses-permission` – jaké oprávnění chci. U nebezpečných oprávnění potřebuju také souhlas za běhu.
- `intent-filter` – na jaké požadavky komponenta reaguje, třeba otevření PDF.
- `uses-feature` – požadovaný hardware; může být i nepovinný.
- `exported` – zda komponentu mohou oslovit jiné aplikace.

# 03. [Aktivita, životní cyklus, důležité metody k překrytí](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md)

Activity obsahuje UI a může hostovat více obrazovek.

- První otevření: create → start → resume.
- Částečné překrytí: pause, potom zase resume.
- Úplné skrytí: pause → stop.
- Návrat ze stop: restart → start → resume.

Stopped neznamená zničená. Celý název callbacku má předponu `on`, například `onCreate`.

## Rotace a stav

Při běžné rotaci se Activity zničí a vytvoří znovu. ViewModel to přežije, běžné proměnné Activity ne.

- SavedStateHandle / Bundle – malé údaje pro obnovu obrazovky.
- Databáze / soubor – data, která mají zůstat dlouhodobě.
- Při ukončení procesu zanikne i ViewModel. `onDestroy` nemusí přijít.

# 04. [Android resources, modifikátory, jednotky a displeje](04%20-%20Resources%20a%20displeje.md)

Resources jsou texty, obrázky, layouty a další hodnoty oddělené od kódu.

- `layout` – rozvržení UI, `drawable` – obrázky a tvary, `values` – texty, barvy, rozměry.
- `R.string.name` je ID. Text získám přes `getString(...)`.

Varianty mají stejné ID, systém si vybere podle konfigurace:

- `values-cs` – čeština, `layout-land` – na šířku, `values-night` – tmavý režim.
- Výchozí varianta musí fungovat i bez odpovídajícího kvalifikátoru.

Jednotky:

- dp na rozměry, sp na text. Sp respektuje i velikost písma uživatele.
- Přepočet: px = dp × dpi / 160.

# 05. [UI, principy vývoje, základní komponenty a jejich životní cyklus](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md)

UI je strom. View je jeden prvek, ViewGroup obsahuje další prvky. Inflace převede XML na skutečné objekty.

Vykreslení:

- Measure – zjistí rozměry.
- Layout – rozmístí prvky.
- Draw – vykreslí je.
- `requestLayout` při změně rozměrů, `invalidate` při potřebě překreslení.

UI obsluhuje hlavní vlákno. Dlouhé čtení souboru nebo síť na něm zablokují i dotyky.

Dotykový cíl běžně alespoň 48 × 48 dp. Významová ikona potřebuje popis pro čtečku obrazovky.

# 06. [UI layouty, vazba na resources, typy layoutů](06%20-%20Layouty.md)

Layout určuje rozmístění prvků. XML je v `res/layout`.

- LinearLayout – řada nebo sloupec.
- FrameLayout – prvky nad sebou.
- RelativeLayout – poloha vůči jiným prvkům.
- ConstraintLayout – vazby mezi hranami prvků.
- GridLayout / TableLayout – mřížka / řádky tabulky.

Rozměry:

- `wrap_content` podle obsahu, `match_parent` podle rodiče.
- `0dp` v ConstraintLayoutu znamená podle vazeb, v LinearLayoutu s váhou podle rozděleného místa.
- Váhy 1 : 2 : 1 rozdělí přidělované místo na 25 : 50 : 25 %.
- Padding je uvnitř, margin vně. `GONE` uvolní místo, `INVISIBLE` ho nechá.

# 07. [UI, ListView, Adapter, ViewHolder](07%20-%20ListView%20Adapter%20a%20ViewHolder.md)

ListView si od adaptéru bere počet položek, data a podobu řádku.

- `getView` vytvoří nebo upraví řádek.
- `convertView` je už vytvořený řádek k dalšímu použití.
- ViewHolder si drží odkazy na prvky řádku, aby je pořád nehledal přes `findViewById`.

Při scrollování může stejné View zobrazovat jiný úkol. Musím proto vždy nastavit celý stav, i nezaškrtnutý checkbox.

Pozice není ID položky, po seřazení se změní. RecyclerView má ViewHolder přímo v API a LayoutManager řeší rozmístění.

# 08. [UI fragmenty, použití, asociace s Activity](08%20-%20Fragmenty.md)

Fragment je část UI hostovaná v Activity. Spravuje ho FragmentManager.

- `add`, `replace`, `remove` – změny fragmentů.
- `addToBackStack` – transakci lze vrátit tlačítkem Zpět.
- Parametry dávám do arguments/Bundle, třeba ID poznámky.

## Fragment a jeho View

Fragment může pořád existovat, i když jeho UI už zaniklo.

- Binding uvolním v `onDestroyView`.
- Data pro UI pozoruju přes `viewLifecycleOwner`.
- Po rotaci správce fragment obnoví. Počáteční přidávám jen při `savedInstanceState == null`, jinak by vznikla další kopie.

# 09. [UI, SAA, Jetpack Compose](09%20-%20SAA%20a%20Jetpack%20Compose.md)

SAA znamená jednu hlavní Activity, ale klidně mnoho obrazovek uvnitř.

- NavHost zobrazuje aktuální obrazovku.
- NavController řídí přechody a návraty.

## Jetpack Compose

UI píšu v Kotlinu jako funkce označené `@Composable`. Popisují, co zobrazit pro aktuální stav.

- Recomposition – nové vyhodnocení UI po změně sledovaného stavu.
- `remember` uchová hodnotu při recomposition.
- `rememberSaveable` pomůže obnovit malý stav po znovuvytvoření.
- State hoisting – stav má rodič, dítě dostane hodnotu a callback.

Síť nevolám přímo v těle composable, mohlo by se opakovat. Použiju třeba ViewModel nebo LaunchedEffect.

# 10. [Intenty, typy, použití s komponentami aplikace](10%20-%20Intenty.md)

Intent je zpráva s požadavkem na akci.

- Explicitní – řeknu přesnou komponentu, třeba DetailActivity.
- Implicitní – řeknu akci a data, aplikaci vybere systém, třeba otevření webu.
- Pokud vhodná Activity není, musím ošetřit `ActivityNotFoundException`.

Co předávám:

- Action říká co udělat, URI s čím, MIME typ jaký je obsah.
- Extras jsou malé hodnoty pod klíči. Nevybírají příjemce.
- Velká data raději přes URI nebo ID.

Výsledek dostanu později přes Activity Result API. ContentProvider se používá přes ContentResolver, ne přes start Intentem.

# 11. [Persistentní ukládání dat, obecný přehled, SharedPreferences](11%20-%20Persistence%20a%20SharedPreferences.md)

Preferences jsou malé úložiště klíč–hodnota, třeba nastavení motivu.

- Změny připravím přes Editor a `put...`.
- `apply` změní paměť hned, na disk zapisuje asynchronně. Nevrací výsledek zápisu.
- `commit` čeká na zápis a vrací Boolean. Může blokovat vlákno.

Kam co uložit:

- Nastavení do preferences / DataStore.
- Poznámky s dotazy a vztahy do Room.
- Fotografie a dokumenty do souborů.

DataStore nabízí Flow (proud hodnot v čase) a transakční změny. `MODE_PRIVATE` ani běžný DataStore automaticky nešifrují.

# 12. [Persistentní ukládání dat, práce se soubory, typy úložišť](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md)

- `filesDir` – soukromé soubory aplikace.
- `cacheDir` – dočasná data, systém je může smazat.
- `getExternalFilesDir` – vlastní soubory na externím svazku; externí neznamená nutně SD kartu nebo veřejný soubor.

Vlastní soubory aplikace běžně zmizí při odinstalaci. Export, který má uživateli zůstat, můžu uložit přes systémový výběr dokumentů.

## SAF (Storage Access Framework)

Systémové rozhraní Androidu pro výběr dokumentů a složek. Uživatel zvolí, co chce otevřít nebo kam uložit soubor, a aplikace dostane přístup k vybranému obsahu.

- SAF vrátí URI – adresu vybraného obsahu. Může jít i o dokument v cloudu.
- ContentResolver umí obsah tohoto URI otevřít. Čtu přes něj, ne automaticky přes `File(uri.path)`.
- MediaStore je pro sdílená média.
- FileProvider zpřístupní naši přílohu jiné aplikaci s dočasným oprávněním.
- Stream uzavřu přes `use`, blokující I/O přesunu mimo UI.

# 13. [Persistentní ukládání dat, SQLite, klady a zápory](13%20-%20SQLite.md)

SQLite je lokální relační databáze bez samostatného serveru.

- SQLiteOpenHelper řeší vytvoření a verzi schématu.
- Cursor obsahuje výsledek. Nejdřív posun na řádek, pak čtení, nakonec zavřít.
- Hodnoty do SQL přes parametry `?`, ne slepovat uživatelský vstup do řetězce.
- U update/delete pozor na WHERE, jinak můžu změnit všechny řádky.

Transakce provede související operace celé, nebo je vrátí zpět. Migrace změní schéma a zachová stará data.

Výhody: offline, dotazy, vztahy, transakce. Nevýhody přímého API: ruční SQL, Cursor a migrace.

# 14. [Persistentní ukládání dat, framework Room](14%20-%20Room.md)

Room je vrstva nad SQLite. Generuje přístupový kód a kontroluje podporované SQL při překladu.

- Entity – tabulka a sloupce.
- DAO – metody pro čtení a změny dat.
- Database – entity, verze a přístup k DAO.

Výsledky:

- Suspend metoda vrátí jeden výsledek.
- Flow dodává nový výsledek při změně sledovaných tabulek.

Databázovou instanci sdílím. Změna schématu potřebuje migraci.

`@Relation` sestaví související objekty, cizí klíč hlídá vazbu v databázi. To jsou dvě různé věci.

# 15. [Content Provider / Resolver, UriMatcher](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md)

Provider poskytuje data, Resolver je klientské rozhraní pro přístup k nim.

URI `content://cz.example.notes/notes/7`:

- `cz.example.notes` je authority provideru.
- `notes` je kolekce, `7` konkrétní položka.

## UriMatcher

Pozná vzor URI a vrátí číselný kód pro větev obsluhy.

- `notes/#` – číselný segment.
- `*` – textový segment.
- `NO_MATCH` – žádný podporovaný vzor.

Rozpoznaná cesta neříká, jestli položka existuje nebo má klient oprávnění. To musí ověřit provider a datový zdroj.

# 16. [Content Provider / Resolver, integrace s datovými zdroji](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md)

Klient jde přes Resolver do Provideru. Uvnitř může být SQLite, Room nebo soubor.

- Query vrací Cursor.
- Projection – požadované sloupce.
- Selection – podmínka, selectionArgs – její hodnoty.
- Insert vrací URI nové položky, update/delete počet změněných řádků.

## Změna dat

Provider po zápisu zavolá `notifyChange`. ContentObserver upozorní klienta, aby data načetl znovu.

Oznámení samo neposílá celý nový seznam. Dotaz může blokovat, takže ho nedělám na UI vlákně a Cursor po použití zavřu.

# 17. [Service, rozdíl oproti ostatním komponentám, životní cyklus, manifest](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md)

Service je komponenta bez vlastního UI, třeba přehrávač na pozadí. Sama nevytvoří pracovní vlákno, callbacky běžně běží na Main.

Druhy použití:

- Started – dostane start, může pokračovat bez Activity. Končí přes stopSelf/stopService.
- Bound – klienti se připojí k rozhraní. Čistě bound služba běžně končí po posledním klientovi.
- Foreground – uživatelsky patrná činnost s notifikací.

Služba může být started i bound současně. Odchod obrazovky potom nemusí zastavit hudbu.

Registruje se v manifestu jako `<service>`. Pro odložitelnou synchronizaci se často hodí WorkManager.

# 18. [Service, metody, spouštění, návratové hodnoty, flags, vazba na Activity](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md)

- `onCreate` přijde při vzniku instance, `onStartCommand` pro každý startovací požadavek.
- `startForegroundService` musí následovat včasné `startForeground` s notifikací.

Návrat z onStartCommand:

- `START_NOT_STICKY` – běžně neobnovovat bez dalších požadavků.
- `START_STICKY` – pokus o obnovu, Intent může být null.
- `START_REDELIVER_INTENT` – pokus o obnovu a znovudoručení.

Flags popisují doručení, startId konkrétní požadavek.

## Vazba na Activity

Volám bindService a čekám na `onServiceConnected`. Teprve pak používám Binder. Nakonec unbindService.

`BIND_AUTO_CREATE` může vytvořit bound službu, ale nenahrazuje její started požadavek.

# 19. [Notifikace, vytvoření, PendingIntent, priority](19%20-%20Notifikace%20a%20PendingIntent.md)

Notifikaci sestavím a předám přes `notify(id, notification)`. Stejné ID ji aktualizuje.

- Od API 26 potřebuju kanál. Jeho importance a volba uživatele určují vyrušení.
- Od API 33 řeším potřebný runtime souhlas POST_NOTIFICATIONS.
- Vyšší priorita builderu neobejde vypnutý nebo tichý kanál.

## PendingIntent

Připravená akce, kterou může systém provést později, třeba otevřít detail po kliknutí.

- `getActivity`, `getService`, `getBroadcast` podle cíle.
- Různá extras nestačí pro různé tokeny. Rozliším request kódem nebo URI.
- `FLAG_IMMUTABLE` omezuje úpravy jiným příjemcem tokenu.

# 20. [Broadcast, vazba na manifest, princip činnosti](20%20-%20Broadcast.md)

Broadcast oznamuje událost pomocí Intentu, systém ji doručí příjemcům.

Registrace:

- V manifestu – systém receiver zná i bez běžící Activity.
- Za běhu – funguje jen během registrace a běhu procesu. Potom unregisterReceiver.
- Od API 26 je u odpovídajícího targetu většina implicitních broadcastů v manifestu omezená; jsou výjimky.

Doručování:

- `sendBroadcast` bez garantovaného pořadí.
- Ordered broadcast postupně, může předávat výsledek.

Broadcast není historie. Receiver připojený později nemusí znát aktuální stav, ten zjistím příslušným systémovým API.

# 21. [BroadcastReceiver, předávání a zachycení dat, oprávnění](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md)

Receiver přepíše `onReceive(context, intent)`. Zkontroluje action a přečte malé hodnoty z extras.

Oprávnění:

- Permission v sendBroadcast musí mít příjemce.
- Permission požadovanou receiverem musí mít odesílatel.
- Samotný známý název action neověřuje, kdo zprávu poslal.

## Délka obsluhy

OnReceive má rychle skončit. Dlouhé stahování předám třeba WorkManageru.

`goAsync` dovolí dokončit krátkou práci později, ale musím zavolat `finish`, i při chybě. Systémový časový limit pořád platí.

# 22. [Asynchronní zpracování, princip, důvody, preempce](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md)

Asynchronně znamená, že operaci zahájím a výsledek dostanu později. UI mezitím může reagovat.

- Souběžnost – úlohy se časově překrývají, klidně na jednom jádře.
- Paralelismus – opravdu se vykonávají současně.
- I/O-bound hlavně čeká, CPU-bound počítá.

## Preempce

OS může vláknu odebrat procesor a pustit jiné. Korutina naopak pozastavení umožňuje kooperativně.

Dlouhá práce na hlavním vlákně způsobí trhání až ANR (Application Not Responding), kdy systém vyhodnotí aplikaci jako nereagující. Přesun na pozadí sám nehlídá sdílená data ani to, že výsledek patří ještě otevřené obrazovce.

# 23. [Asynchronní zpracování, korutiny, srovnání s vlákny](23%20-%20Korutiny%20a%20vl%C3%A1kna.md)

Korutina běží na vlákně, ale při čekání ho může uvolnit. Mnoho čekajících korutin tak využije méně vláken.

- Uloží si stav a místo pokračování.
- Dispatcher určuje, kde se vykonává.
- Suspend kód se pořád může číst postupně; sám nespustí jednotlivé řádky současně.

Pro dvě nezávislá načtení:

- Nejprve obě `async`, potom jejich `await`.
- `async → await → async → await` by znamenalo postupné čekání.

Korutiny samy nechrání společnou proměnnou. Dlouhá smyčka musí také kontrolovat zrušení.

# 24. [Asynchronní zpracování, blokující a neblokující operace](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md)

- `Thread.sleep` blokuje celé volající vlákno.
- `delay` pozastaví korutinu, vlákno může dělat něco jiného.
- `suspend` dovoluje pozastavení, ale nezaručuje ho a sám nemění vlákno.

## Kam dát práci

- Main – změny UI.
- IO – blokující disk nebo síť.
- Default – náročný výpočet.

`withContext(IO)` kolem čtení souboru chrání Main. Samotné čtení dál blokuje pracovní vlákno.

`runBlocking` blokuje volající vlákno, proto nepatří do UI callbacku.

# 25. [Asynchronní zpracování, scope, builder, context, Flow](25%20-%20Scope%20builder%20context%20a%20Flow.md)

- Scope – kdo korutiny vlastní a kdy končí.
- Builder – jak korutinu spustím. Launch vrací Job, async Deferred s výsledkem přes await.
- Context – například Job a dispatcher.

## Flow

Proud hodnot v čase, třeba seznam poznámek při změnách databáze.

- `emit` vydává hodnotu, `collect` ji odebírá.
- Studené Flow začne při sběru. Nový collect může spustit práci znovu.
- StateFlow má aktuální hodnotu, SharedFlow sdílí podle replay a bufferu.
- `repeatOnLifecycle(STARTED)` ukončí sběr při skrytí a obnoví při návratu.

`callbackFlow` může převést listener na proud; v `awaitClose` ho odregistruju.

# 26. [Asynchronní zpracování, Job, životní cyklus, ošetření výjimek](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md)

Job řídí život korutiny. Můžu zjistit stav, zrušit ji nebo počkat na konec.

- Active → Completing → Completed.
- Při rušení Cancelling → Cancelled.
- `cancel` požádá o zrušení, `cancelAndJoin` počká i na dokončení úklidu.

## Výjimky

Try/catch musí být kolem práce uvnitř korutiny. Obalit jen samotné spuštění launch nestačí.

- CancellationException nechám pokračovat.
- Prostředky uklidím ve finally nebo use.
- Selhání dítěte může zrušit sourozence. Supervisor je oddělí, ale chybu sám neošetří.

# 27. [Výměna dat, doporučené formáty, REST a další technologie](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md)

JSON je formát dat. REST je způsob návrhu rozhraní s prostředky, třeba `/notes/7`.

- GET čte, POST vytváří/spouští akci, PUT nahrazuje, PATCH částečně mění, DELETE maže.
- Bezstavovost znamená potřebný kontext v požadavku. Server může mít databázi.
- Idempotence – opakování má stejný zamýšlený efekt. PUT/DELETE ano, POST obecně ne.

HTTP:

- 401 – problém autentizace, 403 – odmítnutý přístup, 204 – úspěch bez těla.
- Content-Type popisuje posílané tělo, Accept požadovaný formát odpovědi.

Další možnosti: XML, SOAP, GraphQL, gRPC nebo obousměrný WebSocket podle účelu.

# 28. [Výměna dat, Retrofit](28%20-%20Retrofit.md)

Retrofit udělá HTTP klienta z anotovaného rozhraní. OkHttp řeší přenos, konvertor převod těla na objekty.

- `@GET`, `@POST` – metoda.
- `@Path` – část cesty, `@Query` – parametr za otazníkem.
- `@Body` – tělo požadavku.
- Base URL zakončit lomítkem, klienta sdílet.

## Chyby

- Přímý návrat T: neúspěšný HTTP status typicky vyvolá HttpException.
- Response<T>: kontroluju status a nullable body sám.
- IOException je chyba přenosu. Chyba konverze znamená, že doručená data nesedí na model.

# 29. [Senzory, rozdělení, workflow, souřadný systém](29%20-%20Senzory.md)

Senzory mohou být pohybové, prostředí nebo orientační. Virtuální senzor počítá hodnotu, sensor fusion kombinuje více vstupů.

Postup: vybrat senzor → ověřit dostupnost → registrovat listener → zpracovat hodnoty → odregistrovat.

- Akcelerometr měří i gravitaci. V klidu displejem nahoru přibližně z = +9,81 m/s².
- Gyroskop vrací rychlost otáčení v rad/s, ne přímo úhel.

## Osy

X doprava, Y nahoru, Z ven z displeje, ve výchozí orientaci zařízení. Otočení UI je samo nepřehodí.

Rotační matice pomůže převést orientaci. Azimut/pitch/roll z getOrientation jsou v radiánech.

# 30. [Senzory, SensorFramework, events, manifest](30%20-%20SensorFramework%20events%20a%20manifest.md)

- SensorManager – vyhledá senzory a spravuje odběr.
- Sensor – popis konkrétního senzoru; getDefaultSensor může vrátit null.
- SensorEvent – hodnoty, zdroj, přesnost a timestamp.
- SensorEventListener – callbacky pro data a změnu přesnosti.

## Odběr

Values se znovu používá, pro pozdější zpracování udělám kopii. Timestamp je monotónní čas v ns.

- NORMAL/UI/GAME přibližně 200/60/20 ms; skutečné intervaly nejsou zaručené.
- Listener odregistruju, když už měření nepotřebuju.
- Uses-feature určuje hardware, uses-permission přístup. Krokoměr od API 29 potřebuje ACTIVITY_RECOGNITION.

# 31. [Widgety, význam, základní rozdělení](31%20-%20Widgety%20a%20jejich%20druhy.md) — mimo předtermín

Widget je malá část aplikace na ploše. Zobrazuje ho hostitel, obvykle launcher.

Druhy:

- Informační – třeba počasí.
- Ovládací – play/pause.
- Kolekční – seznam úkolů.
- Hybridní – kombinace údajů a akcí.

Obsah předávám jako RemoteViews s omezenou sadou prvků. Nemůžu měnit launcherův TextView přímo z Activity.

Každá instance má vlastní appWidgetId a nastavení. Widget ukazuje poslední předaný obsah, změna databáze ho sama neobnoví.

# 32. [Widgety, kroky potřebné pro implementaci](32%20-%20Implementace%20widgetu.md) — mimo předtermín

Pro widget potřebuju propojit:

- Layout v res/layout.
- Metadata AppWidgetProviderInfo v res/xml.
- AppWidgetProvider.
- Receiver v manifestu s APPWIDGET_UPDATE a odkazem na metadata.

Provider vytvoří RemoteViews a předá je přes AppWidgetManager.

## Aktualizace

Po povinné počáteční konfiguraci udělá první update konfigurační Activity. Nastavení ukládám podle appWidgetId.

- UpdatePeriodMillis má minimum 30 minut, nula vypne tuto periodickou obnovu.
- Periodický WorkManager má minimum 15 minut. Ani jeden není přesný časovač.
- Provider je receiver, dlouhá práce nepatří přímo do jeho callbacku.

# 33. [Autentizace, základní pojmy, AccountManager](33%20-%20Autentizace%20a%20AccountManager.md) — mimo předtermín

- Identifikace – říkám, kdo jsem.
- Autentizace – ověřuju, že jsem to opravdu já.
- Autorizace – rozhoduje, co smím udělat.

Faktory: něco znám, něco mám, něčím jsem. Heslo a PIN jsou oba znalostní údaje.

## AccountManager

Systémová evidence účtů a zprostředkování tokenů. Account má jméno a typ.

- Manager vrátí token z cache nebo osloví Authenticator, který zná postup přihlášení.
- Existující účet nemusí mít platný token.
- JWT lze dekódovat bez ověření. Důvěra vyžaduje kontrolu podpisu a claims.

Keystore spravuje kryptografické klíče, ne obyčejné úložiště textových tokenů.

# 34. [Autentizace, spolupráce s externími systémy](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md) — mimo předtermín

OAuth řeší delegovaný přístup. OIDC (OpenID Connect) k němu přidává ověřenou identitu.

- Access token – posílám chráněnému API.
- Refresh token – vyměním za nový access token u token endpointu.
- ID token – výsledek přihlášení pro OIDC klienta.

## Code Flow s PKCE

PKCE (Proof Key for Code Exchange) váže výměnu autorizačního kódu na původní aplikaci.

Vytvořím náhodný tajný řetězec (verifier) a z něj odvozenou hodnotu (challenge). Challenge pošlu při autorizaci, verifier až při výměně vráceného kódu.

- State spojuje odpověď s požadavkem, nonce váže ID token k přihlášení.
- Redirect musí odpovídat registrované konfiguraci.
- Client secret uvnitř APK není spolehlivě tajný.
- Souběžné obnovy po 401 je potřeba koordinovat.

# 35. [Autentizace, biometrické ověření, varianty a implementace](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md) — mimo předtermín

Biometrie ověří uživatele lokálně. Aplikace dostane výsledek, ne uložený otisk nebo šablonu.

- BIOMETRIC_STRONG je Class 3, BIOMETRIC_WEAK Class 2.
- DEVICE_CREDENTIAL znamená PIN/heslo zámku zařízení.
- `canAuthenticate` ověří dostupnost požadované kombinace.

## BiometricPrompt

Failed je nerozpoznaný pokus, error ukončující chyba nebo zrušení, succeeded úspěch.

CryptoObject propojí ověření s použitím klíče v Keystore. Samotný boolean tuto ochranu dat nenahradí.

Změna registrace může klíč zneplatnit. Pak je potřeba nové oprávněné přihlášení a obnova konfigurace. Biometrie sama nepřihlásí účet k serveru.
