# 07. UI, ListView, Adapter, ViewHolder

[← 06 - Layouty](06%20-%20Layouty.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [08 - Fragmenty →](08%20-%20Fragmenty.md)

**ListView** zobrazuje svislý seznam položek. Data nezná přímo: jejich počet a podobu jednotlivých řádků získává od **Adapteru**. Například ze seznamu poznámek potřebujeme pro každou položku vytvořit řádek s názvem a checkboxem.

## Obsah

- [Co dělá Adapter](07%20-%20ListView%20Adapter%20a%20ViewHolder.md#co-d%C4%9Bl%C3%A1-adapter)
- [K čemu slouží ViewHolder](07%20-%20ListView%20Adapter%20a%20ViewHolder.md#k-%C4%8Demu-slou%C5%BE%C3%AD-viewholder)
- [Souvislost s RecyclerView](07%20-%20ListView%20Adapter%20a%20ViewHolder.md#souvislost-s-recyclerview)
- [Výběr adaptéru a změna dat](07%20-%20ListView%20Adapter%20a%20ViewHolder.md#v%C3%BDb%C4%9Br-adapt%C3%A9ru-a-zm%C4%9Bna-dat)
- [Co přesně se šetří při recyklaci](07%20-%20ListView%20Adapter%20a%20ViewHolder.md#co-p%C5%99esn%C4%9B-se-%C5%A1et%C5%99%C3%AD-p%C5%99i-recyklaci)
- [Otázky k procvičení](07%20-%20ListView%20Adapter%20a%20ViewHolder.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](07%20-%20ListView%20Adapter%20a%20ViewHolder.md#zdroje)

## Co dělá Adapter

Adapter propojuje datový model s UI. U klasického `BaseAdapter` jsou důležité metody `getCount()` pro počet položek, `getItem(position)` pro data, `getItemId(position)` pro identifikátor a `getView(position, convertView, parent)` pro podobu řádku.

ListView nevytváří nutně samostatné View pro každý z tisíce záznamů. Zobrazené řádky **recykluje**: když řádek odjede z obrazovky, jeho View může použít pro jinou položku. Parametr `convertView` nabízí takový už existující řádek. Při `null` se layout musí nově nafouknout.

## K čemu slouží ViewHolder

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

## Souvislost s RecyclerView

`RecyclerView` používá ViewHolder přímo jako součást návrhu. Adapter implementuje `onCreateViewHolder`, `onBindViewHolder` a `getItemCount`; **LayoutManager** určuje rozmístění. `ListAdapter` s `DiffUtil` pomáhá aktualizovat jen změněné položky. Princip zůstává stejný: vytvoření řádku oddělit od jeho opakovaného naplňování daty.

## Výběr adaptéru a změna dat

Pro jednoduchý seznam řetězců stačí **ArrayAdapter** s hotovým řádkem obsahujícím TextView. Pro složitější kontakt s fotkou a telefonem se hodí vlastní layout a adaptér. Stejnou myšlenku připojení dat používají také GridView a Spinner; adaptér tedy není výhradně součást ListView.

Při změně dat musí adaptér dostat informaci, že je potřeba řádky znovu naplnit, například přes `notifyDataSetChanged`. Samotná změna běžného seznamu v paměti nezaručuje aktualizaci UI. **Pozice není identita položky**: po vložení nebo seřazení může být na stejné pozici jiný záznam, proto se pro otevření detailu hodí stabilní ID.

U RecyclerView rozlišuje DiffUtil **stejnou položku** podle ID a **stejný obsah** podle jejích vlastností. Do `submitList` předáváme nový seznam odpovídající novému stavu. Recyklace šetří vytváření řádků, ale neznamená, že můžeme přeskočit jejich správné naplnění nebo na UI vlákně synchronně načítat fotografie.

## Co přesně se šetří při recyklaci

U seznamu tisíce kontaktů stále existuje datový seznam s tisícem položek. Optimalizace spočívá v tom, že nevytváříme tisíc samostatných stromů View. ListView požaduje řádky podle potřeby a adaptér znovu naplňuje několik použitelných instancí. **Recyklace tedy nesnižuje počet záznamů, ale počet drahých UI objektů.**

Samotný ViewHolder řeší jinou část nákladů: uchová odkazy na vnitřní prvky už vytvořeného řádku. `convertView` šetří inflaci, holder opakované hledání prvků. Bez jednoho z těchto mechanismů může seznam fungovat správně, ale zbytečně dělat práci při každém scrollování.

Pokud existují různé řádky, například záhlaví a kontakt, adaptér musí rozlišovat jejich **view type**, aby nepoužil nekompatibilní layout. Obsluha kliknutí má pracovat s aktuální položkou nebo stabilním ID. Po změně dat už dříve zachycená pozice nemusí označovat stejný kontakt. U RecyclerView proto při čtení aktuální pozice počítáme také s možností `NO_POSITION`.

## Otázky k procvičení

Proč po scrollování může checkbox ukazovat stav jiné položky a jak tomu zabráníš?

## Zdroje

Hlavní zdroj: PDF 5, str. 12–35.

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](07%20-%20ListView%20Adapter%20a%20ViewHolder.md#07-ui-listview-adapter-viewholder)

[← 06 - Layouty](06%20-%20Layouty.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [08 - Fragmenty →](08%20-%20Fragmenty.md)
