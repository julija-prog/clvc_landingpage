# Vstupní stránky pro školení ICT Pro

Účel: vstupní stránky pro marketingové kampaně, které zvou potenciální zákazníky na konkrétní školení ze skoleni-ict.cz. Uživatel zadá URL kurzu, výstupem je **jedno samostatné HTML** (CSS i JS uvnitř). Komunikuj česky.

Vzor je `index.html` (kurz CLVC), uživatel ho schválil. Pro další kurz z něj vyjdi a nepřepisuj ho: ulož nový soubor pojmenovaný podle kódu kurzu (např. `clprg1.html`).

## Obsah z podkladové stránky

- Fakta (termíny, ceny, osnova, kontakt, odkazy na objednávku) ber jen ze stránky kurzu, nic nedomýšlej.
- Pořadí sekcí: hlavička s logem a tlačítkem, úvod s výzvou, základní údaje (délka, místo, cena, certifikát), přínosy, pro koho, program, co je v ceně, termíny a cena, kontaktní osoba, patička.
- Cenu uváděj bez DPH i s DPH.
- Na stránce vždy ponech sbalenou sekci „Obchodní podmínky“ z `index.html` (před patičkou), text neupravuj.
- Ilustrační ukázky viditelně označ. Reference účastníků nepřebírej bez souhlasu uživatele.

## Vzhled

Barvy a písma musí odpovídat skoleni-ict.cz.

- Barvy: text `#381a0c`, tlačítka `#fab90f` (hover `#ecac00`), odkazy `#856100`, pozadí `#f4f3f2`, světle žluté sekce `#fff7dc`, tmavé sekce `#563b2c`, bílá hlavička.
- Písma: text Arial. Nadpisy `vag-black` (velkými písmeny), doplňkové texty `vag-light`, náhrada Nunito z Google Fonts.
- Tlačítka a rámečky hranaté.
- Logo: `https://www.ictpro.cz/css/design/ictpro-logotype.svg`

## Funkce pro kampaně

- Parametry `utm_*`, `gclid`, `fbclid` přenášet do odkazů na web školení (třída `order`).
- Proběhlé termíny skrývat (`data-end`).
- Stránka musí fungovat na mobilu i desktopu.

## Na co uživatele upozornit

- Termíny a ceny jsou opsané k datu vytvoření a samy se neaktualizují.
- VAG Rounded se z cizí domény nenačte (server neposílá CORS hlavičku).
- Náhled lokálního souboru nemusí mít přístup k síti, takže logo a webová písma zkontrolovat v běžném prohlížeči.
- Analytika a cookie lišta na stránce nejsou.
