# Stručné shrnutí ke zkoušce

[← Rozcestník](00%20-%20Rozcestn%C3%ADk.md)

**Předtermín: otázky 1–30.** Otázky 31–35 jsou mimo předtermín.

Nadpis otevře podrobný výklad včetně zdrojových stran přednáškových PDF.

## 01. [Platforma Android, verze, architektura, nástroje pro vývoj](01%20-%20Platforma%20Android.md)

- `minSdk` = minimum pro instalaci; `compileSdk` = API známé překladači; `targetSdk` = pravidla chování. Nové API se na starý telefon samo nedoplní.
- Vrstvy: Linux → HAL → nativní knihovny + ART → framework → aplikace. HAL sjednocuje přístup k různému hardwaru.
- Zygote urychluje vznik procesů, vlastní UID odděluje aplikace. Gradle sestavuje, ADB komunikuje se zařízením; APK se instaluje, AAB slouží k distribuci.

## 02. [Základní komponenty aplikace, manifest, oprávnění](02%20-%20Komponenty%20manifest%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md)

- Activity = UI; Service = činnost bez UI; receiver = krátká reakce; provider = data přes URI. Komponenta není samostatné vlákno.
- Intent filtr pomáhá vybrat příjemce; `exported` určuje dostupnost zvenčí. Filtr sám nechrání přístup.
- `uses-feature` = schopnost zařízení; `uses-permission` = právo ji použít. U nebezpečných oprávnění je potřeba i runtime souhlas; uživatel ho může odebrat.

## 03. [Aktivita, životní cyklus, důležité metody k překrytí](03%20-%20Activity%20a%20%C5%BEivotn%C3%AD%20cyklus.md)

- Otevření: `onCreate → onStart → onResume`; skrytí: `onPause → onStop`; návrat stejné instance ze Stopped: `onRestart → onStart → onResume`.
- ViewModel přežije běžnou rotaci, nikoli ukončení procesu. Malý stav obnovuje Bundle / SavedStateHandle, skutečná data databáze nebo soubor.
- `onDestroy` nemusí přijít. Ukládat až v něm je pozdě; odběr pro viditelnou Activity páruju v `onStart` / `onStop`.

## 04. [Android resources, modifikátory, jednotky a displeje](04%20-%20Resources%20a%20displeje.md)

- `R.string.name` je ID, `getString(...)` vrátí text. Stejné ID může mít varianty v `values-cs`, `layout-land`, `values-night` nebo `layout-sw600dp`.
- Rozměry v dp, text v sp; `px = dp × dpi / 160`. Sp navíc respektuje velikost písma nastavenou uživatelem.
- Vždy potřebuju výchozí varianty resources. Hustota displeje není velikost okna; jemný displej sám neznamená tabletový layout.

## 05. [UI, principy vývoje, základní komponenty a jejich životní cyklus](05%20-%20Principy%20UI%20a%20%C5%BEivotn%C3%AD%20cyklus%20View.md)

- `measure` určí rozměry, `layout` polohu, `draw` kreslí. `requestLayout` žádá nové měření a rozmístění, `invalidate` překreslení.
- UI a listenery běžně obsluhuje main thread. Blokující disk/síť na něm zastaví dotyky; po inflaci navíc ještě nemusí být známé konečné rozměry View.
- Dotykový cíl běžně alespoň 48 × 48 dp. Významová ikona potřebuje popis pro TalkBack; UI musí ukázat načítání i chybu.

## 06. [UI layouty, vazba na resources, typy layoutů](06%20-%20Layouty.md)

- LinearLayout skládá řadu/sloupec, FrameLayout vrství, ConstraintLayout používá vazby. Hluboké zanoření může prodražit měření.
- `0dp` v ConstraintLayoutu = rozměr podle constraints; v LinearLayoutu s váhou = rozdělení místa. Váhy 1 : 2 : 1 rozdělí přidělované místo na 25 : 50 : 25 %.
- Padding je uvnitř, margin vně. `gravity` zarovnává obsah, `layout_gravity` samotné dítě u podporujícího rodiče. `INVISIBLE` místo nechá, `GONE` ho uvolní.
- ConstraintLayout potřebuje vodorovné i svislé určení polohy. Guideline je pomocná linie, barrier se posune podle jiných prvků. ScrollView má jedno přímé obsahové dítě.

## 07. [UI, ListView, Adapter, ViewHolder](07%20-%20ListView%20Adapter%20a%20ViewHolder.md)

- `convertView` šetří novou inflaci řádku, ViewHolder opakované hledání jeho prvků. Data všech položek zůstávají, recyklují se UI objekty.
- Při naplnění nastavit všechny vlastnosti, včetně `false`, skrytí a listenerů. Jinak řádek ukáže stav předchozí položky.
- Pozice není identita: po seřazení může označovat jiný záznam. Používat stabilní ID; u RecyclerView DiffUtil rozlišuje identitu a obsah.

## 08. [UI fragmenty, použití, asociace s Activity](08%20-%20Fragmenty.md)

- Fragment může přežít vlastní View. Binding uvolnit v `onDestroyView`, odběr měnící UI navázat na `viewLifecycleOwner`.
- Argumenty předávat přes Bundle, ideálně malé ID. Vlastní povinné parametry konstruktoru komplikují obnovu.
- FragmentManager po rotaci obnovuje fragmenty; počáteční přidat jen při `savedInstanceState == null`. `addToBackStack` ukládá vratnou transakci, `commit` ji pouze naplánuje.

## 09. [UI, SAA, Jetpack Compose](09%20-%20SAA%20a%20Jetpack%20Compose.md)

- SAA může mít mnoho obrazovek v jedné Activity. NavHost zobrazuje destinaci, NavController řídí přechody a back stack.
- Compose vyhodnocuje UI podle stavu. `remember` uchová hodnotu při recomposition, `rememberSaveable` pomůže obnovit malý stav; trvalá data patří do úložiště.
- State hoisting: hodnota dolů, callback události nahoru. Tělo composable se může opakovat; síť/zápis řídit přes ViewModel nebo efekt, například `LaunchedEffect`.

## 10. [Intenty, typy, použití s komponentami aplikace](10%20-%20Intenty.md)

- Explicitní Intent jmenuje komponentu, implicitní nechá systém hledat podle akce a dat. Chybějící Activity ošetřit přes `ActivityNotFoundException`; služby oslovovat explicitně.
- Extras jsou malé hodnoty a nevybírají příjemce. Pro větší obsah předat ID/URI; cizí aplikace může potřebovat dočasný URI grant.
- Activity Result API vrací výsledek později do callbacku; cíl používá `setResult` a `finish`. ContentProvider se oslovuje ContentResolverem, ne startem přes Intent.

## 11. [Persistentní ukládání dat, obecný přehled, SharedPreferences](11%20-%20Persistence%20a%20SharedPreferences.md)

- `apply` ihned změní paměť a zapisuje na disk asynchronně, bez potvrzení úspěchu. `commit` čeká na zápis a vrací Boolean.
- Preferences pro drobné nastavení, Room pro strukturované záznamy, soubory pro dokumenty/média. Cache musí jít obnovit.
- DataStore nabízí Flow a transakční aktualizace. Současné „přečti 5, zapiš 6“ v preferences může ztratit změnu; `MODE_PRIVATE` ani běžný DataStore automaticky nešifrují.

## 12. [Persistentní ukládání dat, práce se soubory, typy úložišť](12%20-%20Soubory%20a%20%C3%BAlo%C5%BEi%C5%A1t%C4%9B.md)

- `filesDir` je soukromý, cache může systém smazat. App-specific soubory běžně zmizí s odinstalací; externí úložiště nemusí být SD karta ani veřejný prostor.
- SAF vrací URI, ne nutně cestu k souboru: číst přes ContentResolver, ne `File(uri.path)`. MediaStore slouží pro sdílená média.
- Vlastní přílohu sdílet přes FileProvider a dočasný grant. Stream uzavírat přes `use`; důležitý přepis připravit dočasně a dokončení ověřit, případně použít AtomicFile.

## 13. [Persistentní ukládání dat, SQLite, klady a zápory](13%20-%20SQLite.md)

- Cursor začíná před prvním řádkem: nejdřív posun, potom čtení; nakonec zavřít. Hodnoty do SQL přes parametry `?`, u update/delete hlídat WHERE.
- Transakce = vše, nebo nic; ACID = atomicita, konzistence, izolace, trvalost. Index urychluje určité dotazy, ale prodražuje zápisy.
- SQLiteOpenHelper řeší vznik a verzi schématu. Migrace převádí stará data; smazání databáze je ztráta dat. SQLite sama nesynchronizuje zařízení.

## 14. [Persistentní ukládání dat, framework Room](14%20-%20Room.md)

- Entity popisuje tabulku, DAO operace, Database entity/verzi/přístup k DAO. Room generuje obsluhu a kontroluje podporované SQL při překladu.
- Suspend dotaz vrátí jeden výsledek; Flow po změně sledovaných tabulek dodá nový výsledek. Instanci databáze sdílet.
- `@Relation` skládá objekty, cizí klíč hlídá integritu. Změna schématu potřebuje migraci; typově správný dotaz pořád může pracovat se špatným ID.

## 15. [Content Provider / Resolver, UriMatcher](15%20-%20Content%20Provider%20Resolver%20a%20UriMatcher.md)

- Provider vystavuje data, Resolver je klient. `content://authority/cesta/7`: authority určuje provider, cesta kolekci, číslo položku; nejde nutně o soubor.
- UriMatcher: `#` = číselný segment, `*` = textový; vrací kód větve nebo `NO_MATCH`.
- Rozpoznané URI nezaručuje existující řádek ani oprávnění. MIME `vnd.android.cursor.dir/...` označuje kolekci, `vnd.android.cursor.item/...` položku; kontrakt sdílí URI a názvy sloupců.

## 16. [Content Provider / Resolver, integrace s datovými zdroji](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md)

- Query vrací Cursor; projection vybírá sloupce, selection podmínku, selectionArgs hodnoty. Insert vrací URI nové položky, update/delete počet změněných řádků.
- `notifyChange` upozorní ContentObserver na změnu. Nepřenese automaticky nový seznam, klient znovu načte data.
- Kontroly přístupu patří k provideru, ne jen do Activity. Query může blokovat i přes IPC; mimo UI, Cursor zavřít a počítat se souběžnými klienty.

## 17. [Service, rozdíl oproti ostatním komponentám, životní cyklus, manifest](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md)

- Service standardně sdílí proces a main thread aplikace. Sama nevytvoří pracovní vlákno ani frontu úloh.
- Started služba může pokračovat bez Activity; čistě bound běžně končí po posledním klientovi. Kombinovaná služba má obě podmínky životnosti.
- Foreground režim vyžaduje uživatelsky patrnou činnost a notifikaci, nezaručuje věčný běh. Odložitelnou práci s podmínkami řeší WorkManager.

## 18. [Service, metody, spouštění, návratové hodnoty, flags, vazba na Activity](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md)

- `onCreate` jednou pro instanci, `onStartCommand` pro každý start. `startForegroundService` musí následovat včasné `startForeground` s notifikací.
- `START_NOT_STICKY` = běžně neobnovovat; `START_STICKY` = pokus o obnovu, Intent může být null; `START_REDELIVER_INTENT` = pokus o obnovu a znovudoručení.
- Flags popisují doručení, startId požadavek; `stopSelf(startId)` chrání před zastavením novější práce. Opakovaná operace nesmí nechtěně vytvářet duplicity.
- Po bind čekat na `onServiceConnected`. `BIND_AUTO_CREATE` nenahrazuje started požadavek; lokální Binder sám nezmění volání na asynchronní. Bind párovat s unbind.

## 19. [Notifikace, vytvoření, PendingIntent, priority](19%20-%20Notifikace%20a%20PendingIntent.md)

- Od API 26 rozhoduje hlavně importance kanálu a volba uživatele; vyšší priorita builderu ji neobejde. Od API 33 řešit potřebný souhlas POST_NOTIFICATIONS.
- Stejné ID notifikace aktualizuje obsah, jiné přidá upozornění. Identita PendingIntentu je samostatná: různá extras nestačí, odlišit request kódem nebo URI.
- `FLAG_IMMUTABLE` omezuje úpravy příjemcem tokenu, `FLAG_UPDATE_CURRENT` dovolí tvůrci změnit extras. PendingIntent může systém provést i po zániku původního procesu.

## 20. [Broadcast, vazba na manifest, princip činnosti](20%20-%20Broadcast.md)

- Manifestový receiver zná systém i bez Activity; dynamický žije jen během registrace a běhu procesu. Registraci párovat s odregistrací.
- Od API 26 je u odpovídajícího targetu většina implicitních broadcastů v manifestu omezená; existují systémové výjimky.
- `sendBroadcast` negarantuje pořadí, ordered varianta předává výsledek postupně. Broadcast není trvalá fronta ani automatická historie stavu pro pozdějšího příjemce.

## 21. [BroadcastReceiver, předávání a zachycení dat, oprávnění](21%20-%20BroadcastReceiver%20data%20a%20opr%C3%A1vn%C4%9Bn%C3%AD.md)

- Permission v `sendBroadcast` musí mít příjemce; permission požadovanou receiverem odesílatel. Samotné jméno action neověřuje důvěryhodnost zprávy.
- `onReceive` má rychle skončit. `goAsync` poskytne PendingResult a vyžaduje `finish` i při chybě; časový limit nezruší.
- Dlouhou práci předat plánovači. Pouhé spuštění vlákna nezaručí život procesu; export a vstupní data kontrolovat podle požadované komunikace.

## 22. [Asynchronní zpracování, princip, důvody, preempce](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md)

- Asynchronní = výsledek později; souběžné = časové překrytí úloh; paralelní = skutečné vykonávání současně. Asynchronní API samo nezaručí paralelismus.
- Preempce: OS odebere vláknu procesor. Korutina pozastavení/rušení umožňuje kooperativně; její vlákno dál plánuje OS.
- I/O-bound hlavně čeká, CPU-bound počítá. Blokující práce na Main způsobí trhání až ANR; starý požadavek nesmí po dokončení přepsat nový detail.

## 23. [Asynchronní zpracování, korutiny, srovnání s vlákny](23%20-%20Korutiny%20a%20vl%C3%A1kna.md)

- Pozastavená korutina drží stav a pokračování, ne celé zablokované vlákno. Tisíc čekajících korutin proto nemusí znamenat tisíc vláken.
- Pro souběh vytvořit obě `async` před prvním `await`. Zápis `async → await → async → await` provede operace postupně.
- Korutiny samy nechrání sdílené proměnné a z blokující funkce neudělají neblokující. Scope řídí životnost; CPU smyčka musí reagovat na zrušení.

## 24. [Asynchronní zpracování, blokující a neblokující operace](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md)

- `Thread.sleep` blokuje vlákno, `delay` pozastaví korutinu. Další řádek korutiny čeká, ale její původní vlákno může pracovat jinak.
- `suspend` neurčuje vlákno a nezaručí pozastavení ani neblokující implementaci. Funkce může vrátit data hned z cache nebo chybně blokovat.
- `withContext(IO)` přesune blokující I/O, pracovní vlákno ale pořád blokuje. Default pro CPU, Main pro UI; `runBlocking` nepatří do UI callbacku.

## 25. [Asynchronní zpracování, scope, builder, context, Flow](25%20-%20Scope%20builder%20context%20a%20Flow.md)

- Scope = vlastník/životnost; context = Job, dispatcher a další prvky. `launch` vrací Job, `async` Deferred; `await` získá výsledek, `withContext` vrátí výsledek svého bloku.
- Studené Flow spouští producenta při každém collect. StateFlow má aktuální hodnotu; SharedFlow sdílí podle replay/bufferu a není trvalé úložiště událostí.
- `repeatOnLifecycle(STARTED)` ruší sběr při skrytí a obnovuje při návratu. Samotný lifecycleScope končí až se zánikem lifecycle.
- `flowOn` mění kontext předchozí části, `catch` zachytí chyby před sebou. `callbackFlow` uklízí registraci v `awaitClose`.

## 26. [Asynchronní zpracování, Job, životní cyklus, ošetření výjimek](26%20-%20Job%20%C5%BEivotn%C3%AD%20cyklus%20a%20v%C3%BDjimky.md)

- `cancel` jen požádá o zrušení; `cancelAndJoin` čeká i na úklid. Completing může čekat na děti, Cancelling na dokončení rušení.
- Try/catch patří kolem práce uvnitř korutiny. CancellationException nepolykat; prostředky uklidit ve finally/use. Dlouhá smyčka kontroluje zrušení.
- Rodič čeká na děti, běžná chyba může zrušit sourozence. Supervisor selhání oddělí, ale neošetří; ExceptionHandler neobnoví selhaný výpočet.

## 27. [Výměna dat, doporučené formáty, REST a další technologie](27%20-%20Form%C3%A1ty%20v%C3%BDm%C4%9Bny%20dat%20a%20REST.md)

- JSON je formát, REST návrh rozhraní. Bezstavový požadavek obsahuje potřebný kontext; server přesto může mít databázi.
- Idempotence = stejný zamýšlený efekt opakování, ne nutně stejná odpověď. PUT/DELETE jsou idempotentní, POST obecně ne; opakování může vytvořit duplicitu.
- 401 = neplatná/chybějící autentizace, 403 = odmítnutý přístup, 204 = úspěch bez těla. Content-Type popisuje tělo, Accept požadovanou odpověď.
- ETag + If-None-Match mohou vrátit 304 a využít cache. U JSON rozlišovat chybějící pole, null, prázdný text a skutečné datové typy.

## 28. [Výměna dat, Retrofit](28%20-%20Retrofit.md)

- Retrofit sestaví HTTP požadavek, OkHttp přenáší, konvertor převádí tělo. DTO podle serveru nemusí být stejné jako Entity nebo UI model.
- `@Path` doplňuje cestu, `@Query` parametry za otazníkem, `@Body` tělo. Base URL zakončit lomítkem; klienta sdílet.
- Návrat T: neúspěšný status typicky HttpException. Response<T>: kontrolovat status i nullable body. IOException je přenos, chyba konverze neodpovídající obsah.

## 29. [Senzory, rozdělení, workflow, souřadný systém](29%20-%20Senzory.md)

- Akcelerometr měří i gravitaci: v klidu displejem nahoru přibližně z = +9,81 m/s². Lineární zrychlení gravitaci odhadem odstraňuje; gyro vrací rad/s, ne úhel.
- Osy ve výchozí orientaci: X doprava, Y nahoru, Z ven z displeje. Rotace UI je sama nepřemapuje; pro obrazovku může být potřeba remapCoordinateSystem.
- Sensor fusion kombinuje vstupy a omezuje jejich chyby. Rotační matice propojí soustavy; světová má X východ, Y magnetický sever, Z vzhůru.
- `getOrientation` vrací azimut/pitch/roll v radiánech. GPS používá Location API, nikoli běžný SensorManager listener; ne každý telefon má všechny senzory.

## 30. [Senzory, SensorFramework, events, manifest](30%20-%20SensorFramework%20events%20a%20manifest.md)

- SensorManager spravuje odběr, Sensor popisuje zdroj, SensorEvent je měření, listener přijímá callbacky. `getDefaultSensor` může vrátit null.
- `values` se znovu používá: pro pozdější zpracování kopírovat. Timestamp je monotónní čas v ns; rozdíly převést na sekundy, nečíst jako kalendářní datum.
- NORMAL/UI/GAME orientačně 200/60/20 ms; perioda je požadavek. Batching šetří probouzení za cenu zpoždění; nepotřebný listener odregistrovat.
- `uses-feature` určuje hardware, `uses-permission` přístup. Krokoměr od API 29 potřebuje ACTIVITY_RECOGNITION; chybějící senzor žádné oprávnění nedoplní.

## 31. [Widgety, význam, základní rozdělení](31%20-%20Widgety%20a%20jejich%20druhy.md) — mimo předtermín

- Informační = údaj, ovládací = akce, kolekční = seznam, hybridní = kombinace. Kategorie popisují účel a mohou se překrývat.
- UI vykresluje hostitel, obvykle launcher. RemoteViews přenáší popis změn s omezenými prvky; nejde o vlastní živé View v Activity.
- Každá instance má vlastní appWidgetId a nastavení. Widget ukazuje poslední dodaný obsah; změna databáze sama launcher neobnoví.

## 32. [Widgety, kroky potřebné pro implementaci](32%20-%20Implementace%20widgetu.md) — mimo předtermín

- Propojit layout v res/layout, metadata v res/xml, AppWidgetProvider a receiver s APPWIDGET_UPDATE + meta-data v manifestu. Aktualizaci předat přes AppWidgetManager.
- Po povinné počáteční konfiguraci provede první update konfigurační Activity. Volby ukládat podle appWidgetId, ne do jedné globální hodnoty.
- UpdatePeriodMillis: minimum 30 minut, nula vypne tuto periodickou obnovu. WorkManager: periodické minimum 15 minut; oba mechanismy mohou být odložené.
- `onEnabled` = první instance, `onDisabled` = poslední odstraněna, `onDeleted` = konkrétní ID. Provider je receiver, dlouhá práce nepatří přímo do callbacku.

## 33. [Autentizace, základní pojmy, AccountManager](33%20-%20Autentizace%20a%20AccountManager.md) — mimo předtermín

- Identifikace = tvrzení identity; autentizace = ověření; autorizace = právo na konkrétní akci. Heslo + PIN jsou stejná kategorie faktoru.
- JWT lze dekódovat bez ověření; důvěra vyžaduje podpis a claims. Běžný podpis obsah nešifruje, token nemusí být JWT.
- AccountManager zprostředkuje cache/Authenticator pro typ účtu. Existující Account neznamená platný token; neplatný lze vyřadit přes invalidateAuthToken a obnovu omezit.
- Keystore spravuje klíče, token lze ukládat jako šifrovaný obsah mimo něj. Credential Manager sjednocuje přihlašovací údaje, AccountManager systémové účty.

## 34. [Autentizace, spolupráce s externími systémy](34%20-%20Autentizace%20s%20extern%C3%ADmi%20syst%C3%A9my.md) — mimo předtermín

- OAuth deleguje přístup, OIDC přidává identitu. Access token patří API, refresh token token endpointu, ID token odpovídajícímu OIDC klientovi.
- PKCE: challenge poslat při autorizaci, verifier při výměně kódu. Zachycený kód sám nemá stačit; client secret zabudovaný v APK není tajný.
- State páruje požadavek a odpověď, nonce váže ID token k přihlášení. Kontrolovat podpis, iss, aud a platnost; pouhé dekódování nestačí.
- Souběžné 401 koordinovat, aby nespouštěly vlastní refresh každý zvlášť. Neúspěšnou obnovu ukončit novým přihlášením; lokální odhlášení samo neruší všechny serverové relace.

## 35. [Autentizace, biometrické ověření, varianty a implementace](35%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md) — mimo předtermín

- Systém vrací výsledek ověření, ne biometrickou šablonu. Strong = Class 3, weak = Class 2; obličej sám neurčuje bezpečnostní třídu.
- `canAuthenticate` ověří požadovanou kombinaci. Failed = nerozpoznaný pokus, error = ukončující chyba/zrušení; DEVICE_CREDENTIAL nekombinovat s vlastním negative button textem.
- CryptoObject váže operaci klíčem na ověření; pouhý boolean chrání jen aplikační logiku. Lokální biometrie sama nepřihlásí uživatele k serveru.
- Změna registrace může zneplatnit klíč. Po KeyPermanentlyInvalidatedException obnovit konfiguraci až po oprávněném přihlášení; šifrovaný obsah potřebuje i parametry jako IV.
