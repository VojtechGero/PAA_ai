# 30. Senzory, SensorFramework, events, manifest

[← 29 - Senzory](29%20-%20Senzory.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [31 - Widgety a jejich druhy →](31%20-%20Widgety%20a%20jejich%20druhy.md)

**Sensor Framework je sada Android API pro nalezení senzorů a příjem jejich měření.** Hlavní typy patří do balíčku `android.hardware`. Framework sjednocuje práci různých zařízení, ale aplikace stále musí ošetřit chybějící senzor, význam dat, životnost odběru a případná oprávnění.

## Obsah

- [SensorManager a Sensor](30%20-%20SensorFramework%20events%20a%20manifest.md#sensormanager-a-sensor)
- [SensorEvent a jeho význam](30%20-%20SensorFramework%20events%20a%20manifest.md#sensorevent-a-jeho-v%C3%BDznam)
- [Listener, registrace a úklid](30%20-%20SensorFramework%20events%20a%20manifest.md#listener-registrace-a-%C3%BAklid)
- [Vzorkování a dávkování událostí](30%20-%20SensorFramework%20events%20a%20manifest.md#vzorkov%C3%A1n%C3%AD-a-d%C3%A1vkov%C3%A1n%C3%AD-ud%C3%A1lost%C3%AD)
- [Manifest: hardware versus oprávnění](30%20-%20SensorFramework%20events%20a%20manifest.md#manifest-hardware-versus-opr%C3%A1vn%C4%9Bn%C3%AD)
- [Otázky k procvičení](30%20-%20SensorFramework%20events%20a%20manifest.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](30%20-%20SensorFramework%20events%20a%20manifest.md#zdroje)

## SensorManager a Sensor

**SensorManager** získáme jako systémovou službu. `getSensorList(TYPE_ALL)` poskytne dostupné senzory, stejná metoda s konkrétním typem jeho varianty a `getDefaultSensor(type)` výchozí senzor nebo `null`.

```kotlin
val manager = getSystemService(Context.SENSOR_SERVICE) as SensorManager
val allSensors = manager.getSensorList(Sensor.TYPE_ALL)
val light: Sensor? = manager.getDefaultSensor(Sensor.TYPE_LIGHT)
```

**Sensor** popisuje zdroj měření: `name`, `vendor`, `version`, `maximumRange`, `resolution`, `power` a možnosti vzorkování. Rozsah není totéž co rozlišení: jedno říká, jak velkou veličinu lze měřit, druhé jak malou změnu lze rozlišit. `reportingMode` rozlišuje například průběžná měření a hlášení při změně; jednorázové trigger senzory mají odpovídající odlišný způsob odběru.

Chybějící senzor není chyba, kterou odstraní přidání oprávnění. Funkci musíme vypnout nebo nabídnout skutečně použitelnou náhradu. U výběru podle výrobce a verze je také potřeba počítat s tím, že preferovaná implementace nemusí být přítomná.

## SensorEvent a jeho význam

Každý **SensorEvent** obsahuje:

| Položka | Význam |
| --- | --- |
| `sensor` | Který zdroj měření událost vytvořil. |
| `values` | Pole hodnot; počet, jednotky i význam závisí na typu senzoru. |
| `accuracy` | Stav přesnosti či spolehlivosti podle konkrétního senzoru. |
| `timestamp` | Monotónní čas měření v nanosekundách. |

U světla čteme jednu hodnotu v luxech, u akcelerometru tři složky v osách zařízení. Jeden listener může odebírat více senzorů, proto je nutné rozlišovat `event.sensor.type`. **Pole `values` se znovu používá**: pokud data ukládáme pro pozdější asynchronní zpracování, pořídíme kopii přes `clone` nebo `copyInto`.

Pro rozdíl časů měření používáme jejich timestampy: `(t2−t1)/1_000_000_000.0` dá sekundy. Není to běžné datum ani čas od Unix epochy. Výpočet rychlosti či úhlu má vycházet z měření, nikoli z předpokladu, že každý callback přišel přesně ve vyžádaném intervalu.

## Listener, registrace a úklid

**SensorEventListener** implementuje `onSensorChanged` pro nová data a `onAccuracyChanged` pro změnu přesnosti. Nízká přesnost například u kompasu může vyžadovat kalibraci nebo opatrnější interpretaci; není totéž jako chybějící hardware.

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

Ukázka předpokládá připravené vlastnosti `manager` a `light`. Callback nezatěžujeme dlouhým výpočtem nebo synchronním zápisem na disk. Příjem lze navázat i na pracovní Handler nebo data bezpečně předat jiné vrstvě. U `callbackFlow` vzniká registrace při sběru a `awaitClose` zajistí odregistrování; stále je nutné správně řídit životnost sběru.

## Vzorkování a dávkování událostí

`SENSOR_DELAY_NORMAL`, `UI`, `GAME` a `FASTEST` vyjadřují požadovanou rychlost. Prezentace uvádí orientačně přibližně 200 ms, 60 ms a 20 ms pro první tři varianty. Místo konstanty lze zadat periodu v mikrosekundách; **není to záruka přesných časových rozestupů**.

Batching umožní události doručit v dávce, například při periodě 20 000 µs s tolerovaným dávkováním do jedné sekundy. Snižuje četnost probouzení, ale zvyšuje latenci doručení. Pro okamžité ovládání hry a pro dlouhodobý záznam proto nemusí být vhodné stejné parametry.

## Manifest: hardware versus oprávnění

```xml
<uses-feature android:name="android.hardware.sensor.accelerometer"
    android:required="true" />
<uses-feature android:name="android.hardware.sensor.compass"
    android:required="false" />
<uses-permission android:name="android.permission.ACTIVITY_RECOGNITION" />
```

Deklarace patří pod `<manifest>`. **`uses-feature` popisuje schopnost zařízení**: povinný akcelerometr může při distribuci filtrovat zařízení bez něj. Nepovinný kompas dovolí instalaci i bez podpory a aplikace má jeho dostupnost ověřit za běhu. **`uses-permission` žádá přístup**: příslušné krokoměrové funkce od API 29 vyžadují runtime souhlas s rozpoznáváním aktivity.

Pro některé vysokofrekvenční odběry existuje `HIGH_SAMPLING_RATE_SENSORS`; není to univerzální oprávnění ke všem senzorům. Stejně nelze oprávněním k poloze automaticky vyřešit každý senzorový scénář. Běžné senzory jako světlo často nevyžadují samostatný runtime dialog, ale stále platí omezení běhu na pozadí a potřeba ukončit nepotřebný odběr.

## Otázky k procvičení

Jak se liší SensorManager, Sensor a SensorEvent? Proč kopírovat `values` před uložením? Co vyjadřuje timestamp a proč nelze spoléhat na přesnou periodu callbacků? Jak se liší `uses-feature` a `uses-permission`?

## Zdroje

Hlavní zdroj: PDF 11, str. 7, 14–23, 34, 41–42.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](30%20-%20SensorFramework%20events%20a%20manifest.md#30-senzory-sensorframework-events-manifest)

[← 29 - Senzory](29%20-%20Senzory.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [31 - Widgety a jejich druhy →](31%20-%20Widgety%20a%20jejich%20druhy.md)
