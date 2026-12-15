# Historie změn

Nejnovější nahoře. Při každé úpravě kódu se sem přidává nový záznam s datem.

## 2026-12-15
- **Příprava, rozvržení:** pryč je pravý sloupec kolem štítku u dnešního bodu, rozbalovací boxy mají u probíhající etapy stejnou plnou šířku jako u ostatních. Na ose zůstal jen pulzující bod a text „Dnes (DD. MM.)“ je u nadpisu etapy místo štítku „teď“.
- **Příprava, drobné opravy:** štítek „Dnes (DD. MM.)“ má pevnou šířku a vyhrazené místo vpravo, takže se nepřekrývá s textem etapy a zavírací závorka je vždy vidět. U etapy „Start v Třinci“ se datum už nezobrazuje dvakrát.
- **Karta Příprava:** živá časová osa podle dnešního data. Nahoře odpočet „Do startu zbývá X dní (Y týdne)“, každá etapa má přesné datum od–do, váhový cíl a tři rozbalovací části (V týdnu v kamionu, O víkendu, Jídlo, pití a výbava). U probíhající etapy je na svislé čáře pulzující modrý bod „Dnes (DD. MM.)“, splněná část čáry je modrá a zbytek šedý. Upozornění na tepovku do 135 a zátěžové EKG je výrazně zvýrazněné.
- **Dokumentace:** přidány `CLAUDE.md` (popis projektu a postup úprav) a `CHANGELOG.md`.
- **Úprava kategorií jídel:** na kartě Dnes tlačítko „Upravit kategorie“. Dlaždice jde přesunout do jiné kategorie, vestavěné jídlo skrýt a vlastní smazat. Skryté položky se vrací odkazem pod seznamem. Krok „Zpět“ vrací přesuny, skrytí i smazání a v modálu je volba „Výchozí (podle názvu)“.
- **Kategorie u produktů:** při přidání produktu (karta Nákup i „+ Nové jídlo“) jde vybrat kategorii. Starší vlastní položky se zařadí podle názvu.
- **Instalace na plochu (PWA):** přidán `manifest.webmanifest` a `sw.js`. Aplikace se po připojení vždy načte čerstvá a bez signálu se otevře poslední uložená verze.
- **Ochrana dat:** aplikace žádá prohlížeč o trvalé úložiště. Na kartě Dnes se ukazuje, kdy byla naposledy stažena záloha, a po 14 dnech (nebo po 5 zapsaných dnech bez zálohy) se objeví upozornění s tlačítkem „Stáhnout zálohu teď“.
- **Týdenní bilance (Po–Ne)** na kartě Přehled u období 7 dní: snědeno proti plánu, rezerva na zbývající dny, bílkoviny a bilance proti hodinkám. Řádky se na úzkém displeji čistě zalamují.
- **Karta Cíl:** přepínač pohlaví (Muž/Žena) ovlivňuje výpočet bazálního metabolismu. Podnadpis ukazuje „teď X kg → cíl Y kg“.
- **Přehled „Jak se počítá tvůj denní limit“** nahradil srovnání s videem. Ukazuje bazál, pohyb, výdej, deficit a výsledný cíl.
- Odstraněno napojení na prostředí Claude. Tlačítko „Vyfotit etiketu“ je skryté, zůstává ruční zadání.
- Podnadpis se dynamicky mění podle cílové váhy.

## 2026-12-11
- Úklid kódu, tlačítko „Nové jídlo“ a úprava uložených produktů.
- Oprava ukládání produktu, tlačítko „Upravit“ a kontrola hodnot nad 100 g.

## 2026-12-10
- Chytré řazení jídel podle používání a vyhledávání, později pevné kategorie s abecedním řazením.
- Možnost skrýt nepoužívané potraviny v Nastavení, vyhledávání v Nastavení, oprava skrývání a přepínání kolečkem.
- Vyhledávání potravin bez diakritiky.
- Zarovnání tlačítek zálohy a nastavení na mobilu i počítači.
- Čisté záhlaví a loupák zařazený mezi pečivo.

## 2026-12-09
- Spánkové kotvy a týdenní konto, sbalovací seznam, oprava délky dne.
- Import spánku z Garminu a čistá karta.
- Sjednocení kalorií na jeden teploměr.
- Návrat nahoru při klepnutí na aktivní záložku (včetně odkazů ve spodní liště) a vypnutí zoomu.
- Záloha přes schránku: kopírovat a vložit.
- První vývojové verze aplikace („krok 1“) a průběžné úpravy.

## 2026-12-08
- Založení repozitáře a první verze `index.html`.
- Ikona B7 (PNG), vynucená obnova ikony.
