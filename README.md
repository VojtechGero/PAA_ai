# Příprava ke zkoušce NTI/PAA

**34 otázek, každá ve vlastní jasně označené sekci.** Soubory obsahují vždy tři otázky v pořadí zadání; poslední obsahuje otázku 34.

**[Otevřít seznam všech otázek a přímé odkazy na výklad](P%C5%99%C3%ADprava%20ke%20zkou%C5%A1ce/00%20-%20Rozcestn%C3%ADk.md)**

Vyhledej název nebo číslo otázky v rozcestníku a klikni přímo na její sekci. V každém souboru je nahoře obsah s odkazy na jednotlivé otázky a nahoře i dole navigace na sousední soubory. Každý výklad stojí samostatně, obsahuje rozšířené vysvětlení a praktické souvislosti a končí kontrolní otázkou.

| Otázky v souboru | Přesné otázky v pořadí zadání |
| --- | --- |
| [1–3](P%C5%99%C3%ADprava%20ke%20zkou%C5%A1ce/01-03%20-%20Android%2C%20komponenty%2C%20Activity.md) | 1. Platforma Android, verze, architektura, nástroje pro vývoj<br>2. Základní komponenty aplikace, manifest, oprávnění<br>3. Aktivita, životní cyklus, důležité metody k překrytí |
| [4–6](P%C5%99%C3%ADprava%20ke%20zkou%C5%A1ce/04-06%20-%20Resources%2C%20UI%2C%20layouty.md) | 4. Android resources, modifikátory, jednotky a displeje<br>5. UI, principy vývoje, základní komponenty a jejich životní cyklus<br>6. UI layouty, vazba na resources, typy layoutů |
| [7–9](P%C5%99%C3%ADprava%20ke%20zkou%C5%A1ce/07-09%20-%20ListView%2C%20fragmenty%2C%20SAA%20a%20Compose.md) | 7. UI, ListView, Adapter, ViewHolder<br>8. UI fragmenty, použití, asociace s Activity<br>9. UI, SAA, Jetpack Compose |
| [10–12](P%C5%99%C3%ADprava%20ke%20zkou%C5%A1ce/10-12%20-%20Intenty%2C%20preferences%2C%20soubory.md) | 10. Intenty, typy, použití s komponentami aplikace<br>11. Persistentní ukládání dat, obecný přehled, SharedPreferences<br>12. Persistentní ukládání dat, práce se soubory, typy úložišť |
| [13–15](P%C5%99%C3%ADprava%20ke%20zkou%C5%A1ce/13-15%20-%20SQLite%2C%20Room%2C%20UriMatcher.md) | 13. Persistentní ukládání dat, SQLite, klady a zápory<br>14. Persistentní ukládání dat, framework Room<br>15. Content Provider / Resolver, UriMatcher |
| [16–18](P%C5%99%C3%ADprava%20ke%20zkou%C5%A1ce/16-18%20-%20Integrace%20provideru%2C%20Service.md) | 16. Content Provider / Resolver, integrace s datovými zdroji<br>17. Service, rozdíl oproti ostatním komponentám, životní cyklus, manifest<br>18. Service, metody, spouštění, návratové hodnoty, flags, vazba na Activity |
| [19–21](P%C5%99%C3%ADprava%20ke%20zkou%C5%A1ce/19-21%20-%20Notifikace%2C%20Broadcast%2C%20BroadcastReceiver.md) | 19. Notifikace, vytvoření, PendingIntent, priority<br>20. Broadcast, vazba na manifest, princip činnosti<br>21. BroadcastReceiver, předávání a zachycení dat, oprávnění |
| [22–24](P%C5%99%C3%ADprava%20ke%20zkou%C5%A1ce/22-24%20-%20Asynchronnost%2C%20korutiny%2C%20blokov%C3%A1n%C3%AD.md) | 22. Asynchronní zpracování, princip, důvody, preempce<br>23. Asynchronní zpracování, korutiny, srovnání s vlákny<br>24. Asynchronní zpracování, blokující a neblokující operace |
| [25–27](P%C5%99%C3%ADprava%20ke%20zkou%C5%A1ce/25-27%20-%20Scope%20a%20Flow%2C%20Job%2C%20REST.md) | 25. Asynchronní zpracování, scope, builder, context, Flow<br>26. Asynchronní zpracování, Job, životní cyklus, ošetření výjimek<br>27. Výměna dat, doporučené formáty, REST a další technologie |
| [28–30](P%C5%99%C3%ADprava%20ke%20zkou%C5%A1ce/28-30%20-%20Retrofit%2C%20senzory%2C%20widgety.md) | 28. Výměna dat, Retrofit<br>29. Senzory, rozdělení, základní operace<br>30. Widgety, význam, základní rozdělení |
| [31–33](P%C5%99%C3%ADprava%20ke%20zkou%C5%A1ce/31-33%20-%20Implementace%20widgetu%2C%20AccountManager%2C%20extern%C3%AD%20p%C5%99ihl%C3%A1%C5%A1en%C3%AD.md) | 31. Widgety, kroky potřebné pro implementaci<br>32. Autentizace, základní pojmy, AccountManager<br>33. Autentizace, spolupráce s externími systémy |
| [34](P%C5%99%C3%ADprava%20ke%20zkou%C5%A1ce/34%20-%20Biometrick%C3%A9%20ov%C4%9B%C5%99en%C3%AD.md) | 34. Autentizace, biometrické ověření, varianty a implementace |

## Podklady

Základem jsou dodané PDF prezentace. U jednotlivých otázek jsou uvedené konkrétní fyzické strany PDF, číslované od 1. Dokumentace slouží k upřesnění pravidel a k doplnění toho, co podklady nerozvádějí: zejména app widgetů, senzorových API, AccountManageru, externího přihlášení a biometrie. U těchto částí je doplňující původ označený. Originální prezentace ani jejich textové přepisy nejsou součástí tohoto repozitáře.

- PDF 1: android_architektura_prednaska
- PDF 2: Kotlin, podpůrný materiál k jazyku
- PDF 3: komponenty-manifest-resource
- PDF 4: principy UI layouty
- PDF 5: UI-komponenty-Compose
- PDF 6: persistence
- PDF 7: content-provider-service-notifikace
- PDF 8: asynchronni-zpracovani-a-korutiny
- PDF 9: broadcast
- PDF 10: vymena-dat-REST-Retrofit

Textové přepisy všech 10 PDF jsou ponechané lokálně ve složce `Přepisy PDF` vedle originálních prezentací. Zachovávají hranice stran pro dohledání pasáží; textová extrakce nenahrazuje schémata a obrázky v PDF.

## Obsidian a GitHub

Repozitář lze otevřít jako Obsidian vault. Navigace používá relativní Markdown odkazy a odkazy na nadpisy. Lokální kopie poznámek vedle původních prezentací používá Obsidian wiki odkazy. Členění i text jednotlivých odpovědí jsou v obou kopiích stejné.
