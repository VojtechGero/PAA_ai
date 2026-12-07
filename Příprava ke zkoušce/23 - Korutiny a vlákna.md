# 23. Asynchronní zpracování, korutiny, srovnání s vlákny

[← 22 - Asynchronní zpracování a preempce](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [24 - Blokující a neblokující operace →](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md)

**Vlákno** je prostředek vykonávání kódu plánovaný operačním systémem. **Korutina** je pozastavitelný výpočet, který běží na vlákně, ale při čekání ho může uvolnit pro jinou práci. Mnoho korutin tak může využívat menší počet vláken.

## Obsah

- [Srovnání](23%20-%20Korutiny%20a%20vl%C3%A1kna.md#srovn%C3%A1n%C3%AD)
- [Jak vypadá sekvenční asynchronní kód](23%20-%20Korutiny%20a%20vl%C3%A1kna.md#jak-vypad%C3%A1-sekven%C4%8Dn%C3%AD-asynchronn%C3%AD-k%C3%B3d)
- [Vlastnictví a sdílená data](23%20-%20Korutiny%20a%20vl%C3%A1kna.md#vlastnictv%C3%AD-a-sd%C3%ADlen%C3%A1-data)
- [Co si korutina pamatuje při pozastavení](23%20-%20Korutiny%20a%20vl%C3%A1kna.md#co-si-korutina-pamatuje-p%C5%99i-pozastaven%C3%AD)
- [Současné čekání není současný výpočet](23%20-%20Korutiny%20a%20vl%C3%A1kna.md#sou%C4%8Dasn%C3%A9-%C4%8Dek%C3%A1n%C3%AD-nen%C3%AD-sou%C4%8Dasn%C3%BD-v%C3%BDpo%C4%8Det)
- [Otázky k procvičení](23%20-%20Korutiny%20a%20vl%C3%A1kna.md#ot%C3%A1zky-k-procvi%C4%8Den%C3%AD)
- [Zdroje](23%20-%20Korutiny%20a%20vl%C3%A1kna.md#zdroje)

## Srovnání

| Vlastnost | Vlákno | Korutina |
| --- | --- | --- |
| Kdo řídí vykonávání | Plánovač OS. | Knihovna korutin ve spolupráci s dispatchery a vlákny. |
| Čekání | Blokující operace obsadí vlákno. | Pozastavující operace může vlákno uvolnit. |
| Náklady na mnoho úloh | Samostatná vlákna bývají nákladnější. | Pozastavené korutiny jsou lehčí. |
| Zrušení | Záleží na API a reakci na přerušení. | Standardně kooperativní přes Job a body kontroly. |

Korutina není proces ani automaticky nové vlákno. Na vícevláknovém dispatcheru může po pozastavení pokračovat na jiném vlákně, zatímco `Dispatchers.Main` ji vrací do UI kontextu.

## Jak vypadá sekvenční asynchronní kód

```kotlin
viewModelScope.launch {
    val note = api.getNote(7)  // suspend síťové API
    val title = withContext(Dispatchers.Default) {
        expensiveFormat(note)
    }
    state.value = title
}
```

Kód se čte shora dolů, ale během pozastavení může hlavní vlákno obsluhovat UI. Přesný způsob vykonání určuje implementace API a dispatcher. Blokující knihovní funkce se nezmění na neblokující jen tím, že ji zavoláme uvnitř `launch`.

## Vlastnictví a sdílená data

Korutiny se mají spouštět ve scope odpovídajícím životnosti práce. Zrušení vlastníka může zrušit i jeho podúlohy. Dlouhá výpočetní smyčka musí sama kontrolovat zrušení, například `ensureActive()`.

Korutiny automaticky neřeší souběžné přístupy ke sdíleným proměnným. Dvě korutiny měnící stejnou hodnotu mohou potřebovat `Mutex`, atomickou operaci nebo řízení přístupu jedním vlastníkem stavu.

## Co si korutina pamatuje při pozastavení

Kompilátor může suspend kód převést na **stavový automat**. Uloží potřebné lokální hodnoty a místo, na kterém má výpočet pokračovat. Objekt **Continuation** představuje pokračování; po dokončení čekané operace se korutina obnoví a pokračuje dalším krokem. Není potřeba držet jedno celé zablokované vlákno pro každé čekání.

Sekvenční zápis přesto zůstává sekvenční: `val user = loadUser(); val posts = loadPosts(user.id)` nejprve získá uživatele a až potom načte jeho příspěvky. To je správně, pokud druhá operace závisí na první. **Suspend neznamená automaticky souběh** jednotlivých řádků.

Pro nezávislé operace lze spustit dvě `async` před prvním `await` a výsledky potom spojit. Když ale za každým `async` okamžitě zavoláme `await`, často si souběh zbytečně zrušíme. Přínos korutin tedy spočívá i v řízení závislostí úloh, nikoli jen v menší režii oproti vláknům.

## Současné čekání není současný výpočet

Dvě korutiny s `delay(1000)` mohou na jednom vlákně čekat souběžně a dokončit se přibližně po jedné sekundě. To neznamená, že stejné vlákno ve stejném okamžiku provádí dva výpočty. Pozastavené korutiny jen nepožadují vykonávání. Pro skutečně paralelní CPU práci potřebujeme vhodný vícevláknový dispatcher a dostupná jádra.

```kotlin
coroutineScope {
    val profile = async { repository.loadProfile() }
    val catalog = async { repository.loadCatalog() }
    show(profile.await(), catalog.await())
}
```

Ukázka předpokládá main-safe suspend metody a prostředí, ve kterém `show` smí měnit UI. Obě úlohy vzniknou před čekáním na první výsledek. Pokud jedna selže v běžném `coroutineScope`, může být zrušena i druhá; souběh tedy zahrnuje společná pravidla dokončení a chyby.

Korutina současně není „kód bez paměti“. Její lokální hodnoty a pokračování někde existují, a pokud drží referenci na velký objekt nebo staré UI, může ho udržovat v paměti. Nízká režie oproti vláknu neodstraňuje odpovědnost za životnost dat.

## Otázky k procvičení

Proč tisíc čekajících korutin nemusí vyžadovat tisíc vláken?

## Zdroje

Hlavní zdroj: PDF 8, str. 17–27, 43. Doplňující upřesnění: [základy korutin](https://kotlinlang.org/docs/coroutines-basics.html).

Čísla stran označují fyzické strany PDF od 1. Ukázky vynechávají importy, závislosti a části okolního projektu.

[↑ Na začátek](23%20-%20Korutiny%20a%20vl%C3%A1kna.md#23-asynchronn%C3%AD-zpracov%C3%A1n%C3%AD-korutiny-srovn%C3%A1n%C3%AD-s-vl%C3%A1kny)

[← 22 - Asynchronní zpracování a preempce](22%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20a%20preempce.md) · [Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [24 - Blokující a neblokující operace →](24%20-%20Blokuj%C3%ADc%C3%AD%20a%20neblokuj%C3%ADc%C3%AD%20operace.md)
