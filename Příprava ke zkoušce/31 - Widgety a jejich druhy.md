# 31. Widgety, význam, základní rozdělení

[← 30 - SensorFramework events a manifest](30%20-%20SensorFramework%20events%20a%20manifest.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [32 - Implementace widgetu →](32%20-%20Implementace%20widgetu.md)

**Mimo předtermín** - podle zadání se otázky 31–35 na předtermínu nezkouší.

## Obsah

- [App widget](31%20-%20Widgety%20a%20jejich%20druhy.md#app-widget)
- [Základní druhy](31%20-%20Widgety%20a%20jejich%20druhy.md#z%C3%A1kladn%C3%AD-druhy)
- [Host, provider, manager](31%20-%20Widgety%20a%20jejich%20druhy.md#host-provider-manager)
- [RemoteViews](31%20-%20Widgety%20a%20jejich%20druhy.md#remoteviews)
- [Instance a appWidgetId](31%20-%20Widgety%20a%20jejich%20druhy.md#instance-a-appwidgetid)
- [Velikost a aktualizace](31%20-%20Widgety%20a%20jejich%20druhy.md#velikost-a-aktualizace)
- [Jetpack Glance](31%20-%20Widgety%20a%20jejich%20druhy.md#jetpack-glance)
- [Návrh použitelného widgetu](31%20-%20Widgety%20a%20jejich%20druhy.md#n%C3%A1vrh-pou%C5%BEiteln%C3%A9ho-widgetu)
- [Otázky k procvičení](31%20-%20Widgety%20a%20jejich%20druhy.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](31%20-%20Widgety%20a%20jejich%20druhy.md#zdroje)

## App widget

**Malá část aplikace zobrazená mimo její běžnou obrazovku**, nejčastěji na ploše launcheru.

Uživatel rychle přečte údaj nebo provede jednoduchou akci: počasí, další schůzka, úkoly, přehrávání. Plná aplikace nemusí být otevřená.

App widget na ploše je něco jiného než běžný UI prvek typu Button uvnitř Activity.

## Základní druhy

- **Informační** - několik důležitých údajů. Počasí, čas schůzky, počet zpráv.
- **Ovládací** - rychlá akce. Play/pause, přidání poznámky.
- **Kolekční** - více položek stejného druhu. E-maily, úkoly, galerie.
- **Hybridní** - kombinace. Název skladby s ovládáním nebo seznam úkolů s checkboxy.

Kategorie popisují účel. Jeden widget může kombinovat několik z nich; nejde o čtyři povinné třídy API.

## Host, provider, manager

- **Widget host** - aplikace, která widget zobrazuje, obvykle launcher.
- **AppWidgetHost / AppWidgetHostView** - hostování a zobrazení obsahu.
- **AppWidgetService** - systémová evidence propojení, ID a velikostí.
- **AppWidgetProvider** - naše obsluha událostí widgetu.
- **AppWidgetManager** - předání aktualizovaného obsahu systému.

```text
Naše aplikace → RemoteViews → systém → launcher
Kliknutí v launcheru → PendingIntent → naše komponenta
```

Launcher nemá obyčejnou referenci na naše živé UI. Jeho TextView neměním přes `findViewById` v naší Activity.

## RemoteViews

**Přenositelný popis layoutu a změn.** Například: použij layout, nastav text, přiřaď PendingIntent.

- Podporuje vybrané TextView, ImageView, tlačítka, layouty a kolekce.
- Nepodporuje libovolné vlastní View, RecyclerView nebo běžný EditText jako v Activity.
- Běžnou Compose obrazovku nelze jednoduše přenést na plochu.
- Velké bitmapy zvyšují náklady přenosu a paměti.

Host popis převezme a aplikuje ve svém prostředí. Kliknutí se předá připravenou systémovou akcí přes PendingIntent.

## Instance a appWidgetId

**Každá přidaná instance má vlastní appWidgetId.** Jedna aplikace může nabízet více providerů a uživatel může přidat více instancí stejného typu.

Příklad: počasí Praha a počasí Liberec. Každá instance potřebuje své uložené město podle ID. Jedna globální proměnná by vedla ke stejnému městu ve všech instancích.

## Velikost a aktualizace

- Velikost závisí na mřížce launcheru a může se měnit.
- Buňky nemají univerzální převod na pixely.
- Metadata určují minimální rozměry, preferované buňky a resize.
- Malý widget může ukázat teplotu, velký přidat předpověď.

**Widget ukazuje poslední dodaný obsah.** Zápis do databáze nebo změna na serveru sama launcher neaktualizuje. Aplikace musí vytvořit a předat nový obsah: po změně dat, po akci nebo periodicky.

Periodická obnova není přesný časovač. Je vhodné ukázat, kdy se data naposledy obnovila.

## Jetpack Glance

**Deklarativní tvorba widgetů v Kotlinu ve stylu Compose.** Má vlastní prvky a převádí obsah na RemoteViews.

Widget dál hostuje launcher a platí pro něj systémová omezení. Nejde o běžnou trvale živou Compose obrazovku.

## Návrh použitelného widgetu

- Rychlá hlavní informace, složitější formulář otevřít v Activity.
- Čitelné texty, dostatečné dotykové cíle.
- Stav načítání, prázdných dat a chyby.
- Správné chování při resize a delším textu.
- Aktualizovat podle potřeby, ne nepřetržitě budit aplikaci.
- Počítat s tím, že obsah plochy uvidí i jiní lidé.
- Uživatel může připnutí odmítnout; aplikace si widget nepřidá svévolně.

## Otázky k procvičení

1. Jaké jsou čtyři základní druhy app widgetů a jaký příklad bys ke každému uvedl?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Informační widget ukazuje například počasí. Ovládací nabízí například play/pause. Kolekční zobrazuje více položek, například seznam úkolů. Hybridní kombinuje více účelů, například název skladby a tlačítka přehrávače. Kategorie popisují použití, ne čtyři povinné třídy API.</p>
   </details>

2. Kdo widget skutečně vykresluje a proč jeho TextView nemůžeš měnit přímo přes findViewById ve své Activity?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Widget zobrazuje hostitel, nejčastěji launcher. Naše aplikace mu přes systém předává popis UI a změn v RemoteViews. Nemá obyčejnou referenci na jeho živý TextView, proto připraví nové RemoteViews a předá aktualizaci přes AppWidgetManager.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 12, str. 4–7, 10–16, 26, 30–43.

[↑ Na začátek](31%20-%20Widgety%20a%20jejich%20druhy.md#31-widgety-v%C3%BDznam-z%C3%A1kladn%C3%AD-rozd%C4%9Blen%C3%AD)

[← 30 - SensorFramework events a manifest](30%20-%20SensorFramework%20events%20a%20manifest.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [32 - Implementace widgetu →](32%20-%20Implementace%20widgetu.md)
