# Otázky 7–9

[← Otázky 4–6](04-06%20-%20Resources%2C%20UI%2C%20layouty.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 10–12 →](10-12%20-%20Intenty%2C%20preferences%2C%20soubory.md)

Každá otázka má vlastní výklad. Čísla odpovídají pořadí ve zkouškovém zadání. Ukázky jsou zkrácené a vynechávají importy nebo okolní projekt.

- [7. UI, ListView, Adapter, ViewHolder](07-09%20-%20ListView%2C%20fragmenty%2C%20SAA%20a%20Compose.md#ot%C3%A1zka-07-ui-listview-adapter-viewholder)
- [8. UI fragmenty, použití, asociace s Activity](07-09%20-%20ListView%2C%20fragmenty%2C%20SAA%20a%20Compose.md#ot%C3%A1zka-08-ui-fragmenty-pou%C5%BEit%C3%AD-asociace-s-activity)
- [9. UI, SAA, Jetpack Compose](07-09%20-%20ListView%2C%20fragmenty%2C%20SAA%20a%20Compose.md#ot%C3%A1zka-09-ui-saa-jetpack-compose)

---

## Otázka 07: UI, ListView, Adapter, ViewHolder

**ListView** zobrazuje svislý seznam položek. Data nezná přímo: jejich počet a podobu jednotlivých řádků získává od **Adapteru**. Například ze seznamu poznámek potřebujeme pro každou položku vytvořit řádek s názvem a checkboxem.

### Co dělá Adapter

Adapter propojuje datový model s UI. U klasického `BaseAdapter` jsou důležité metody `getCount()` pro počet položek, `getItem(position)` pro data, `getItemId(position)` pro identifikátor a `getView(position, convertView, parent)` pro podobu řádku.

ListView nevytváří nutně samostatné View pro každý z tisíce záznamů. Zobrazené řádky **recykluje**: když řádek odjede z obrazovky, jeho View může použít pro jinou položku. Parametr `convertView` nabízí takový už existující řádek. Při `null` se layout musí nově nafouknout.

### K čemu slouží ViewHolder

**ViewHolder** uchovává reference na vnitřní prvky řádku, například TextView a CheckBox. Nemusíme je při každém přiřazení dat znovu hledat přes `findViewById`.

```text
getView(position, convertView):
    pokud convertView neexistuje:
        vytvoř řádek a ViewHolder, ulož holder do tagu
    jinak:
        načti holder z tagu
    nastav všechny vlastnosti podle aktuální položky
    vrať řádek
```

Recyklace znamená, že řádek může stále obsahovat stav předchozí položky. Nestačí checkbox pouze zaškrtnout pro dokončené úkoly; musíme mu vždy přiřadit i správnou hodnotu `false` pro ostatní. Stejně je nutné obnovit text, viditelnost a správné listenery.

### Souvislost s RecyclerView

`RecyclerView` používá ViewHolder přímo jako součást návrhu. Adapter implementuje `onCreateViewHolder`, `onBindViewHolder` a `getItemCount`; **LayoutManager** určuje rozmístění. `ListAdapter` s `DiffUtil` pomáhá aktualizovat jen změněné položky. Princip zůstává stejný: vytvoření řádku oddělit od jeho opakovaného naplňování daty.

**Zkus si odpovědět:** Proč po scrollování může checkbox ukazovat stav jiné položky a jak tomu zabráníš?

*Podklady: PDF 5, str. 12–41; původní poznámky k seznamům.*

[↑ Obsah tohoto souboru](07-09%20-%20ListView%2C%20fragmenty%2C%20SAA%20a%20Compose.md#ot%C3%A1zky-79)

---

## Otázka 08: UI fragmenty, použití, asociace s Activity

**Fragment** je znovupoužitelná část UI a jeho chování, hostovaná v Activity. Umožňuje skládat obrazovku z částí a používat různé kombinace na telefonu a tabletu. Například seznam a detail jsou na telefonu dvě postupné obrazovky, na větším displeji mohou být vedle sebe.

### Vztah k Activity a správa fragmentů

Fragment není samostatná systémová komponenta jako Activity a neotevírá se přímo přes `startActivity`. Hostitelská Activity poskytuje prostředí a kontejner, například `FragmentContainerView`. **FragmentManager** řídí transakce `add`, `replace` a `remove`. `addToBackStack` umožní transakci později vrátit tlačítkem Zpět.

Parametry se předávají přes **arguments / Bundle**, aby je systém uměl obnovit. Konstruktor s vlastními povinnými argumenty by standardní obnovu komplikoval. Sdílený stav lze řešit ViewModelem hostitelské Activity, jednorázový výsledek přes Fragment Result API.

### Dva životní cykly

```text
onAttach → onCreate → onCreateView → onViewCreated
→ onStart → onResume
→ onPause → onStop → onDestroyView → onDestroy → onDetach
```

Rozlišujeme život **objektu fragmentu** a jeho **View**. Fragment ponechaný na back stacku může existovat i po `onDestroyView`. Při návratu se jeho UI vytvoří znovu.

```kotlin
override fun onDestroyView() {
    super.onDestroyView()
    _binding = null
}
```

Binding uložený ve fragmentu je nutné uvolnit se zánikem View. Pozorování dat, které mění UI, vážeme na `viewLifecycleOwner`, například `liveData.observe(viewLifecycleOwner)`. Jinak může aktualizace mířit do již zaniklé obrazovky a držet její prvky v paměti.

Fragment je vhodný pro modulární obrazovky a navigaci v klasickém UI. Samotné rozdělení do fragmentů však neřeší oddělení datové logiky: databáze nebo síť se stále typicky obsluhují přes další vrstvy.

**Zkus si odpovědět:** Jak může fragment stále existovat, když už neexistuje jeho View?

*Podklady: PDF 5, str. 40–74; původní poznámky k fragmentům.*

[↑ Obsah tohoto souboru](07-09%20-%20ListView%2C%20fragmenty%2C%20SAA%20a%20Compose.md#ot%C3%A1zky-79)

---

## Otázka 09: UI, SAA, Jetpack Compose

**SAA — Single Activity Application** znamená, že hlavní navigaci aplikace hostuje jedna Activity. Jednotlivé obrazovky uvnitř představují fragmenty nebo Compose destinace. Jedna Activity tedy může zobrazovat přihlášení, seznam i detail.

### Navigace v SAA

Navigation Component rozlišuje **graf** destinací a přechodů, **NavHost** pro zobrazení aktuální destinace a **NavController**, který provádí navigaci a spravuje back stack. Výhodou je společná navigace, snazší sdílení stavu a jednotný rámec obrazovek. Je potřeba zabránit tomu, aby jedna Activity obsahovala všechnu aplikační logiku.

### Jak funguje Jetpack Compose

Compose je **deklarativní** nástroj pro UI v Kotlinu. Funkce označená `@Composable` popisuje, co se má zobrazit pro aktuální stav: **UI = funkce stavu**. Při změně sledovaného stavu může proběhnout **recomposition**, tedy nové vyhodnocení dotčených částí popisu UI.

```kotlin
@Composable
fun Counter() {
    var count by rememberSaveable { mutableStateOf(0) }
    Button(onClick = { count++ }) {
        Text("Počet: $count")
    }
}
```

`remember` uchová hodnotu při recomposition. `rememberSaveable` navíc umožní obnovu podporovaného malého stavu při znovuvytvoření. Ani jeden nenahrazuje databázi pro dlouhodobá data.

### Stav, rozmístění a efekty

**State hoisting** přesune stav k vlastníkovi, například rodiči nebo ViewModelu. Dítě dostane hodnotu a callback: stav teče dolů, události nahoru. To usnadňuje opakované použití a kontrolu chování.

`Column`, `Row` a `Box` vytvářejí sloupec, řadu a vrstvení. **Modifier** doplňuje velikost, odstupy, vzhled a chování; jeho pořadí ovlivňuje výsledek. `LazyColumn` zobrazuje dlouhé seznamy.

Tělo composable se může vyhodnocovat opakovaně, proto do něj nepatří přímé spuštění síťového požadavku. Pro řízené efekty slouží například `LaunchedEffect`. Stav z Flow lze do UI přebírat přes `collectAsStateWithLifecycle`. Compose lze kombinovat s klasickými View.

**Zkus si odpovědět:** Co spustí recomposition a proč SAA neznamená, že celá aplikace má jedinou obrazovku?

*Podklady: PDF 5, str. 40–74; původní poznámky k SAA a Compose.*

[↑ Obsah tohoto souboru](07-09%20-%20ListView%2C%20fragmenty%2C%20SAA%20a%20Compose.md#ot%C3%A1zky-79)

---

[← Otázky 4–6](04-06%20-%20Resources%2C%20UI%2C%20layouty.md) · [Všechny otázky](00%20-%20Rozcestn%C3%ADk.md) · [Úvod](../README.md) · [Otázky 10–12 →](10-12%20-%20Intenty%2C%20preferences%2C%20soubory.md)
