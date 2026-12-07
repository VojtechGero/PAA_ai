# 31. Widgety, význam, základní rozdělení

[← 30 - SensorFramework events a manifest](30%20-%20SensorFramework%20events%20a%20manifest.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [32 - Implementace widgetu →](32%20-%20Implementace%20widgetu.md)

**Předtermín:** Tento okruh je podle aktuálního zadání vynechaný (otázky 31–35).

**App widget je část aplikace zobrazovaná mimo její běžnou obrazovku**, nejčastěji v launcheru na domovské ploše. Umožňuje rychle přečíst údaj nebo vyvolat akci: zkontrolovat počasí, odškrtnout úkol či pozastavit přehrávání. Plná aplikace nemusí být v popředí, aby uživatel viděl poslední dodaný obsah.

## Obsah

- [Čtyři základní druhy](31%20-%20Widgety%20a%20jejich%20druhy.md#%C4%8Dty%C5%99i-z%C3%A1kladn%C3%AD-druhy)
- [Kdo widget vytváří a kdo ho zobrazuje](31%20-%20Widgety%20a%20jejich%20druhy.md#kdo-widget-vytv%C3%A1%C5%99%C3%AD-a-kdo-ho-zobrazuje)
- [RemoteViews a omezená sada prvků](31%20-%20Widgety%20a%20jejich%20druhy.md#remoteviews-a-omezen%C3%A1-sada-prvk%C5%AF)
- [Instance, velikost a životnost zobrazených dat](31%20-%20Widgety%20a%20jejich%20druhy.md#instance-velikost-a-%C5%BEivotnost-zobrazen%C3%BDch-dat)
- [Glance a zásady použitelných widgetů](31%20-%20Widgety%20a%20jejich%20druhy.md#glance-a-z%C3%A1sady-pou%C5%BEiteln%C3%BDch-widget%C5%AF)
- [Otázky k procvičení](31%20-%20Widgety%20a%20jejich%20druhy.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](31%20-%20Widgety%20a%20jejich%20druhy.md#zdroje)

## Čtyři základní druhy

| Typ | Hlavní účel | Příklad |
| --- | --- | --- |
| Informační | Rychle předat několik podstatných hodnot. | Počasí, čas příští schůzky, počet zpráv. |
| Ovládací | Spustit jednoduchou akci bez hledání v aplikaci. | Play/pause, přidání poznámky. |
| Kolekční | Procházet více položek stejného druhu. | Seznam e-mailů, úkoly, galerie. |
| Hybridní | Spojit informace, kolekci nebo ovládání. | Název skladby s ovládáním nebo úkoly s checkboxy. |

Rozdělení popisuje účel, nikoli striktně oddělené třídy Android API. Jeden widget může splňovat více kategorií. Důležité je vědět, kterou hlavní věc má uživatel zvládnout rychle a jaká podrobnost se otevře až v aplikaci.

App widget také není totéž jako „widget“ ve významu běžného UI prvku. `Button` je View uvnitř určitého stromu UI. Widget počasí na ploše je naproti tomu celý obsah hostovaný jinou aplikací a komunikující přes systémové rozhraní.

## Kdo widget vytváří a kdo ho zobrazuje

**Widget host** je obvykle launcher. Jeho `AppWidgetHost` a `AppWidgetHostView` zajišťují umístění a skutečné zobrazení. **Systémová služba AppWidgetService** eviduje propojení hostu, provideru, ID a velikostí. **Naše aplikace** dodává obsah přes AppWidgetProvider a AppWidgetManager.

```text
Naše aplikace → popis UI (RemoteViews) → systém → launcher
Launcher → uživatelská akce (PendingIntent) → naše komponenta
```

Po přidání systém přidělí instanci **appWidgetId** a podle situace vyvolá aktualizaci či konfiguraci. Provider připraví obsah a předá ho přes `updateAppWidget`. Launcher není naše Activity: nemůžeme v něm běžně vyhledat TextView a měnit ho přímým voláním `findViewById`.

## RemoteViews a omezená sada prvků

**RemoteViews je přenositelný popis layoutu a změn**, například „použij tento XML layout, nastav text a připoj PendingIntent“. Přes hranici procesů se neposílá obyčejná reference na náš živý strom View. Host popis aplikuje a vykreslí výsledek ve svém prostředí.

Podporovaná sada zahrnuje například TextView, ImageView, tlačítka a vybrané layouty a kolekce. Není dovoleno libovolné vlastní View, RecyclerView nebo běžný EditText jako v Activity. Ani normální Compose obrazovku nelze jednoduše přenést na plochu. Velké bitmapy navíc zvyšují náklady přenosu a paměti, takže velikost obrázků musí odpovídat účelu widgetu.

Kliknutí se předává pomocí **PendingIntentu**: host smí později provést námi připravenou systémovou akci. Celý widget může otevírat detail a malé tlačítko může provádět jinou akci, například obnovu dat. Složitý formulář je vhodnější ponechat v Activity.

## Instance, velikost a životnost zobrazených dat

Jedna aplikace může nabízet více providerů a uživatel může přidat několik instancí stejného typu. Počasí pro Prahu a Liberec proto potřebuje dvě konfigurace pod různými ID. Nastavení „město pro celý widget“ uložené v jedné globální proměnné by způsobilo, že všechny instance ukazují totéž.

Velikost se odvíjí od mřížky launcheru a může se měnit. Počet buněk nemá univerzální převod na pixely. Metadata umožňují uvést preferované buňky, minimální rozměry a možnost resize; různé varianty layoutu mohou zobrazovat různě podrobný obsah. Malý widget ukáže teplotu, větší přidá předpověď, místo aby jen zvětšil stejnou ikonu.

Widget zobrazuje poslední dodaná data. Změna v databázi ani nová hodnota na serveru sama nezaručuje okamžitou aktualizaci launcheru. Aplikace musí zvolit, kdy vytvoří nový obsah: při změně dat, po uživatelské akci nebo periodicky. Periodické mechanismy šetří baterii a nejsou přesný časovač; zvlášť důležité je proto poznat, kdy je obsah zastaralý.

## Glance a zásady použitelných widgetů

**Jetpack Glance** umožňuje popsat obsah deklarativně pomocí Kotlin funkcí ve stylu Compose. Má vlastní omezené prvky a převádí je na RemoteViews. Výsledný widget tedy nadále hostuje launcher a stále pro něj platí systémová omezení.

Dobrý widget počítá s načítacím, prázdným a chybovým stavem, s dlouhými texty a změnou rozměrů. Aktualizuje se podle skutečné potřeby, ne nepřetržitým probouzením aplikace. Text a dotykové cíle musejí být čitelné a obsah nemá bez rozmyslu vystavovat citlivé údaje každému, kdo vidí plochu telefonu. Uživatel také může žádost o připnutí widgetu odmítnout; aplikace ho na plochu nevloží svévolně.

## Otázky k procvičení

Kdo skutečně vykresluje widget? Proč nestačí změnit TextView v naší Activity? Jak rozlišíš dvě instance stejného widgetu a co přináší Glance?

## Zdroje

Hlavní zdroj: PDF 12, str. 4–7, 10–16, 26, 30–43.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](31%20-%20Widgety%20a%20jejich%20druhy.md#31-widgety-v%C3%BDznam-z%C3%A1kladn%C3%AD-rozd%C4%9Blen%C3%AD)

[← 30 - SensorFramework events a manifest](30%20-%20SensorFramework%20events%20a%20manifest.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [32 - Implementace widgetu →](32%20-%20Implementace%20widgetu.md)
