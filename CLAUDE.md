# Sedmička – palubní deník

## Co to je
Osobní webová aplikace (PWA) pro řidiče kamionu: počítá denní kalorický limit, zapisuje jídlo, kroky a spálené kalorie z Garminu, spánek a vážení. Zároveň slouží jako příprava na Beskydskou sedmičku (B7) 27. 8. 2027. Vše je v češtině a používá se hlavně na iPhonu.

Karty: **Cíl** (výpočet limitu), **Váha** (trasa k cíli, vážení), **Dnes** (zápis jídla, záloha), **Přehled** (grafy, týdenní bilance), **Nákup**, **Příprava**, **Nastavení**.

## Soubory
- `index.html` – celá aplikace (HTML, CSS i JavaScript v jednom souboru).
- `manifest.webmanifest` – údaje pro instalaci na plochu.
- `sw.js` – service worker (nejdřív síť, bez signálu poslední uložená verze).
- `icon.png` – ikona aplikace.
- `index.krok1.html`, `index.zaloha.html` – staré kopie, aplikace je nepoužívá.
- `CHANGELOG.md` – historie změn.

Data se ukládají jen lokálně v prohlížeči (`localStorage`, klíč `b7calc`). Pro přenos nebo ochranu slouží Záloha na kartě Dnes.

Adresa: web běží na GitHub Pages, repozitář `bodka1333-a11y/kalkulacka-sedmicka`. Adresa bude pravděpodobně `https://bodka1333-a11y.github.io/kalkulacka-sedmicka/`. Ověř ji v GitHubu v Settings → Pages a případně ji sem opravit.

## Postup úpravy
1. Otevři Terminál ve složce projektu (`cd ~/Documents/GitHub/kalkulacka-sedmicka`) a spusť `claude`.
2. Popiš, co chceš změnit. Claude upraví soubory a vytvoří lokální commit s českým popisem.
3. Otevři GitHub Desktop, zkontroluj změny a klikni na **Push origin**.
4. Počkej asi minutu, než GitHub Pages web znovu nasadí.
5. Na iPhonu otevři aplikaci z plochy. Service worker bere novou verzi ze sítě, takže se zpravidla načte hned. Kdyby ne, zavři aplikaci úplně (přejetím nahoru) a otevři ji znovu při zapnutých datech. Až když to nepomůže, smaž ikonu a přidej ji znovu přes Safari (Sdílet → Přidat na plochu). Data v `localStorage` se mohou ztratit, tak si předtím stáhni zálohu.

## Pravidla pro Claude Code
- **Při každé úpravě kódu doplň do `CHANGELOG.md` nový záznam s datem** (nahoře, nejnovější první, česky, lidsky srozumitelně) a dej ho do stejného commitu.
- Commity piš česky.
- Po úpravě skriptu zkontroluj, že se `index.html` bez chyby načte.
- Neposílej změny na GitHub sám. Push dělá uživatel v GitHub Desktopu.
- Nerozbíjej stávající klíč uložení `b7calc` ani strukturu dat. Nová pole přidávej přes `DEF()` a `fixState()`, aby staré zálohy fungovaly.
