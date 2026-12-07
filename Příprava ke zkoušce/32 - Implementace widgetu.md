# 32. Widgety, kroky potřebné pro implementaci

[← 31 - Widgety a jejich druhy](31%20-%20Widgety%20a%20jejich%20druhy.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [33 - Autentizace a AccountManager →](33%20-%20Autentizace%20a%20AccountManager.md)

**Předtermín:** Tento okruh je podle aktuálního zadání vynechaný (otázky 31–35).

Implementace klasického app widgetu propojuje **layout, metadata, receiver, aktualizaci a akce**. Nestačí vytvořit XML vzhled: systém musí znát provider, host musí dostat použitelný obsah a každá instance potřebuje správné údaje i chování.

## Obsah

- [1. Připravit vzhled podporovaný RemoteViews](32%20-%20Implementace%20widgetu.md#1-p%C5%99ipravit-vzhled-podporovan%C3%BD-remoteviews)
- [2. Definovat AppWidgetProviderInfo](32%20-%20Implementace%20widgetu.md#2-definovat-appwidgetproviderinfo)
- [3. Implementovat provider a aktualizaci všech požadovaných ID](32%20-%20Implementace%20widgetu.md#3-implementovat-provider-a-aktualizaci-v%C5%A1ech-po%C5%BEadovan%C3%BDch-id)
- [4. Propojit provider a metadata v manifestu](32%20-%20Implementace%20widgetu.md#4-propojit-provider-a-metadata-v-manifestu)
- [5. Zpracovat životní cyklus a konfiguraci](32%20-%20Implementace%20widgetu.md#5-zpracovat-%C5%BEivotn%C3%AD-cyklus-a-konfiguraci)
- [6. Naplánovat obnovu a vyřešit interakce](32%20-%20Implementace%20widgetu.md#6-napl%C3%A1novat-obnovu-a-vy%C5%99e%C5%A1it-interakce)
- [Glance a ověření výsledku](32%20-%20Implementace%20widgetu.md#glance-a-ov%C4%9B%C5%99en%C3%AD-v%C3%BDsledku)
- [Otázky k procvičení](32%20-%20Implementace%20widgetu.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](32%20-%20Implementace%20widgetu.md#zdroje)

## 1. Připravit vzhled podporovaný RemoteViews

Do `res/layout/widget_note.xml` vložíme pouze podporované prvky. Například LinearLayout s TextView a tlačítkem Obnovit. ID prvků slouží jako cíle operací RemoteViews. Výchozí vzhled musí dávat smysl i před dokončením načítání.

RemoteViews nemá běžnou referenci na TextView. Použijeme například `setTextViewText(R.id.title, text)`, `setViewVisibility` nebo `setOnClickPendingIntent`. Nepodporovaný custom View či ConstraintLayout může vést k chybě načtení widgetu v launcheru.

## 2. Definovat AppWidgetProviderInfo

Soubor v `res/xml`, například `widget_note_info.xml`, určí počáteční layout, velikost, náhled, resize a obnovu. Zkrácený příklad:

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

Buňkové rozměry pomáhají novějším launcherům, starší používají rozměry v dp. Nula v `updatePeriodMillis` vypne tuto periodickou obnovu; neznamená zákaz aktualizace z aplikace. Její nejkratší podporovaný interval je **30 minut**, navíc s možným odkladem.

## 3. Implementovat provider a aktualizaci všech požadovaných ID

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

Ukázka předpokládá existující layout a Activity. Request kód zde rozlišuje instance PendingIntentu. Dlouhé načítání databáze nebo sítě do callbacku nepatří: provider dědí z BroadcastReceiveru a jeho obsluha má rychle skončit.

## 4. Propojit provider a metadata v manifestu

```xml
<receiver android:name=".NoteWidgetProvider" android:exported="false">
    <intent-filter>
        <action android:name="android.appwidget.action.APPWIDGET_UPDATE" />
    </intent-filter>
    <meta-data android:name="android.appwidget.provider"
        android:resource="@xml/widget_note_info" />
</receiver>
```

Zápis patří do `<application>`. Metadata mají přesné systémové jméno; bez propojení systém nezná konfiguraci widgetu. **Upřesnění prezentace:** u příslušných komponent s intent filtrem je nutná explicitní hodnota `exported`, nikoli vždy hodnota `true`. Systémové widgetové broadcasty mohou být doručeny i neexportovanému provideru. Viz [oficiální deklarace widgetového receiveru](https://developer.android.com/develop/ui/compose/glance/create-app-widget).

## 5. Zpracovat životní cyklus a konfiguraci

`onEnabled` přichází při první instanci, `onUpdate` pro aktualizované instance, `onDeleted` pro odstraněná ID a `onDisabled` po odstranění poslední instance. `onAppWidgetOptionsChanged` oznamuje změny options včetně velikosti. `onReceive` v AppWidgetProvideru tyto akce rozděluje do callbacků; při vlastní obsluze necháváme proběhnout `super.onReceive`.

Nastavení například zvoleného seznamu ukládáme podle **appWidgetId** a při smazání ho uklidíme. Volitelná konfigurační Activity dostane ID v Intentu. Začne s výsledkem `RESULT_CANCELED`, po potvrzení uloží volby, **sama provede první aktualizaci**, vrátí `RESULT_OK` s ID a skončí. U běžné povinné počáteční konfigurace se nelze spoléhat na úvodní `onUpdate` místo tohoto kroku.

## 6. Naplánovat obnovu a vyřešit interakce

Kliknutí může otevřít Activity nebo přes explicitní broadcast zadat vlastní akci. Příjemce ověří action a ID. Pro aktualizaci po změně dat lze vytvořit RemoteViews přímo z odpovídající pracovní vrstvy. Pravidelné stahování je vhodné zadat **WorkManageru**, jehož periodická práce má minimální interval 15 minut a může být odložena. Unikátní plán zamezí založení stejné periodické práce pro každou instanci; po zániku poslední instance ho lze zrušit.

U kolekčního widgetu klasický přístup používá **RemoteViewsService a RemoteViewsFactory**. Host získává řádky přes `getViewAt`; klikání může kombinovat PendingIntent template a fill-in data položky. Existují i novější mechanismy kolekcí. Důležité je oddělit data jednotlivých instancí a nezaměnit identitu Intentů pouze s jejich extras.

## Glance a ověření výsledku

V Glance tvoří obsah `GlanceAppWidget`, systémové události zpracuje `GlanceAppWidgetReceiver` a stav lze uchovat pomocí jeho stavového API. Po změně dat se vyvolá `update` nebo `updateAll`; nejde o automaticky trvale živou Compose obrazovku.

Ověříme přidání dvou různě nastavených instancí, resize, odstranění a návrat po zániku procesu. Pro diagnostiku pomůže `adb shell dumpsys appwidget` a Logcat. Pokud se zobrazuje chyba načtení, kontrolujeme podporované třídy layoutu, resources, manifest a metadata. Obnova z persistentních dat je důležitější než spoléhání na proměnné poslední instance receiveru.

## Otázky k procvičení

Jaké soubory a deklarace musí být propojené? Kdo provede první update po konfiguraci? Proč není WorkManager přesný patnáctiminutový časovač?

## Zdroje

Hlavní zdroj: PDF 12, str. 9–28, 30–44. Upřesnění exportu receiveru: odkazovaná oficiální dokumentace.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](32%20-%20Implementace%20widgetu.md#32-widgety-kroky-pot%C5%99ebn%C3%A9-pro-implementaci)

[← 31 - Widgety a jejich druhy](31%20-%20Widgety%20a%20jejich%20druhy.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [33 - Autentizace a AccountManager →](33%20-%20Autentizace%20a%20AccountManager.md)
