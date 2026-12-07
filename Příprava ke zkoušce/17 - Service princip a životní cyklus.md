# 17. Service, rozdíl oproti ostatním komponentám, životní cyklus, manifest

[← 16 - Content Provider a datové zdroje](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [18 - Service metody spouštění a vazba na Activity →](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md)

**Service** je komponenta pro činnost bez vlastního UI. Může například zajišťovat přehrávání, ke kterému se obrazovka jen připojuje. Activity řeší interakci, receiver krátce reaguje na událost a provider poskytuje data; služba má vlastní životní cyklus pro probíhající činnost nebo obsluhu klientů.

## Obsah

- [Started, bound a foreground](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md#started-bound-a-foreground)
- [Životní cyklus](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md#%C5%BEivotn%C3%AD-cyklus)
- [Deklarace a vykonávání práce](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md#deklarace-a-vykon%C3%A1v%C3%A1n%C3%AD-pr%C3%A1ce)
- [Přehrávač jako příklad kombinované služby](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md#p%C5%99ehr%C3%A1va%C4%8D-jako-p%C5%99%C3%ADklad-kombinovan%C3%A9-slu%C5%BEby)
- [Jedna instance neznamená frontu hotových úloh](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md#jedna-instance-neznamen%C3%A1-frontu-hotov%C3%BDch-%C3%BAloh)
- [Otázky k procvičení](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md#zdroje)

## Started, bound a foreground

**Started service** obdrží startovací požadavek. Může pokračovat i po odchodu volající Activity a musí být ukončena přes `stopSelf()` nebo `stopService()`.

**Bound service** poskytuje rozhraní připojeným klientům přes `IBinder`. Pokud není zároveň started, obvykle zanikne po odpojení posledního klienta.

**Foreground service** provádí činnost patrnou uživateli a je spojena s notifikací. Jde o režim důležitosti, který lze kombinovat se startem a vázáním. Neznamená trvalou záruku běhu. Spouštění služeb z pozadí a foreground režim mají podle verze systému další pravidla a požadavky.

## Životní cyklus

```text
Started: první start → onCreate → onStartCommand
         další starty → další onStartCommand
         zastavení → onDestroy

Bound:   první připojení → onCreate → onBind
         odpojení posledního klienta → onUnbind
         zánik, pokud služba není také started → onDestroy
```

`onCreate` se volá pro novou instanci, nikoli při každém startovacím požadavku. Po ukončení procesu nemusí `onDestroy` přijít.

## Deklarace a vykonávání práce

```xml
<service
    android:name=".PlaybackService"
    android:exported="false" />
```

Foreground služba může vyžadovat také odpovídající typ a oprávnění. **Service není pracovní vlákno.** Callbacky standardně běží na hlavním vlákně svého procesu, proto blokující práci přesouváme na vhodný dispatcher nebo pracovní vlákno.

Pro odložitelnou práci, kterou lze naplánovat a která má přežít proces, například synchronizaci při dostupné síti, se často hodí **WorkManager**. Samotné založení služby problém dlouhé práce automaticky nevyřeší.

## Přehrávač jako příklad kombinované služby

Uživatel zahájí přehrávání a služba zůstává **started**, aby hudba pokračovala po zavření obrazovky. Activity se k ní naváže, získá ovládání a zobrazuje stav. Když Activity zmizí, odpojí se, ale přehrávání tím nekončí. Při explicitním zastavení přehrávání se ukončí started činnost; pokud zůstává navázaný klient, je potřeba zohlednit i tuto vazbu.

Foreground režim vyjadřuje, že uživatel o probíhající činnosti ví. Neřeší vlastní vykonávání výpočtu ani automatickou persistenci rozpracovaných dat. Typ služby v manifestu má odpovídat činnosti, například přehrávání nebo poloze; odlišné činnosti mají odlišná oprávnění a systémová omezení.

Pro krátké načtení detailu na obrazovce je obvykle vhodná korutina ve ViewModelu, pro odloženou synchronizaci WorkManager a pro průběžnou uživatelsky patrnou činnost odpovídající služba. **Životnost úlohy, viditelnost pro uživatele a volba vlákna jsou tři samostatná rozhodnutí.**

## Jedna instance neznamená frontu hotových úloh

Když dvě Activity pošlou startovací požadavek stejné běžící službě, nevzniknou automaticky dva objekty Service. Přijdou dva callbacky `onStartCommand`. Zda se požadavky provedou postupně, souběžně nebo novější nahradí starší, musí určit implementace. Service sama nezajišťuje sériovou pracovní frontu.

Pokud callback pouze spustí korutinu a hned se vrátí, služba nadále potřebuje řídit její životnost. Je třeba rozhodnout, kdy je práce hotová, jak se projeví chyba a zda lze požadavek po obnově bezpečně opakovat. Případná rozpracovaná uživatelská data mají být uložená průběžně, nikoli až v nejistém `onDestroy`.

Proces aplikace navíc může hostovat zároveň Activity, receiver i službu. Důležitost některé běžící komponenty ovlivňuje zacházení systému s procesem, ale nenahrazuje persistentní stav ani nerozhoduje o dispatcheru výpočtu. Oddělený proces služby se musí výslovně řešit; výchozí Service není samostatný operační systém uvnitř aplikace.

## Otázky k procvičení

Proč síťový požadavek spuštěný přímo v callbacku služby stále může zablokovat UI?

## Zdroje

Hlavní zdroj: PDF 7, str. 21–25, 30–33. Doplňující upřesnění: [služby](https://developer.android.com/develop/background-work/services).

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](17%20-%20Service%20princip%20a%20%C5%BEivotn%C3%AD%20cyklus.md#17-service-rozd%C3%ADl-oproti-ostatn%C3%ADm-komponent%C3%A1m-%C5%BEivotn%C3%AD-cyklus-manifest)

[← 16 - Content Provider a datové zdroje](16%20-%20Content%20Provider%20a%20datov%C3%A9%20zdroje.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [18 - Service metody spouštění a vazba na Activity →](18%20-%20Service%20metody%20spou%C5%A1t%C4%9Bn%C3%AD%20a%20vazba%20na%20Activity.md)
