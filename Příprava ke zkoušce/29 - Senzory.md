# 29. Senzory, rozdělení, základní operace

[← 28 - Retrofit](28%20-%20Retrofit.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [30 - Widgety a jejich druhy →](30%20-%20Widgety%20a%20jejich%20druhy.md)

**Senzor převádí fyzikální jev na data, se kterými může aplikace pracovat.** Telefon díky němu pozná pohyb, otočení, osvětlení nebo přiblížení k obličeji. Aplikace běžně nečte přímo elektronický čip: používá Android Sensor Framework, který sjednocuje přístup k různému hardwaru.

## Obsah

- [Rozdělení podle měřené veličiny a původu dat](29%20-%20Senzory.md#rozd%C4%9Blen%C3%AD-podle-m%C4%9B%C5%99en%C3%A9-veli%C4%8Diny-a-p%C5%AFvodu-dat)
- [Čtyři základní typy Sensor Frameworku](29%20-%20Senzory.md#%C4%8Dty%C5%99i-z%C3%A1kladn%C3%AD-typy-sensor-frameworku)
- [Registrace, čtení a ukončení odběru](29%20-%20Senzory.md#registrace-%C4%8Dten%C3%AD-a-ukon%C4%8Den%C3%AD-odb%C4%9Bru)
- [Jednotky, osy a interpretace hodnot](29%20-%20Senzory.md#jednotky-osy-a-interpretace-hodnot)
- [Frekvence, oprávnění a úspora energie](29%20-%20Senzory.md#frekvence-opr%C3%A1vn%C4%9Bn%C3%AD-a-%C3%BAspora-energie)
- [Otázky k procvičení](29%20-%20Senzory.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](29%20-%20Senzory.md#zdroje)

## Rozdělení podle měřené veličiny a původu dat

| Skupina | Příklady | Co z hodnot zjistíme |
| --- | --- | --- |
| Pohybové | Akcelerometr, gyroskop, gravitační senzor, lineární zrychlení, rotation vector | Zrychlení, rychlost otáčení a odhad orientace. |
| Prostředí | Světlo, tlak, okolní teplota, relativní vlhkost | Vlastnosti okolního prostředí. |
| Polohové a orientační | Magnetometr, kombinovaný odhad orientace | Směr magnetického pole a natočení zařízení. |

Senzor přiblížení může hlásit vzdálenost nebo jen stav blízko/daleko. Určování zeměpisné polohy přes GPS/GNSS a fused provider je související téma, ale používá **Location API**, nikoli běžný `SensorManager` listener.

**Hardwarový senzor** má fyzický měřicí prvek. **Virtuální senzor** poskytuje odvozenou veličinu. **Sensor fusion** kombinuje několik měření, aby omezila jejich slabiny: gyroskop dobře zachytí rychlou rotaci, ale integrací se hromadí drift; gravitace a magnetické pole mohou odhad dlouhodobě korigovat. Výsledkem může být rotation vector. Dostupnost virtuálního senzoru proto není zárukou samostatného čipu stejného jména.

## Čtyři základní typy Sensor Frameworku

**SensorManager** získáváme jako systémovou službu. Nabízí seznam senzorů, registraci odběru a pomocné výpočty. **Sensor** popisuje konkrétní zdroj: typ, výrobce, verzi, rozsah, rozlišení, spotřebu a možnosti vzorkování. **SensorEvent** je jedno měření s polem `values`, zdrojem, přesností a časovou značkou. **SensorEventListener** přijímá nové hodnoty v `onSensorChanged` a změnu přesnosti v `onAccuracyChanged`.

```kotlin
val manager = getSystemService(Context.SENSOR_SERVICE) as SensorManager
val available = manager.getSensorList(Sensor.TYPE_ALL)
val light = manager.getDefaultSensor(Sensor.TYPE_LIGHT)
```

`getDefaultSensor` může vrátit `null`. Funkci potom vypneme nebo zvolíme smysluplnou náhradu. Nahrazení gravitačního senzoru akcelerometrem například vyžaduje změnit zpracování: akcelerometr obsahuje i zrychlení pohybu, nejde o zaměnitelné hodnoty bez další úpravy.

## Registrace, čtení a ukončení odběru

Základní postup je získat manager, najít senzor, vytvořit listener, registrovat ho a nakonec odregistrovat. Pro měření potřebné jen během interakce se obrazovkou lze párovat `onResume` a `onPause`:

```kotlin
private val listener = object : SensorEventListener {
    override fun onSensorChanged(event: SensorEvent) {
        if (event.sensor.type == Sensor.TYPE_LIGHT) {
            val lux = event.values[0]
            showLux(lux)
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

Ukázka předpokládá připravené vlastnosti `manager` a `light`. Callback má být rychlý. **Pole `event.values` se může znovu používat**, takže při předání hodnot jiné úloze vytvoříme kopii, například `clone()`. `timestamp` používá monotónní čas v nanosekundách; pro časový rozdíl měření je vhodnější než kalendářní čas telefonu.

## Jednotky, osy a interpretace hodnot

Akcelerometr udává **m/s² včetně gravitační složky**. Telefon položený displejem nahoru má v klidu přibližně `z = +9,81 m/s²`; nula ve všech osách tedy není běžný klidový stav. `TYPE_LINEAR_ACCELERATION` odhaduje pohyb bez gravitace. Gyroskop vrací **rad/s**, nikoli přímo úhel. Úhel lze odhadovat integrací `úhel += rychlost × Δt`, ale tím roste chyba.

Magnetometr používá **µT**, světelný senzor **luxy** a barometr **hPa**. Tlak lze převést na odhad výšky, který však závisí i na počasí. `TYPE_STEP_COUNTER` vrací kumulativní hodnotu od restartu při aktivovaném senzoru; pro počet v určitém intervalu potřebujeme výchozí hodnotu a zohlednění restartu.

Osy zařízení jsou ve výchozí orientaci **X doprava, Y nahoru a Z z displeje ven**. Nepřehodí se automaticky při otočení UI do landscape. Pro kompas či ovládání podle obrazu proto může být nutné `remapCoordinateSystem`. Matice z `getRotationMatrix` nebo `getRotationMatrixFromVector` umožní odvodit azimut, pitch a roll. Magnetický sever se může lišit od zeměpisného severu.

## Frekvence, oprávnění a úspora energie

`SENSOR_DELAY_NORMAL`, `UI`, `GAME` a `FASTEST` představují různé požadavky na četnost. Lze zadat i periodu v mikrosekundách; jde o požadavek, skutečné doručování se může lišit. Vyšší frekvence znamená více callbacků a větší spotřebu. **Batching** dovolí sbírat události do dávky a méně často budit procesor.

Některé funkce mají zvláštní oprávnění, například rozpoznávání aktivity u krokoměru nebo vysoké vzorkování u vybraných senzorů. `<uses-feature>` zase vyjadřuje požadovaný hardware a není totéž co oprávnění. Volitelný senzor označíme jako nepovinný a ošetříme jeho absenci. Běžný odběr na pozadí má systémová omezení; dlouhodobé měření vyžaduje odpovídající návrh, nikoli zapomenutý listener.

Pro moderní UI lze callback zabalit do `callbackFlow`, vydávat kopie dat přes `trySend` a v `awaitClose` odregistrovat listener. Sběr navázaný na životní cyklus pak řídí také skutečné používání senzoru.

## Otázky k procvičení

Proč akcelerometr v klidu nehlásí samé nuly? Jaký je rozdíl mezi Sensor, SensorEvent a listenerem? Co musíš změnit při zobrazení kompasu v landscape?

## Zdroje

Hlavní zdroj: PDF 11, str. 4–23, 25–42.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](29%20-%20Senzory.md#29-senzory-rozd%C4%9Blen%C3%AD-z%C3%A1kladn%C3%AD-operace)

[← 28 - Retrofit](28%20-%20Retrofit.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [30 - Widgety a jejich druhy →](30%20-%20Widgety%20a%20jejich%20druhy.md)
