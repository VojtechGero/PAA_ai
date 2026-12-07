# 08. UI fragmenty, použití, asociace s Activity

[← 07 - ListView Adapter a ViewHolder](07%20-%20ListView%20Adapter%20a%20ViewHolder.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [09 - SAA a Jetpack Compose →](09%20-%20SAA%20a%20Jetpack%20Compose.md)

**Fragment** je znovupoužitelná část UI a jeho chování, hostovaná v Activity. Umožňuje skládat obrazovku z částí a používat různé kombinace na telefonu a tabletu. Například seznam a detail jsou na telefonu dvě postupné obrazovky, na větším displeji mohou být vedle sebe.

## Obsah

- [Vztah k Activity a správa fragmentů](08%20-%20Fragmenty.md#vztah-k-activity-a-spr%C3%A1va-fragment%C5%AF)
- [Dva životní cykly](08%20-%20Fragmenty.md#dva-%C5%BEivotn%C3%AD-cykly)
- [Obnova a transakce v praxi](08%20-%20Fragmenty.md#obnova-a-transakce-v-praxi)
- [Jeden scénář se seznamem a detailem](08%20-%20Fragmenty.md#jeden-sc%C3%A9n%C3%A1%C5%99-se-seznamem-a-detailem)
- [Otázky k procvičení](08%20-%20Fragmenty.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](08%20-%20Fragmenty.md#zdroje)

## Vztah k Activity a správa fragmentů

Fragment není samostatná systémová komponenta jako Activity a neotevírá se přímo přes `startActivity`. Hostitelská Activity poskytuje prostředí a kontejner, například `FragmentContainerView`. **FragmentManager** řídí transakce `add`, `replace` a `remove`. `addToBackStack` umožní transakci později vrátit tlačítkem Zpět.

Parametry se předávají přes **arguments / Bundle**, aby je systém uměl obnovit. Konstruktor s vlastními povinnými argumenty by standardní obnovu komplikoval. Sdílený stav lze řešit ViewModelem hostitelské Activity, jednorázový výsledek přes Fragment Result API.

## Dva životní cykly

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

## Obnova a transakce v praxi

Při dynamickém vložení počátečního fragmentu v `Activity.onCreate` se často kontroluje **`savedInstanceState == null`**. Po rotaci totiž původní fragment obnovuje FragmentManager. Bez této podmínky bychom k obnovenému fragmentu přidali další a překryli je.

Back stack fragmentů uchovává **transakce**, které lze obrátit. `replace` s `addToBackStack` například nahradí seznam detailem a návrat transakci vrátí. `commit()` provedení naplánuje, takže bezprostředně po jeho zavolání nemusí být nové View připravené. Nastavování UI proto patří do odpovídajícího callbacku fragmentu, zejména `onViewCreated`.

Při komunikaci je důležité zvolit správného vlastníka. Dva fragmenty se sdíleným ViewModelem Activity musí získat **stejnou instanci**, nikoli každý svůj vlastní ViewModel. Jednorázový výsledek výběru barvy zase nevyžaduje trvale sdílený objekt. Přímé držení reference na jiný fragment vytváří vazbu na konkrétní instanci, která po obnově už nemusí existovat.

## Jeden scénář se seznamem a detailem

Activity nejprve vloží fragment seznamu. Po kliknutí na položku nahradí obsah detailem a transakci uloží na back stack. Fragment seznamu může zůstat zachovaný, jeho původní View však zanikne. Při návratu se vytvoří nový strom a znovu se nastaví listenery i pozorování dat. Data seznamu mohou mezitím zůstat v příslušném ViewModelu.

Proto mají být **argumenty vstupem do fragmentu**, ne jediným uloženým výpočtem v jeho View. Detail dostane například `noteId` a podle něj načte aktuální data. Předání ID je menší a odolnější než předávání reference na objekt patřící jiné obrazovce. Při obnově procesu může systém fragment znovu sestavit právě z uložených argumentů.

FragmentManager může být správce hostitelské Activity, nadřazeného fragmentu nebo vnořených fragmentů. Je důležité použít správnou úroveň: vnořený obsah může mít vlastní `childFragmentManager`, zatímco přechod mezi hlavními destinacemi řeší jejich společný správce či NavController. Vždy také platí, že callback doběhlý asynchronně musí respektovat, zda jeho cílové View ještě existuje.

## Otázky k procvičení

Jak může fragment stále existovat, když už neexistuje jeho View?

## Zdroje

Hlavní zdroj: PDF 5, str. 40, 43–51.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](08%20-%20Fragmenty.md#08-ui-fragmenty-pou%C5%BEit%C3%AD-asociace-s-activity)

[← 07 - ListView Adapter a ViewHolder](07%20-%20ListView%20Adapter%20a%20ViewHolder.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [09 - SAA a Jetpack Compose →](09%20-%20SAA%20a%20Jetpack%20Compose.md)
