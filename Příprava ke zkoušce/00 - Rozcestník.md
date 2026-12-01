# Příprava ke zkoušce NTI/PAA

[Úvod repozitáře](../README.md) · [Další téma →](01%20-%20Platforma%20a%20Kotlin.md)

Stručné poznámky podle zadání (původní lokální soubor), primárně z dodaných PDF. **Jedna tematická kapitola přibližně na dvě minuty čtení.** Cílem je pochopit princip a mít ke každému okruhu základní odpověď, ne přepisovat prezentace.

Čísla níže odpovídají pořadí všech **34 okruhů** v zadání. Checkboxy jsou pro tvoje opakování. U kapitol jsou zdroje a strany PDF; krátké ukázky vynechávají importy a okolní projekt.

> **K doplnění:** Co zbývá dodat
> **Senzory a autentizace** čekají na tvoje podklady v poznámce 10. **Widgety** jsou zpracované z oficiální dokumentace, protože v dodaných PDF nejsou vysvětlené. Drobné opravy nepřesností v prezentacích jsou označené.

## Platforma a komponenty

- [ ] 1. [Android: verze, architektura a nástroje](01%20-%20Platforma%20a%20Kotlin.md#platforma-android)
- [ ] 2. [Komponenty aplikace](02%20-%20Komponenty%20a%20%C5%BEivotn%C3%AD%20cyklus.md#z%C3%A1kladn%C3%AD-komponenty-aplikace), [manifest a oprávnění](02%20-%20Komponenty%20a%20%C5%BEivotn%C3%AD%20cyklus.md#manifest-a-opr%C3%A1vn%C4%9Bn%C3%AD)
- [ ] 3. [Activity: životní cyklus a metody](02%20-%20Komponenty%20a%20%C5%BEivotn%C3%AD%20cyklus.md#aktivita-a-jej%C3%AD-%C5%BEivotn%C3%AD-cyklus)
- [ ] 4. [Resources, modifikátory, jednotky a displeje](03%20-%20Resources%20a%20klasick%C3%A9%20UI.md#resources)

## Uživatelské rozhraní

- [ ] 5. [Principy UI, komponenty a jejich život](03%20-%20Resources%20a%20klasick%C3%A9%20UI.md#principy-ui-a-z%C3%A1kladn%C3%AD-komponenty)
- [ ] 6. [Layouty a vazba na resources](03%20-%20Resources%20a%20klasick%C3%A9%20UI.md#layouty)
- [ ] 7. [ListView, Adapter a ViewHolder](03%20-%20Resources%20a%20klasick%C3%A9%20UI.md#seznamy-a-adapt%C3%A9ry)
- [ ] 8. [Fragmenty a vztah k Activity](04%20-%20Fragmenty%20SAA%20a%20Compose.md#fragmenty)
- [ ] 9. [SAA](04%20-%20Fragmenty%20SAA%20a%20Compose.md#single-activity-application) a [Jetpack Compose](04%20-%20Fragmenty%20SAA%20a%20Compose.md#jetpack-compose)
- [ ] 10. [Intenty: typy a použití](02%20-%20Komponenty%20a%20%C5%BEivotn%C3%AD%20cyklus.md#intenty)

## Data a služby

- [ ] 11. [Přehled persistence](05%20-%20Persistence%20soubory%20SQLite%20a%20Room.md#p%C5%99ehled-persistence-a-volba-%C3%BAlo%C5%BEi%C5%A1t%C4%9B) a [SharedPreferences](05%20-%20Persistence%20soubory%20SQLite%20a%20Room.md#sharedpreferences-a-datastore)
- [ ] 12. [Soubory a typy úložišť](05%20-%20Persistence%20soubory%20SQLite%20a%20Room.md#soubory-a-typy-%C3%BAlo%C5%BEi%C5%A1%C5%A5)
- [ ] 13. [SQLite: princip, klady a zápory](05%20-%20Persistence%20soubory%20SQLite%20a%20Room.md#sqlite)
- [ ] 14. [Framework Room](05%20-%20Persistence%20soubory%20SQLite%20a%20Room.md#room)
- [ ] 15. [Content Provider, Resolver a UriMatcher](06%20-%20Content%20Provider%20slu%C5%BEby%20a%20notifikace.md#content-provider-a-content-resolver)
- [ ] 16. [Integrace provideru s datovými zdroji](06%20-%20Content%20Provider%20slu%C5%BEby%20a%20notifikace.md#integrace-provideru-s-daty-a-pozorov%C3%A1n%C3%AD-zm%C4%9Bn)
- [ ] 17. [Service: princip, život a manifest](06%20-%20Content%20Provider%20slu%C5%BEby%20a%20notifikace.md#service)
- [ ] 18. [Service: metody, návraty, flags a Activity](06%20-%20Content%20Provider%20slu%C5%BEby%20a%20notifikace.md#%C5%99%C3%ADzen%C3%AD-a-vazba-slu%C5%BEby-na-activity)
- [ ] 19. [Notifikace, PendingIntent a priority](06%20-%20Content%20Provider%20slu%C5%BEby%20a%20notifikace.md#notifikace-a-pendingintent)
- [ ] 20. [Broadcast: princip a manifest](07%20-%20Broadcast%20a%20widgety.md#broadcast-a-registrace-p%C5%99%C3%ADjemc%C5%AF)
- [ ] 21. [BroadcastReceiver: data a oprávnění](07%20-%20Broadcast%20a%20widgety.md#data-opr%C3%A1vn%C4%9Bn%C3%AD-a-%C5%BEivotnost-receiveru)

## Asynchronní zpracování

- [ ] 22. [Princip a důvody](08%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20korutiny%20a%20Flow.md#pro%C4%8D-asynchronn%C3%AD-zpracov%C3%A1n%C3%AD); preempce v následující sekci
- [ ] 23. [Korutiny versus vlákna a preempce](08%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20korutiny%20a%20Flow.md#korutiny-versus-vl%C3%A1kna)
- [ ] 24. [Blokující a neblokující operace](08%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20korutiny%20a%20Flow.md#blokov%C3%A1n%C3%AD-pozastaven%C3%AD-a-suspend)
- [ ] 25. [Scope, builder, context](08%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20korutiny%20a%20Flow.md#scope-builder-a-context) a [Flow](08%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20korutiny%20a%20Flow.md#flow-stateflow-a-sharedflow)
- [ ] 26. [Job a životní cyklus](08%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20korutiny%20a%20Flow.md#job-a-zru%C5%A1en%C3%AD); [výjimky](08%20-%20Asynchronn%C3%AD%20zpracov%C3%A1n%C3%AD%20korutiny%20a%20Flow.md#o%C5%A1et%C5%99en%C3%AD-v%C3%BDjimek)

## Síť a zbývající témata

- [ ] 27. [Formáty výměny dat](09%20-%20V%C3%BDm%C4%9Bna%20dat%20REST%20a%20Retrofit.md#form%C3%A1ty-a-serializace); [REST a další technologie](09%20-%20V%C3%BDm%C4%9Bna%20dat%20REST%20a%20Retrofit.md#http-a-rest)
- [ ] 28. [Retrofit](09%20-%20V%C3%BDm%C4%9Bna%20dat%20REST%20a%20Retrofit.md#retrofit)
- [ ] 29. [Senzory](10%20-%20Senzory%20a%20autentizace%20-%20k%20dopln%C4%9Bn%C3%AD.md#senzory) — čeká na podklady
- [ ] 30. [Widgety: co jsou a jejich typy](07%20-%20Broadcast%20a%20widgety.md#widgety-na-domovsk%C3%A9-obrazovce)
- [ ] 31. [Widgety: kroky implementace](07%20-%20Broadcast%20a%20widgety.md#implementace-widgetu)
- [ ] 32. [Autentizace a AccountManager](10%20-%20Senzory%20a%20autentizace%20-%20k%20dopln%C4%9Bn%C3%AD.md#autentizace-a-%C3%BA%C4%8Dty) — čeká na podklady
- [ ] 33. [Autentizace s externími systémy](10%20-%20Senzory%20a%20autentizace%20-%20k%20dopln%C4%9Bn%C3%AD.md#extern%C3%AD-slu%C5%BEby) — čeká na podklady
- [ ] 34. [Biometrické ověření](10%20-%20Senzory%20a%20autentizace%20-%20k%20dopln%C4%9Bn%C3%AD.md#biometrick%C3%A9-ov%C4%9B%C5%99en%C3%AD) — čeká na podklady

## Jak poznat, že tomu rozumím

Zkus vlastními slovy říct **co to je → k čemu to je → jednoduchý příklad → na co pozor**. Když se zasekneš, rozklikni příslušnou stranu PDF.

Odkazy mezi tématy fungují přímo na GitHubu. Pro Obsidian otevři jako vault kořen repozitáře. Zdrojové PDF a původní zadání zůstávají lokálními podklady; v repozitáři nejsou zveřejněné.

---

[Úvod repozitáře](../README.md) · [Další téma →](01%20-%20Platforma%20a%20Kotlin.md)
