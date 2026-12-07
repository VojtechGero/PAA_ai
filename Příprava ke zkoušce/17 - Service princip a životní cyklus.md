# 17. Service, rozdíl oproti ostatním komponentám, životní cyklus, manifest

[← 16 - Content Provider a datové zdroje](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [18 - Service metody spouštění a vazba na Activity →](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md)

## Obsah

- [Service](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md#service)
- [Started service](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md#started-service)
- [Bound service](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md#bound-service)
- [Foreground service](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md#foreground-service)
- [Service a vlákna](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md#service-a-vl%C3%A1kna)
- [Manifest](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md#manifest)
- [Příklad přehrávače](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md#p%C5%99%C3%ADklad-p%C5%99ehr%C3%A1va%C4%8De)
- [Kdy použít jiný mechanismus](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md#kdy-pou%C5%BE%C3%ADt-jin%C3%BD-mechanismus)
- [Otázky k procvičení](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md#zdroje)

## Service

**Komponenta pro činnost bez vlastního UI.** Například přehrávání hudby, které pokračuje i po zavření obrazovky přehrávače.

Srovnání komponent:

- **Activity** - interakce s uživatelem.
- **Service** - probíhající činnost nebo rozhraní pro klienty.
- **Receiver** - krátká reakce na událost.
- **Provider** - přístup k datům.

## Started service

**Služba dostane startovací požadavek a má vlastní životnost.** Odchod Activity ji automaticky nezastaví.

```text
První start:   onCreate → onStartCommand
Další start:   onStartCommand stejné instance
Zastavení:     onDestroy, pokud jej systém zavolá
```

- `onCreate` připraví novou instanci.
- Každý startovací požadavek dostane vlastní `onStartCommand`.
- Ukončení přes `stopSelf()` nebo `stopService()`.
- Více startů automaticky nevytvoří více objektů Service.

Service sama neurčuje frontu práce. Zda požadavky provedu postupně, souběžně nebo novější nahradí starší, řeším v implementaci.

## Bound service

**Klienti se ke službě připojí a používají její rozhraní přes IBinder.** Například Activity čte stav přehrávání a volá Pozastavit.

```text
První klient:       onCreate → onBind
Odpojení posledního klienta: onUnbind
Pokud není zároveň started: zánik → onDestroy
```

Služba může být současně started i bound. Pak odpojení posledního klienta samo neukončí started činnost.

## Foreground service

**Režim pro uživatelsky patrnou činnost, spojený s notifikací.** Například probíhající přehrávání.

- Lze kombinovat se startem a připojenými klienty.
- Neznamená neomezenou záruku běhu.
- Spouštění z pozadí má systémová pravidla.
- Manifest může potřebovat odpovídající typ služby a oprávnění podle prováděné činnosti.

## Service a vlákna

**Service není pracovní vlákno.** Její callbacky běžně běží na hlavním vlákně procesu.

- Blokující disk nebo síť přesunu na vhodné pracovní vlákno / dispatcher.
- Pro spuštěné korutiny potřebuji vlastní scope a pravidla ukončení.
- Při řádném zániku uklidím prostředky a úlohy.
- Při ukončení celého procesu nemusí `onDestroy` přijít. Data ukládám průběžně.

Samostatný proces služby se musí výslovně nastavit. Výchozí služba běžně sdílí proces s dalšími komponentami aplikace.

## Manifest

```xml
<service
    android:name=".PlaybackService"
    android:exported="false" />
```

Deklarace pouze umožní systému službu vytvořit. Sama nespustí přehrávání. Foreground režim vyžaduje i další odpovídající nastavení.

## Příklad přehrávače

1. Uživatel spustí hudbu → služba je started a přejde do foreground režimu.
2. Activity se připojí → zobrazuje stav a ovládá přehrávání.
3. Uživatel odejde z obrazovky → Activity se odpojí, hudba pokračuje.
4. Uživatel zastaví přehrávání → ukončím started činnost; zohledním i případné další klienty.

## Kdy použít jiný mechanismus

- **Načtení detailu pro obrazovku** - korutina ve ViewModelu.
- **Odložitelná synchronizace s podmínkami** - WorkManager; například až bude síť.
- **Průběžná uživatelsky patrná činnost** - odpovídající foreground služba.

Odděleně rozhoduju, jak dlouho práce žije, jak ji uživatel uvidí a na jakém vlákně se vykoná.

## Otázky k procvičení

1. Proč síťová operace přímo v callbacku Service může zablokovat UI?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Callbacky Service běžně běží na hlavním vlákně jejího procesu. Service sama nevytváří pracovní vlákno, takže blokující síťový kód může zastavit i UI stejného procesu. Blokující práci přesunu na vhodné pracovní vlákno nebo dispatcher a řídím její životnost.</p>
   </details>

2. Přehrávač používá službu současně jako started a bound. Co se stane po odpojení poslední Activity a jak přehrávání ukončíš?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Odpojení poslední Activity ukončí vazbu, ale started činnost služby může pokračovat a hudba hraje dál. Při zastavení přehrávání ukončím started část přes <code>stopSelf()</code> nebo <code>stopService()</code>. Pokud nejsou ani další připojení klienti, služba může zaniknout.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 7, str. 21–25, 30–33. Doplňující upřesnění: [služby](https://developer.android.com/develop/background-work/services).

[↑ Na začátek](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md#17-service-rozd%C3%ADl-oproti-ostatn%C3%ADm-komponent%C3%A1m-%C5%BEivotn%C3%AD-cyklus-manifest)

[← 16 - Content Provider a datové zdroje](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [18 - Service metody spouštění a vazba na Activity →](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md)
