# Platforma a Kotlin

[Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [Úvod repozitáře](../README.md) · [Další téma →](02%20-%20Komponenty%20a%20%C5%BEivotn%C3%AD%20cyklus.md)

**Okruh 1** · přibližně 2 minuty

Zdroj: PDF 1, str. 5–34, podpůrně PDF 2.

## Platforma Android

Android je operační systém založený na Linuxu. **AOSP** je jeho otevřený základ; služby Google a Obchod Play jsou samostatná část. Různí výrobci a verze způsobují **fragmentaci** — aplikaci musíme přizpůsobit různým zařízením.

### Verze a kompatibilita

**API level** je číslo sady funkcí systému, například Android 13 = API 33, Android 14 = 34, Android 15 = 35.

| Nastavení | Jednoduše |
| --- | --- |
| `minSdk` | Nejstarší systém, na který aplikaci pustím |
| `compileSdk` | API, proti kterému aplikaci překládám |
| `targetSdk` | Verze chování systému, pro kterou je aplikace připravená |

Vyšší `compileSdk` nezajistí, že nová funkce bude existovat na starém telefonu. `targetSdk` není maximální povolená verze Androidu.

### Architektura odspodu

1. **Linux Kernel:** ovladače, paměť, procesy a zabezpečení.
2. **HAL:** společné rozhraní k různému hardwaru, třeba kamerám.
3. **Nativní knihovny + ART:** například SQLite a prostředí pro běh aplikací.
4. **Application Framework:** API pro aktivity, notifikace, resources atd.
5. **Aplikace:** používají služby nižších vrstev.

**ART** nahradil Dalvik. **Zygote** je předem připravený proces, ze kterého rychle vznikají procesy aplikací. Aplikace má běžně vlastní UID a **sandbox**, takže nemůže libovolně číst data ostatních.

### Nástroje pro vývoj

- **Android Studio:** editor, debugger, Logcat a profilery.
- **SDK:** API a vývojové nástroje. **AVD:** virtuální zařízení pro emulátor.
- **Gradle:** stáhne závislosti a řídí sestavení.
- **ADB:** komunikace s telefonem; instalace APK, logy, shell.
- **APK:** instalační balíček. **AAB:** distribuční balíček pro generování vhodných APK.

`versionCode` je interní číslo vydání, `versionName` název pro uživatele. Mobilní vývoj musí počítat s baterií, nestabilní sítí a ukončením procesu systémem.

### Kotlin v příkladech

`val` nelze znovu přiřadit, `var` lze. `String?` připouští null, `?.` je bezpečný přístup a `?:` výchozí hodnota. `data class` je nosič dat, `override` přepisuje metodu. `suspend` dovoluje pozastavení; **samo nepřesouvá práci na pozadí**.

---

[Rozcestník](00%20-%20Rozcestn%C3%ADk.md) · [Úvod repozitáře](../README.md) · [Další téma →](02%20-%20Komponenty%20a%20%C5%BEivotn%C3%AD%20cyklus.md)
