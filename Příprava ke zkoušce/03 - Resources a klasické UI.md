# Resources a klasické UI

[← Předchozí téma](02%20-%20Komponenty%20a%20%C5%BEivotn%C3%AD%20cyklus.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [Úvod repozitáře](../README.md) · [Další téma →](04%20-%20Fragmenty%20SAA%20a%20Compose.md)

**Okruhy 4–7** · přibližně 2 minuty

Zdroje: PDF 3, str. 58–74, PDF 4, str. 4–35, PDF 5, str. 12–41.

## Resources

Resources oddělují texty a vzhled od kódu. Jsou v `res/`: **layout** = rozvržení, **drawable** = obrázky/tvary, **mipmap** = ikony, **values** = texty/barvy/rozměry/styly, **menu**, **raw**, **xml** = další zdroje.

Kód používá `R.string.hello`, XML `@string/hello`. `R.string.hello` je ID; text získám přes `getString`. `@+id/title` vytvoří ID prvku.

**Kvalifikátory** vybírají variantu: `values-cs`, `layout-land`, `layout-sw600dp`, `drawable-hdpi`, `values-night`, `values-v26`. Výchozí zdroje poskytují fallback.

**Rozlišení** je počet pixelů, **hustota** počet pixelů na palec. Rozměry zadávám v **dp**, písmo v **sp**, které zohledňuje nastavení velikosti textu.

```text
px = dp × dpi / 160
Při 320 dpi: 48 dp = 96 px.
```

Oprava nepřesného zápisu v PDF 3, str. 64; viz [dokumentace hustot](https://developer.android.com/training/multiscreen/screendensities). Styl sdružuje atributy prvku, téma určuje společný vzhled aplikace.

## Principy UI a základní komponenty

**View** je prvek, **ViewGroup** kontejner. XML se inflací mění na strom objektů. Příklady: TextView, EditText, Button, ImageView, CheckBox, Switch a ProgressBar.

UI reaguje na listenery, například `setOnClickListener`. Změny View patří na hlavní vlákno; síť a dlouhé výpočty ho nesmějí blokovat. **View Binding** generuje typované reference k prvkům XML.

Život View: vytvoření/inflace → připojení k oknu → **measure → layout → draw** → odpojení. Nejdřív se měří velikost, pak poloha a potom kreslí. `requestLayout` žádá rozměření, `invalidate` překreslení. Hned v `onCreate` ještě může být šířka nula.

## Layouty

Layout je ViewGroup rozhodující o rozmístění dětí.

| Typ | Princip |
| --- | --- |
| LinearLayout | Řada/sloupec; weight rozděluje volné místo |
| FrameLayout | Prvky přes sebe |
| RelativeLayout | Poloha vůči rodiči/sourozencům |
| ConstraintLayout | Vazby hran prvků, plochá hierarchie |
| GridLayout / TableLayout | Mřížka/tabulka |

`wrap_content` = podle obsahu, `match_parent` = dostupný prostor rodiče. `0dp` má zvláštní význam s váhou nebo constraints. **Margin** je vnější odstup, **padding** vnitřní. `INVISIBLE` drží místo, `GONE` běžně ne.

## Seznamy a adaptéry

**Adapter** převádí data na řádky ListView. Metody: `getCount`, `getItem`, `getItemId`, `getView`.

`convertView` nabídne starý řádek k recyklaci — nemusím znovu vytvářet View. **ViewHolder** drží reference na prvky řádku — nemusím je znovu hledat. Nastavuji **všechny vlastnosti**, jinak řádek ukáže například checkbox předchozí položky.

**RecyclerView:** povinný ViewHolder, Adapter (`onCreateViewHolder`, `onBindViewHolder`, `getItemCount`) a LayoutManager. `ListAdapter` s DiffUtil počítá změny seznamu. V Compose podobný účel plní LazyColumn.

---

[← Předchozí téma](02%20-%20Komponenty%20a%20%C5%BEivotn%C3%AD%20cyklus.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [Úvod repozitáře](../README.md) · [Další téma →](04%20-%20Fragmenty%20SAA%20a%20Compose.md)
