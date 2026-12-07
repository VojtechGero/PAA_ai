# 08. UI fragmenty, použití, asociace s Activity

[← 07 - ListView Adapter a ViewHolder](07%20-%20ListView%20Adapter%20a%20ViewHolder.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [09 - SAA a Jetpack Compose →](09%20-%20SAA%20a%20Jetpack%20Compose.md)

## Obsah

- [Fragment](08%20-%20Fragmenty.md#fragment)
- [Vložení a FragmentManager](08%20-%20Fragmenty.md#vlo%C5%BEen%C3%AD-a-fragmentmanager)
- [Životní cyklus](08%20-%20Fragmenty.md#%C5%BEivotn%C3%AD-cyklus)
- [Fragment a jeho View mají jinou životnost](08%20-%20Fragmenty.md#fragment-a-jeho-view-maj%C3%AD-jinou-%C5%BEivotnost)
- [Argumenty a komunikace](08%20-%20Fragmenty.md#argumenty-a-komunikace)
- [Příklad seznam → detail → zpět](08%20-%20Fragmenty.md#p%C5%99%C3%ADklad-seznam--detail--zp%C4%9Bt)
- [Otázky k procvičení](08%20-%20Fragmenty.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](08%20-%20Fragmenty.md#zdroje)

## Fragment

**Část UI a jeho chování vložená do Activity.** Umožňuje skládat obrazovky z menších částí a používat je v různém uspořádání.

Příklad: na telefonu je seznam a detail postupně za sebou, na tabletu mohou být vedle sebe.

Fragment potřebuje hostitele. Není samostatná systémová komponenta jako Activity a neotevírá se přes `startActivity()`.

## Vložení a FragmentManager

- **Activity** poskytne prostředí a kontejner, například `FragmentContainerView`.
- **FragmentManager** spravuje fragmenty a provádí transakce.
- **`add`** - přidání, **`replace`** - nahrazení, **`remove`** - odstranění.
- **`addToBackStack`** - uloží transakci, aby ji šlo vrátit tlačítkem Zpět.
- **`commit()`** - provedení naplánuje. Nové View nemusí existovat hned v následujícím řádku kódu.

Při prvním vložení v `Activity.onCreate` kontroluju `savedInstanceState == null`. Po rotaci už fragmenty obnovuje správce; bez kontroly bych mohl přidat další kopii.

## Životní cyklus

```text
onAttach → onCreate → onCreateView → onViewCreated
→ onStart → onResume
→ onPause → onStop → onDestroyView → onDestroy → onDetach
```

- **`onAttach`** - připojení k hostiteli.
- **`onCreate`** - příprava fragmentu.
- **`onCreateView`** - vytvoření jeho UI.
- **`onViewCreated`** - UI už existuje; nastavím binding, listenery a odběr dat pro obrazovku.
- **`onDestroyView`** - zánik UI fragmentu.
- **`onDestroy` / `onDetach`** - zánik objektu a odpojení.

## Fragment a jeho View mají jinou životnost

**Objekt fragmentu může existovat i po zničení svého View.** Například zůstane na back stacku a při návratu vytvoří nové UI.

- Binding drží reference na konkrétní View.
- V `onDestroyView` ho uvolním.
- Pozorování dat pro UI navážu na **`viewLifecycleOwner`** - skončí se zánikem tohoto View.
- Jinak by aktualizace mohla měnit neexistující obrazovku nebo držet staré prvky v paměti.

```kotlin
override fun onDestroyView() {
    super.onDestroyView()
    _binding = null
}
```

## Argumenty a komunikace

- **Arguments / Bundle** - vstupní hodnoty, které lze obnovit. Detail dostane například `noteId` a podle něj načte data.
- Vlastní povinné parametry konstruktoru komplikují standardní obnovu fragmentu.
- **Sdílený ViewModel Activity** - společný stav pro více fragmentů. Musí získat stejnou instanci.
- **Fragment Result API** - jednorázový výsledek, například zvolená barva.
- Přímé reference na jiné fragmenty jsou křehké: po obnově může existovat jiná instance.

## Příklad seznam → detail → zpět

1. Activity zobrazí fragment seznamu.
2. Kliknutí předá ID položky do detailu.
3. Správce nahradí seznam detailem a uloží transakci na back stack.
4. View seznamu může zaniknout, jeho data zůstávají ve ViewModelu.
5. Zpět vrátí transakci; seznam vytvoří nové View a znovu připojí odběr dat.

Pro vnořené fragmenty slouží `childFragmentManager`. Vždy volím správného správce a před změnou UI po asynchronní práci respektuju životnost cílového View.

## Otázky k procvičení

1. Jak může fragment existovat po onDestroyView a proč v této metodě uvolňuješ binding?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Objekt fragmentu a jeho View mají oddělené životní cykly. Fragment může zůstat například na back stacku, přestože jeho UI už zaniklo. Binding odkazuje na toto konkrétní UI, proto ho v <code>onDestroyView</code> uvolním a při příštím vytvoření View připravím nový.</p>
   </details>

2. Proč při vložení počátečního fragmentu kontroluješ savedInstanceState a jak mu předáš ID položky pro obnovu?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Po změně konfigurace fragmenty obnovuje FragmentManager. Počáteční fragment proto přidávám jen při <code>savedInstanceState == null</code>, abych nevytvořil další kopii. ID položky předám přes arguments/Bundle; systém ho může obnovit a detail podle něj znovu načte data.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 5, str. 40, 43–51.

[↑ Na začátek](08%20-%20Fragmenty.md#08-ui-fragmenty-pou%C5%BEit%C3%AD-asociace-s-activity)

[← 07 - ListView Adapter a ViewHolder](07%20-%20ListView%20Adapter%20a%20ViewHolder.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [09 - SAA a Jetpack Compose →](09%20-%20SAA%20a%20Jetpack%20Compose.md)
