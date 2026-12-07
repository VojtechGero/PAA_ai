# 29. Senzory, rozdělení, workflow, souřadný systém

[← 28 - Retrofit](28%20-%20Retrofit.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [30 - SensorFramework events a manifest →](30%20-%20SensorFramework%20events%20a%20manifest.md)

## Obsah

- [Senzor](29%20-%20Senzory.md#senzor)
- [Rozdělení podle veličiny](29%20-%20Senzory.md#rozd%C4%9Blen%C3%AD-podle-veli%C4%8Diny)
- [Hardware, virtuální senzor, sensor fusion](29%20-%20Senzory.md#hardware-virtu%C3%A1ln%C3%AD-senzor-sensor-fusion)
- [Workflow měření](29%20-%20Senzory.md#workflow-m%C4%9B%C5%99en%C3%AD)
- [Akcelerometr a gravitace](29%20-%20Senzory.md#akcelerometr-a-gravitace)
- [Další jednotky](29%20-%20Senzory.md#dal%C5%A1%C3%AD-jednotky)
- [Souřadný systém zařízení](29%20-%20Senzory.md#sou%C5%99adn%C3%BD-syst%C3%A9m-za%C5%99%C3%ADzen%C3%AD)
- [Světová soustava a orientace](29%20-%20Senzory.md#sv%C4%9Btov%C3%A1-soustava-a-orientace)
- [Otázky k procvičení](29%20-%20Senzory.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](29%20-%20Senzory.md#zdroje)

## Senzor

**Převádí fyzikální jev na naměřené hodnoty.** Telefon díky tomu reaguje na pohyb, natočení nebo okolní světlo.

U každé hodnoty musím vědět: **co měří, v jaké jednotce a vůči jakým osám**. Stejné číslo má u světla a akcelerometru jiný význam.

## Rozdělení podle veličiny

- **Pohybové** - akcelerometr, gyroskop, gravitace, lineární zrychlení, rotation vector.
- **Prostředí** - světlo, tlak, okolní teplota, vlhkost.
- **Polohové a orientační** - magnetometr a odhad orientace z kombinovaných měření.
- **Přiblížení** - vzdálenost nebo jen stav blízko/daleko.

Zeměpisná poloha přes GPS nebo fused provider používá **Location API**. Není to běžný odběr přes SensorManager listener. Ne každý telefon má všechny senzory.

## Hardware, virtuální senzor, sensor fusion

- **Hardwarový senzor** - fyzický měřicí prvek.
- **Virtuální senzor** - vypočtená veličina, například odhad pohybu bez gravitace.
- **Sensor fusion** - spojení více měření pro lepší odhad.

Příklad: gyroskop rychle zachytí rotaci, ale při integraci se hromadí chyba (drift). Další senzory pomohou odhad dlouhodobě korigovat. Virtuální senzor proto nemusí znamenat samostatný čip.

## Workflow měření

1. Vybrat veličinu, potřebnou přesnost a četnost.
2. Získat SensorManager a najít vhodný Sensor.
3. Ošetřit chybějící senzor.
4. Registrovat listener pro SensorEvent.
5. Zpracovat správné hodnoty, jednotky a souřadnice.
6. Když měření není potřeba, listener odregistrovat.

```text
Fyzikální jev → senzor / sensor hub → HAL → systémová služba
→ SensorManager → callback aplikace → zpracování
```

HAL sjednocuje přístup k různému hardwaru, nezaručuje stejnou přesnost ani přítomnost senzoru. API a manifest podrobně řeší otázka 30.

## Akcelerometr a gravitace

- **Akcelerometr** - m/s², včetně gravitační složky.
- Telefon v klidu displejem nahoru: přibližně **z = +9,81 m/s²**.
- Ve volném pádu se velikost měření blíží nule.
- **TYPE_GRAVITY** - odhad gravitační složky.
- **TYPE_LINEAR_ACCELERATION** - odhad zrychlení pohybu bez gravitace.

Akcelerometr proto nejde bez změny zpracování zaměnit za gravitační senzor.

Jednoduchý low-pass filtr odhaduje pomalou gravitační složku: `g = α·g + (1−α)·a`. Rozdíl `a−g` odhaduje pohyb. Větší vyhlazení obvykle znamená pomalejší reakci.

## Další jednotky

- **Gyroskop** - rad/s, rychlost otáčení. Úhel lze odhadovat `úhel += rychlost × Δt`, ale roste chyba.
- **Magnetometr** - µT.
- **Světlo** - lux.
- **Tlak** - hPa. Odhad výšky ovlivňuje i počasí.

## Souřadný systém zařízení

Pravotočivá soustava ve výchozí orientaci:

- **X doprava** podél displeje.
- **Y nahoru** podél displeje.
- **Z ven z displeje** k pozorovateli.

Výchozí orientace nemusí být portrait. **Osy drží k tělu zařízení; otočení UI do landscape je samo nepřehodí.** Pro ovládání podle obrazu zohledním rotaci displeje a případně použiju `remapCoordinateSystem`.

## Světová soustava a orientace

Pro odpovídající převody: **X východ, Y magnetický sever, Z vzhůru**.

- **Rotační matice** - vztah soustavy zařízení a světa.
- **`getRotationMatrix`** - z gravitace a magnetického pole.
- **`getRotationMatrixFromVector`** - z rotation vectoru.
- **`getOrientation`** - azimut, pitch a roll v radiánech; pro stupně je převedu.

**Azimut** určuje směr osy Y vůči magnetickému severu, **pitch** náklon kolem X a **roll** náklon kolem Y. Například azimut 0 znamená sever, π/2 východ.

Kompas musí počítat s rozdílem magnetického a zeměpisného severu. Rušení a špatná kalibrace mohou znehodnotit orientaci i při správně doručovaných datech.

## Otázky k procvičení

1. Proč telefon v klidu nemá nulové zrychlení z akcelerometru a čím se liší od lineárního zrychlení?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Akcelerometr zahrnuje gravitační složku. V klidu displejem nahoru proto typicky naměří přibližně <code>z = +9,81 m/s²</code>. Lineární zrychlení odhaduje pohyb bez gravitace, takže v klidu má být přibližně nulové. Ve volném pádu se naopak velikost měření akcelerometru blíží nule.</p>
   </details>

2. Jak míří osy zařízení a co musíš řešit při zobrazení kompasu po otočení UI do landscape?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Ve výchozí orientaci míří X doprava, Y nahoru a Z ven z displeje. Osy zůstávají spojené s tělem zařízení a otočení UI je samo nepřehodí. Pro kompas zohledním rotaci displeje a podle potřeby přemapuju souřadnice přes <code>remapCoordinateSystem</code>.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 11, str. 4–12, 14–18, 21–22, 25–33, 37–39, 42.

[↑ Na začátek](29%20-%20Senzory.md#29-senzory-rozd%C4%9Blen%C3%AD-workflow-sou%C5%99adn%C3%BD-syst%C3%A9m)

[← 28 - Retrofit](28%20-%20Retrofit.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [30 - SensorFramework events a manifest →](30%20-%20SensorFramework%20events%20a%20manifest.md)
