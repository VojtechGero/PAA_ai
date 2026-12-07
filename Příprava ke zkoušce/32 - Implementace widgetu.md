# 32. Widgety, kroky potřebné pro implementaci

[← 31 - Widgety a jejich druhy](31%20-%20Widgety%20a%20jejich%20druhy.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [33 - Autentizace a AccountManager →](33%20-%20Autentizace%20a%20AccountManager.md)

**Mimo předtermín** - podle zadání se otázky 31–35 na předtermínu nezkouší.

## Obsah

- [Co je potřeba propojit](32%20-%20Implementace%20widgetu.md#co-je-pot%C5%99eba-propojit)
- [1. Layout v res/layout](32%20-%20Implementace%20widgetu.md#1-layout-v-reslayout)
- [2. AppWidgetProviderInfo v res/xml](32%20-%20Implementace%20widgetu.md#2-appwidgetproviderinfo-v-resxml)
- [3. AppWidgetProvider](32%20-%20Implementace%20widgetu.md#3-appwidgetprovider)
- [4. Manifest](32%20-%20Implementace%20widgetu.md#4-manifest)
- [5. Životní cyklus](32%20-%20Implementace%20widgetu.md#5-%C5%BEivotn%C3%AD-cyklus)
- [6. Konfigurační Activity](32%20-%20Implementace%20widgetu.md#6-konfigura%C4%8Dn%C3%AD-activity)
- [7. Obnova a interakce](32%20-%20Implementace%20widgetu.md#7-obnova-a-interakce)
- [Glance a kontrola](32%20-%20Implementace%20widgetu.md#glance-a-kontrola)
- [Otázky k procvičení](32%20-%20Implementace%20widgetu.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](32%20-%20Implementace%20widgetu.md#zdroje)

## Co je potřeba propojit

**Layout → metadata → provider v manifestu → aktualizace → akce.** Každá instance navíc potřebuje vlastní nastavení podle appWidgetId.

## 1. Layout v res/layout

Vytvořím například `widget_note.xml` s podporovanými prvky RemoteViews. Výchozí stav má dávat smysl i před načtením dat.

- ID prvků slouží jako cíle změn.
- **`setTextViewText`** - nastavení textu.
- **`setViewVisibility`** - viditelnost.
- **`setOnClickPendingIntent`** - akce kliknutí.
- Nepodporovaný custom View nebo ConstraintLayout může způsobit chybu načtení.

## 2. AppWidgetProviderInfo v res/xml

Metadata popisují layout, velikost, resize, náhled a periodickou obnovu.

```xml
<appwidget-provider xmlns:android="http://schemas.android.com/apk/res/android"
    android:initialLayout="@layout/widget_note"
    android:minWidth="130dp"
    android:minHeight="60dp"
    android:targetCellWidth="2"
    android:targetCellHeight="1"
    android:resizeMode="horizontal|vertical"
    android:updatePeriodMillis="0"
    android:widgetCategory="home_screen" />
```

- Buňky pomáhají novějším launcherům; starší používají rozměry v dp.
- **UpdatePeriodMillis = 0** vypne tuto periodickou obnovu. Aplikace pořád může obsah aktualizovat sama.
- Nejkratší podporovaný interval této obnovy je **30 minut**, s možným odkladem.

## 3. AppWidgetProvider

Provider dědí z BroadcastReceiveru. Callbacky proto musí být krátké; dlouhou síť nebo disk předám pracovnímu mechanismu.

```kotlin
class NoteWidgetProvider : AppWidgetProvider() {
    override fun onUpdate(
        context: Context,
        manager: AppWidgetManager,
        appWidgetIds: IntArray
    ) {
        appWidgetIds.forEach { id ->
            val views = RemoteViews(context.packageName, R.layout.widget_note)
            views.setTextViewText(R.id.title, "Poznámky")
            val open = Intent(context, MainActivity::class.java)
                .putExtra(AppWidgetManager.EXTRA_APPWIDGET_ID, id)
            val action = PendingIntent.getActivity(
                context, id, open,
                PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
            )
            views.setOnClickPendingIntent(R.id.title, action)
            manager.updateAppWidget(id, views)
        }
    }
}
```

Projdu všechna požadovaná ID. Request kód zde odlišuje PendingIntenty jednotlivých instancí. Ukázka předpokládá existující layout a Activity.

## 4. Manifest

Uvnitř application propojím receiver s metadaty:

```xml
<receiver android:name=".NoteWidgetProvider" android:exported="false">
    <intent-filter>
        <action android:name="android.appwidget.action.APPWIDGET_UPDATE" />
    </intent-filter>
    <meta-data android:name="android.appwidget.provider"
        android:resource="@xml/widget_note_info" />
</receiver>
```

Názvy systémové akce a metadata musí sedět. Explicitní exported neznamená povinně true; systémové widgetové broadcasty mohou dostat i neexportované providery. Viz [oficiální deklarace](https://developer.android.com/develop/ui/compose/glance/create-app-widget).

## 5. Životní cyklus

- **`onEnabled`** - přidána první instance.
- **`onUpdate`** - aktualizace předaných ID.
- **`onDeleted`** - odstraněná ID; smažu jejich nastavení.
- **`onDisabled`** - odstraněna poslední instance; mohu zrušit společnou obnovu.
- **`onAppWidgetOptionsChanged`** - změny options včetně velikosti.

`onReceive` rozděluje systémové události do callbacků. Při vlastní obsluze nechám proběhnout `super.onReceive`.

## 6. Konfigurační Activity

1. Získat appWidgetId z Intentu.
2. Výchozí výsledek nastavit na RESULT_CANCELED.
3. Uživatel zvolí například město nebo seznam.
4. Uložit nastavení podle ID.
5. **Provést první aktualizaci.** U běžné povinné počáteční konfigurace ji nelze nechat na úvodním onUpdate.
6. Vrátit RESULT_OK s ID a dokončit Activity.

Nastavení musí být persistentní - instance receiveru a její proměnné nemusí přežít proces.

## 7. Obnova a interakce

- Kliknutí může otevřít Activity nebo poslat explicitní broadcast.
- Příjemce ověří action a ID instance.
- Po změně dat vytvořím nové RemoteViews a předám je manageru.
- **WorkManager** může řešit pravidelnou síťovou obnovu; periodická práce má minimum 15 minut a může být odložená.
- Unikátní plán zabrání založení stejné obnovy pro každou instanci.

U kolekcí klasický přístup používá **RemoteViewsService / RemoteViewsFactory**, řádky přes `getViewAt`, klikání přes PendingIntent template a fill-in data.

## Glance a kontrola

GlanceAppWidget popisuje obsah, GlanceAppWidgetReceiver přijímá události. Po změně dat volám update nebo updateAll.

Ověřím dvě různě nastavené instance, resize, smazání a návrat po zániku procesu. Diagnostika: Logcat a `adb shell dumpsys appwidget`. Chybu načtení hledám v podporovaných třídách layoutu, resources, manifestu a metadatech.

## Otázky k procvičení

1. Které soubory a deklarace musíš propojit, aby systém nabídl a zobrazil widget?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Potřebuji layout v res/layout, metadata AppWidgetProviderInfo v res/xml a implementaci AppWidgetProvideru. V manifestu deklaruju receiver s akcí APPWIDGET_UPDATE a meta-data odkazem na XML konfiguraci. Provider připraví RemoteViews a přes AppWidgetManager je předá jednotlivým ID widgetu.</p>
   </details>

2. Kdo provede první aktualizaci po povinné konfiguraci a jak oddělíš nastavení dvou instancí widgetu?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>První aktualizaci po běžné povinné počáteční konfiguraci provede konfigurační Activity sama. Uloží volby, aktualizuje widget a vrátí RESULT_OK s appWidgetId. Nastavení každé instance ukládám podle jejího ID; při odstranění instance její nastavení uklidím.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 12, str. 9–28, 30–44. Upřesnění exportu receiveru: odkazovaná oficiální dokumentace.

[↑ Na začátek](32%20-%20Implementace%20widgetu.md#32-widgety-kroky-pot%C5%99ebn%C3%A9-pro-implementaci)

[← 31 - Widgety a jejich druhy](31%20-%20Widgety%20a%20jejich%20druhy.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [33 - Autentizace a AccountManager →](33%20-%20Autentizace%20a%20AccountManager.md)
