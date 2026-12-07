# 29. Senzory, rozdělení, workflow, souřadný systém

[← 28 - Retrofit](28%20-%20Retrofit.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [30 - SensorFramework events a manifest →](30%20-%20SensorFramework%20events%20a%20manifest.md)

**Senzor převádí fyzikální jev na měření, se kterým pracuje aplikace.** Telefon tak může reagovat na pohyb, otočení nebo osvětlení. Pro správné použití nestačí jen získat čísla: musíme vědět, co znamenají, v jakých jsou jednotkách a vůči kterým osám platí.

## Obsah

- [Rozdělení podle měřené veličiny](29%20-%20Senzory.md#rozd%C4%9Blen%C3%AD-podle-m%C4%9B%C5%99en%C3%A9-veli%C4%8Diny)
- [Workflow od výběru po ukončení měření](29%20-%20Senzory.md#workflow-od-v%C3%BDb%C4%9Bru-po-ukon%C4%8Den%C3%AD-m%C4%9B%C5%99en%C3%AD)
- [Význam měřených hodnot](29%20-%20Senzory.md#v%C3%BDznam-m%C4%9B%C5%99en%C3%BDch-hodnot)
- [Souřadný systém zařízení a displeje](29%20-%20Senzory.md#sou%C5%99adn%C3%BD-syst%C3%A9m-za%C5%99%C3%ADzen%C3%AD-a-displeje)
- [Světová soustava a orientace](29%20-%20Senzory.md#sv%C4%9Btov%C3%A1-soustava-a-orientace)
- [Otázky k procvičení](29%20-%20Senzory.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](29%20-%20Senzory.md#zdroje)

## Rozdělení podle měřené veličiny

| Skupina | Příklady | Co měří nebo odhadují |
| --- | --- | --- |
| Pohybové | Akcelerometr, gyroskop, gravitace, lineární zrychlení, rotation vector | Zrychlení, úhlovou rychlost a orientaci. |
| Prostředí | Světlo, tlak, okolní teplota, relativní vlhkost | Vlastnosti okolního prostředí. |
| Polohové a orientační | Magnetometr a odhad orientace z kombinovaných měření | Magnetické pole a natočení zařízení. |

Senzor přiblížení může hlásit vzdálenost nebo jen stav blízko/daleko. Zeměpisnou polohu získáváme přes **Location API**, například fused provider; GPS není běžný senzor obsluhovaný listenerem SensorManageru. Ne každé zařízení má všechny typy, proto je dostupnost součást návrhu funkce.

**Hardwarový senzor** má fyzický měřicí prvek. **Virtuální senzor** vrací odvozenou veličinu. **Sensor fusion** spojuje několik vstupů: například gyroskop rychle reaguje na rotaci, ale integrací se hromadí drift; další senzory pomohou odhad dlouhodobě korigovat. Výsledek proto nemusí odpovídat samostatnému čipu stejného jména.

## Workflow od výběru po ukončení měření

1. Určíme potřebnou veličinu a přijatelné jednotky, přesnost a četnost.
2. Získáme **SensorManager**, zjistíme dostupné senzory a zvolíme vhodný **Sensor**.
3. Ošetříme chybějící hardware nebo připravíme náhradu se správným zpracováním.
4. Přihlásíme listener, který přijímá **SensorEvent**.
5. Zkontrolujeme typ měření, interpretujeme hodnoty, případně je filtrujeme a převedeme souřadnice.
6. Výsledek zobrazíme či uložíme a po skončení potřeby měření listener odhlásíme.

```text
Fyzikální jev → senzor / sensor hub → HAL → systémová služba
             → SensorManager → callback aplikace → zpracování
```

HAL sjednocuje přístup k různému hardwaru, ne jeho přesnost a přítomnost. Náhrada gravitačního senzoru akcelerometrem například není jen změna konstanty: akcelerometr zahrnuje i zrychlení pohybu, které je potřeba oddělit.

U měření vázaného na interakci lze registraci párovat v `onResume` a `onPause`. Frekvenci volíme nejnižší, která účelu stačí; vyšší četnost zatěžuje zpracování i baterii. Konkrétní třídy, události a manifest podrobně rozebírá samostatný okruh 30.

## Význam měřených hodnot

Akcelerometr udává **m/s² včetně gravitační složky**. Telefon položený displejem nahoru má v klidu přibližně `z = +9,81 m/s²`, nikoli samé nuly. Ve volném pádu se velikost měření blíží nule. `TYPE_LINEAR_ACCELERATION` odhaduje pohyb bez gravitace, `TYPE_GRAVITY` gravitační složku.

Gyroskop vrací **rad/s**, tedy rychlost otáčení, nikoli přímo úhel. Integrace `úhel += rychlost × Δt` odhaduje natočení, ale hromadí chybu. Magnetometr používá **µT**, osvětlení se měří v **luxech** a tlak v **hPa**. Odhad výšky z tlaku ovlivňuje počasí; stejné číslo proto nelze interpretovat bez znalosti druhu senzoru.

Jednoduchý low-pass filtr může odhadovat pomalou gravitační složku: `g = α·g + (1−α)·a`. Rozdíl `a−g` pak odhaduje pohyb. Vyšší vyhlazení obvykle znamená pomalejší reakci. Filtr i práh například pro detekci zatřesení je potřeba volit podle účelu a ověřit na zařízení.

## Souřadný systém zařízení a displeje

Android používá pravotočivou soustavu ve **výchozí orientaci zařízení**:

- **X** směřuje doprava podél displeje.
- **Y** směřuje nahoru podél displeje.
- **Z** směřuje z displeje ven k pozorovateli.

Výchozí orientace nemusí být vždy portrait; některá zařízení mají přirozenou orientaci na šířku. **Osy zůstávají spojené s tělem zařízení a nepřehodí se automaticky při rotaci UI.** V landscape proto například fyzická osa X nemusí znamenat vodorovný směr aktuální obrazovky. Pro ovládání podle obrazu použijeme vztah k rotaci displeje a případně `remapCoordinateSystem`.

## Světová soustava a orientace

Ve světové soustavě používané pro odpovídající rotační převody míří **X na východ, Y k magnetickému severu a Z vzhůru**. Rotační matice popisuje vztah soustavy zařízení a světa. Z gravitace a magnetického pole ji lze získat přes `getRotationMatrix`, z rotation vectoru přes `getRotationMatrixFromVector`.

`getOrientation` odvodí **azimut, pitch a roll** v radiánech. Pro zobrazení ve stupních je převedeme; u azimutu lze výsledek normalizovat do rozsahu 0–360°. Při kompasu navíc rozlišujeme magnetický a zeměpisný sever. Magnetické rušení či špatná kalibrace mohou výsledek znehodnotit, přestože se data technicky doručují.

## Otázky k procvičení

Jak se liší fyzický senzor, virtuální senzor a sensor fusion? Popiš celý workflow měření. Proč telefon v klidu nemá nulové zrychlení a proč otočení UI samo nepřemapuje osy? Jak vznikne rotační matice a co z ní získáme?

## Zdroje

Hlavní zdroj: PDF 11, str. 4–12, 14–18, 21–22, 25–33, 37–39, 42.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](29%20-%20Senzory.md#29-senzory-rozd%C4%9Blen%C3%AD-workflow-sou%C5%99adn%C3%BD-syst%C3%A9m)

[← 28 - Retrofit](28%20-%20Retrofit.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [30 - SensorFramework events a manifest →](30%20-%20SensorFramework%20events%20a%20manifest.md)
