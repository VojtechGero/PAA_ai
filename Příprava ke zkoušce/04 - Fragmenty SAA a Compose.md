# Fragmenty, SAA a Compose

[← Předchozí téma](03%20-%20Resources%20a%20klasick%C3%A9%20UI.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [Úvod repozitáře](../README.md) · [Další téma →](05%20-%20Persistence%20soubory%20SQLite%20a%20Room.md)

**Okruhy 8–9** · přibližně 2 minuty

Zdroj: PDF 5, str. 40–74.

## Fragmenty

Fragment je znovupoužitelná část obrazovky s vlastní logikou a životním cyklem. **Je hostovaný aktivitou**, sám není samostatným vstupem jako Activity. Například seznam a detail mohou být na telefonu postupně a na tabletu vedle sebe.

```text
onAttach → onCreate → onCreateView → onViewCreated
→ onStart → onResume
→ onPause → onStop → onDestroyView → onDestroy → onDetach
```

Zásadní jsou **dva životní cykly: fragmentu a jeho View**. Na back stacku může fragment přežít, ale jeho View se zničí. Proto v `onDestroyView` uvolním binding a pozorování UI vážu na `viewLifecycleOwner`.

`FragmentManager` provádí transakce `add`, `replace`, `remove`; `addToBackStack` umožní vrátit transakci tlačítkem Zpět. Data předávám přes **arguments / Bundle**, ne vlastním konstruktorem, který by systém neuměl obnovit. Společný stav řeší sdílený ViewModel, jednorázový výsledek Fragment Result API.

## Single Activity Application

**SAA = jedna hlavní aktivita, více obrazovek uvnitř.** Obrazovky mohou být fragmenty nebo Compose destinace. Jedna aktivita tedy neznamená jednu obrazovku.

Navigation Component má:

- **Graf:** jaké jsou obrazovky a přechody.
- **NavHost:** místo, kde se aktuální obrazovka ukazuje.
- **NavController:** provádí navigaci a spravuje back stack.

Výhody: společná lišta, snadnější sdílení stavu a centrální navigace. Pozor na složitý graf a přerostlou hlavní aktivitu.

## Jetpack Compose

Compose je deklarativní UI: **`UI = funkce(stav)`**. Místo „najdi TextView a změň text“ řeknu „pro tento stav zobraz tento text“. Změna pozorovaného stavu vyvolá **recomposition**, tedy nové vyhodnocení dotčeného popisu UI.

```kotlin
@Composable
fun Counter() {
    var count by rememberSaveable { mutableStateOf(0) }
    Button(onClick = { count++ }) { Text("Počet: $count") }
}
```

- `@Composable`: funkce popisující UI.
- `remember`: uchování hodnoty přes recomposition; `rememberSaveable`: také obnova podporovaného malého stavu po znovuvytvoření.
- **State hoisting:** stav vlastní rodič/ViewModel, dítě dostává hodnotu a callback. Stav dolů, události nahoru.
- **Column / Row / Box:** sloupec, řada, vrstvení. **Modifier:** velikost, vzhled a chování; pořadí jeho operací má význam.
- **LazyColumn:** dlouhý seznam bez ručního adaptéru.

Do těla composable nepatří přímé síťové volání. Efekty řeší například `LaunchedEffect`; UI sbírá stav přes `collectAsStateWithLifecycle`. Compose a klasická View lze kombinovat.

---

[← Předchozí téma](03%20-%20Resources%20a%20klasick%C3%A9%20UI.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [Úvod repozitáře](../README.md) · [Další téma →](05%20-%20Persistence%20soubory%20SQLite%20a%20Room.md)
