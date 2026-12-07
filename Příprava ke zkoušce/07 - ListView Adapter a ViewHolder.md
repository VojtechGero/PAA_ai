# 07. UI, ListView, Adapter, ViewHolder

[← 06 - Layouty](06%20-%20Layouty.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [08 - Fragmenty →](08%20-%20Fragmenty.md)

## Obsah

- [ListView](07%20-%20ListView%20Adapter%20a%20ViewHolder.md#listview)
- [Adapter](07%20-%20ListView%20Adapter%20a%20ViewHolder.md#adapter)
- [Recyklace a convertView](07%20-%20ListView%20Adapter%20a%20ViewHolder.md#recyklace-a-convertview)
- [ViewHolder](07%20-%20ListView%20Adapter%20a%20ViewHolder.md#viewholder)
- [Stav recyklovaného řádku](07%20-%20ListView%20Adapter%20a%20ViewHolder.md#stav-recyklovan%C3%A9ho-%C5%99%C3%A1dku)
- [Změna dat a identita](07%20-%20ListView%20Adapter%20a%20ViewHolder.md#zm%C4%9Bna-dat-a-identita)
- [RecyclerView](07%20-%20ListView%20Adapter%20a%20ViewHolder.md#recyclerview)
- [Otázky k procvičení](07%20-%20ListView%20Adapter%20a%20ViewHolder.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](07%20-%20ListView%20Adapter%20a%20ViewHolder.md#zdroje)

## ListView

**Svislý seznam řádků.** Například kontakty, poznámky, úkoly. Data a podobu řádků mu dodává Adapter.

```text
Data → Adapter → řádky v ListView
```

ListView nemusí vytvořit View pro všechny záznamy. Vytváří je podle potřeby a při scrollování je znovu používá.

## Adapter

**Propojuje data s UI.** Říká, kolik je položek a jak má každá vypadat.

Důležité metody BaseAdapteru:

- **`getCount()`** - počet položek.
- **`getItem(position)`** - data položky na dané pozici.
- **`getItemId(position)`** - ID položky.
- **`getView(position, convertView, parent)`** - vytvoří nebo upraví View řádku.

**ArrayAdapter** stačí pro jednoduché řetězce. Složitější řádek, například kontakt s fotkou a telefonem, potřebuje vlastní layout a adaptér. Adaptéry používají také GridView a Spinner.

## Recyklace a convertView

**Recyklace = znovupoužití už vytvořeného řádku pro jinou položku.** Řádek, který odjel mimo obrazovku, lze naplnit novými daty.

- `convertView == null` - není vhodný starý řádek, provedu inflaci.
- `convertView != null` - použiju existující řádek.
- V obou případech nastavím data aktuální položky.

U tisíce kontaktů stále existuje tisíc datových záznamů. Šetří se počet stromů View a jejich vytváření, nikoli počet kontaktů.

## ViewHolder

**Objekt s referencemi na prvky uvnitř řádku.** Například TextView pro jméno a CheckBox pro stav.

Bez holderu bych při každém naplnění hledal prvky znovu přes `findViewById`. Holder je najde jednou a pak je znovu používá.

```text
getView:
  pokud není convertView:
    nafoukni layout řádku
    najdi jeho prvky a vytvoř holder
    ulož holder do tagu řádku
  jinak:
    vezmi holder z tagu
  nastav všechny hodnoty aktuální položky
  vrať řádek
```

**ConvertView šetří inflaci. ViewHolder šetří hledání prvků.** Každý řeší jinou část práce.

## Stav recyklovaného řádku

Staré View může stále obsahovat text, zaškrtnutí nebo viditelnost předchozí položky. Při naplnění musím nastavit všechny tyto vlastnosti.

Příklad chyby: checkbox nastavím na `true` jen u hotových úkolů, ale u ostatních nic neudělám. Recyklovaný řádek pak může ukazovat zaškrtnutí jiného úkolu. Správně vždy přiřadím aktuální `true` nebo `false` a navážu listener na správnou položku.

Různé layouty, například nadpis a kontakt, rozliším přes **view type**, aby se nerecyklovaly navzájem.

## Změna dat a identita

- Po změně dat informuju adaptér, například přes `notifyDataSetChanged()`.
- **Pozice není ID.** Po vložení nebo seřazení může být na stejné pozici jiný záznam.
- Pro detail položky používám stabilní ID.
- Fotografie nenačítám blokujícím způsobem na hlavním vlákně.

## RecyclerView

Stejný princip s ViewHolderem přímo v API:

- **`onCreateViewHolder`** - vytvoření řádku.
- **`onBindViewHolder`** - naplnění daty.
- **`getItemCount`** - počet položek.
- **LayoutManager** - rozmístění řádků.
- **ListAdapter + DiffUtil** - porovnání starého a nového seznamu, aktualizace změněných položek.

DiffUtil rozlišuje shodnou identitu (ID) a shodný obsah. Do `submitList` předám nový seznam. Při čtení aktuální pozice počítám i s `NO_POSITION`, kdy řádek platnou pozici nemá.

## Otázky k procvičení

1. Jakou práci šetří convertView a jakou ViewHolder?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p><code>convertView</code> umožní použít už vytvořený řádek a šetří novou inflaci layoutu. ViewHolder uchovává reference na prvky uvnitř řádku, takže je nemusím znovu hledat přes <code>findViewById</code>. Při každém použití ale pořád musím přiřadit aktuální data.</p>
   </details>

2. Proč může recyklovaný řádek ukazovat zaškrtnutí jiného úkolu a jak tomu zabráníš?

   <details>
   <summary>Zobrazit odpověď</summary>
   <p>Řádek byl předtím použit pro jinou položku a může si nést její starý stav. Checkbox vždy nastavím podle aktuální položky na <code>true</code> i <code>false</code>, stejně jako text a další vlastnosti. Listener musí pracovat se správnou aktuální položkou nebo jejím stabilním ID.</p>
   </details>

## Zdroje

Hlavní zdroj: PDF 5, str. 12–35.

[↑ Na začátek](07%20-%20ListView%20Adapter%20a%20ViewHolder.md#07-ui-listview-adapter-viewholder)

[← 06 - Layouty](06%20-%20Layouty.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [08 - Fragmenty →](08%20-%20Fragmenty.md)
