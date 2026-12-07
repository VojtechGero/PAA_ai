# 30. Senzory, SensorFramework, events, manifest

[← 29 - Senzory](29%20-%20Senzory.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [31 - Widgety a jejich druhy →](31%20-%20Widgety%20a%20jejich%20druhy.md)

## Obsah

- [Sensor Framework](30%20-%20SensorFramework%20events%20a%20manifest.md#sensor-framework)
- [Nalezení senzoru](30%20-%20SensorFramework%20events%20a%20manifest.md#nalezen%C3%AD-senzoru)
- [Vlastnosti Sensor](30%20-%20SensorFramework%20events%20a%20manifest.md#vlastnosti-sensor)
- [SensorEvent](30%20-%20SensorFramework%20events%20a%20manifest.md#sensorevent)
- [Listener a životní cyklus](30%20-%20SensorFramework%20events%20a%20manifest.md#listener-a-%C5%BEivotn%C3%AD-cyklus)
- [Frekvence a batching](30%20-%20SensorFramework%20events%20a%20manifest.md#frekvence-a-batching)
- [Manifest a oprávnění](30%20-%20SensorFramework%20events%20a%20manifest.md#manifest-a-opr%C3%A1vn%C4%9Bn%C3%AD)
- [Otázky k procvičení](30%20-%20SensorFramework%20events%20a%20manifest.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](30%20-%20SensorFramework%20events%20a%20manifest.md#zdroje)

## Sensor Framework

**Android API pro nalezení senzorů a příjem měření.** Hlavní typy jsou v `android.hardware`.

- **SensorManager** - správce: seznam senzorů, registrace, pomocné výpočty.
- **Sensor** - popis konkrétního senzoru.
- **SensorEvent** - jedno doručené měření.
- **SensorEventListener** - callbacky pro data a změnu přesnosti.

## Nalezení senzoru

```kotlin
val manager = getSystemService(Context.SENSOR_SERVICE) as SensorManager
val sensors = manager.getSensorList(Sensor.TYPE_ALL)
val light: Sensor? = manager.getDefaultSensor(Sensor.TYPE_LIGHT)
```

- `getSensorList` - seznam všech nebo vybraného typu.
- `getDefaultSensor` - výchozí senzor nebo null.
- Při null vypnu funkci nebo použiju smysluplnou náhradu. Oprávnění chybějící hardware nedoplní.

## Vlastnosti Sensor

- **Name, vendor, version** - název, výrobce, verze.
- **MaximumRange** - největší měřitelná hodnota.
- **Resolution** - rozlišitelná změna.
- **Power** - spotřeba.
- **ReportingMode** - například průběžné měření nebo hlášení při změně.

Jednorázové trigger senzory mají jiný odpovídající odběr. Výběr podle výrobce musí počítat s tím, že preferovaný model v zařízení nemusí být.

## SensorEvent

- **`sensor`** - zdroj měření; typ rozliším přes `event.sensor.type`.
- **`values`** - pole hodnot, význam a jednotky podle senzoru. Světlo má jednu hodnotu, akcelerometr tři osy.
- **`accuracy`** - stav přesnosti / spolehlivosti.
- **`timestamp`** - monotónní čas měření v nanosekundách, nikoli datum od Unix epochy.

Časový rozdíl v sekundách: `(t2−t1)/1_000_000_000.0`. Pro integraci použiju skutečné timestampy, ne předpokládanou periodu callbacků.

**Pole values se znovu používá.** Pro pozdější asynchronní zpracování ho zkopíruju přes `clone()` nebo `copyInto`.

## Listener a životní cyklus

- **`onSensorChanged`** - nová data.
- **`onAccuracyChanged`** - změna přesnosti, například potřeba kalibrace kompasu.
- Pro měření během interakce lze registrovat v onResume a odregistrovat v onPause.

```kotlin
private val listener = object : SensorEventListener {
    override fun onSensorChanged(event: SensorEvent) {
        if (event.sensor.type == Sensor.TYPE_LIGHT) {
            showLux(event.values[0])
        }
    }
    override fun onAccuracyChanged(sensor: Sensor, accuracy: Int) {}
}

override fun onResume() {
    super.onResume()
    light?.let {
        manager.registerListener(listener, it, SensorManager.SENSOR_DELAY_NORMAL)
    }
}

override fun onPause() {
    manager.unregisterListener(listener)
    super.onPause()
}
```

Ukázka předpokládá připravené vlastnosti manager a light. Callback nesmí dlouho počítat ani synchronně zapisovat na disk. Při callbackFlow odregistraci zajistí `awaitClose`.

## Frekvence a batching

Orientační periody z prezentace:

- **NORMAL** - 200 ms.
- **UI** - 60 ms.
- **GAME** - 20 ms.
- **FASTEST** - co nejrychleji.

Lze zadat i periodu v µs. Jde o požadavek, ne záruku přesných rozestupů.

**Batching** - doručování v dávkách. Například perioda 20 000 µs, dávkování do 1 s. Méně probouzení procesoru, ale větší zpoždění doručení. Volím nejnižší četnost, která účelu stačí.

## Manifest a oprávnění

```xml
<uses-feature android:name="android.hardware.sensor.accelerometer"
    android:required="true" />
<uses-feature android:name="android.hardware.sensor.compass"
    android:required="false" />
<uses-permission android:name="android.permission.ACTIVITY_RECOGNITION" />
```

Deklarace jsou pod manifestem:

- **Uses-feature** - požadovaná schopnost. Required true může při distribuci vyřadit zařízení bez senzoru; false dovolí instalaci i bez něj.
- **Uses-permission** - právo přístupu. Krokoměrové funkce od API 29 potřebují runtime souhlas ACTIVITY_RECOGNITION.
- **HIGH_SAMPLING_RATE_SENSORS** - pro některé vysokofrekvenční odběry.
- Světlo běžně nepotřebuje samostatný runtime dialog. Odběr na pozadí ale má systémová omezení.

**Step counter** hlásí kumulativní kroky od restartu při aktivovaném senzoru. Pro počet v intervalu si pamatuju výchozí hodnotu a zohledním restart zařízení.

## Otázky k procvičení

1. Jak se liší SensorManager, Sensor, SensorEvent a SensorEventListener?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>SensorManager vyhledává senzory a spravuje odběr. Sensor popisuje konkrétní zdroj měření a jeho vlastnosti. SensorEvent obsahuje jedno měření, jeho hodnoty, čas a přesnost. SensorEventListener přijímá nové hodnoty a změny přesnosti v callbackách.</p>
   </details>

2. Proč před pozdějším zpracováním kopíruješ values a odregistruješ nepotřebný listener?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Systém může pole values znovu použít, proto pro pozdější asynchronní zpracování vytvořím kopii, například clone. Registrace drží aktivní odběr; když už měření nepotřebuji, odregistruju listener, aby se zbytečně nezpracovávala data a nespotřebovávala baterie.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 11, str. 7, 14–23, 34, 41–42.

[↑ Na začátek](30%20-%20SensorFramework%20events%20a%20manifest.md#30-senzory-sensorframework-events-manifest)

[← 29 - Senzory](29%20-%20Senzory.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [31 - Widgety a jejich druhy →](31%20-%20Widgety%20a%20jejich%20druhy.md)
