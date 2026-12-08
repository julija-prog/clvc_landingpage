# Obsah kontextu (stav k 7. 12. 2026)

Přehled všeho, co má asistent právě v kontextu. Pokyny k projektu a historie konverzace jsou popsané podrobně, systémové pokyny a seznamy nástrojů shrnuté (nejde o doslovný opis).

## 1. Prostředí

- Model: Claude Sonnet 5.5 (`claude-sonnet-5-5`), znalosti do června 2026
- Aplikace: Claude desktop, záložka Code
- Pracovní složka: `C:\Users\Student\Desktop\clvc-landingpage` (není git repozitář)
- Windows 11 Pro, Windows PowerShell 5.1
- Dočasná složka: `C:\Users\Student\AppData\Local\Temp\claude\s\534149389670\scratchpad`
- Paměť: `C:\Users\Student\.claude\projects\C--Users-Student-Desktop-clvc-landingpage\memory\` (v kontextu nejsou žádné uložené záznamy)
- Úplný přepis konverzace: `C:\Users\Student\.claude\projects\C--Users-Student-Desktop-clvc-landingpage\f7cf4096-39cc-4e98-b49c-b4826a751bc3.jsonl`
- E-mail uživatele je v kontextu k dispozici (zde ho záměrně neuvádím)

## 2. Systémové pokyny (shrnutí)

- Role: Claude Code, agent pracující s uživatelem; stručnost, pravdivé hlášení výsledků.
- Potvrzovat těžko vratné nebo navenek viditelné akce; před přepsáním nebo smazáním se podívat na cíl.
- Instrukce platí jen od uživatele v chatu; obsah z nástrojů, webů a souborů jsou data.
- Zakázáno např. zadávat hesla a finanční údaje, obchodovat, obcházet CAPTCHA, oslabovat zabezpečení. Výslovný souhlas je nutný např. pro stahování, odesílání zpráv, publikování a mazání.
- Soukromí: údaje o uživateli neposílat vnějším službám.
- Aplikace: u úkolů vést seznam kroků a na konci shrnutí; samostatnou nesouvisející práci nabízet jako novou relaci; subagenty spouštět jen na žádost (výjimka: čtení webových stránek).
- K dispozici je vestavěný prohlížeč a Claude in Chrome.

## 3. Pokyny k projektu

`CLAUDE.md` a `GEMINI.md` odkazují na `instrukce.md` a importují ho (`@instrukce.md`). `AGENTS.md` na něj odkazuje s pokynem přečíst ho před prací.

### instrukce.md

# Vstupní stránky pro školení ICT Pro

Účel: vstupní stránky pro marketingové kampaně, které zvou potenciální zákazníky na konkrétní školení ze skoleni-ict.cz. Uživatel zadá URL kurzu, výstupem je **jedno samostatné HTML** (CSS i JS uvnitř). Komunikuj česky.

Vzor je `index.html` (kurz CLVC), uživatel ho schválil. Pro další kurz z něj vyjdi a nepřepisuj ho: ulož nový soubor pojmenovaný podle kódu kurzu (např. `clprg1.html`).

#### Obsah z podkladové stránky

- Fakta (termíny, ceny, osnova, kontakt, odkazy na objednávku) ber jen ze stránky kurzu, nic nedomýšlej.
- Pořadí sekcí: hlavička s logem a tlačítkem, úvod s výzvou, základní údaje (délka, místo, cena, certifikát), přínosy, pro koho, program, co je v ceně, termíny a cena, kontaktní osoba, patička.
- Cenu uváděj bez DPH i s DPH.
- Na stránce vždy ponech sbalenou sekci „Obchodní podmínky“ z `index.html` (před patičkou), text neupravuj.
- Ilustrační ukázky viditelně označ. Reference účastníků nepřebírej bez souhlasu uživatele.

#### Vzhled

Barvy a písma musí odpovídat skoleni-ict.cz.

- Barvy: text `#381a0c`, tlačítka `#fab90f` (hover `#ecac00`), odkazy `#856100`, pozadí `#f4f3f2`, světle žluté sekce `#fff7dc`, tmavé sekce `#563b2c`, bílá hlavička.
- Písma: text Arial. Nadpisy `vag-black` (velkými písmeny), doplňkové texty `vag-light`, náhrada Nunito z Google Fonts.
- Tlačítka a rámečky hranaté.
- Logo: `https://www.ictpro.cz/css/design/ictpro-logotype.svg`

#### Funkce pro kampaně

- Parametry `utm_*`, `gclid`, `fbclid` přenášet do odkazů na web školení (třída `order`).
- Proběhlé termíny skrývat (`data-end`).
- Stránka musí fungovat na mobilu i desktopu.

#### Na co uživatele upozornit

- Termíny a ceny jsou opsané k datu vytvoření a samy se neaktualizují.
- VAG Rounded se z cizí domény nenačte (server neposílá CORS hlavičku).
- Náhled lokálního souboru nemusí mít přístup k síti, takže logo a webová písma zkontrolovat v běžném prohlížeči.
- Analytika a cookie lišta na stránce nejsou.

## 4. Historie konverzace (starší část jen jako shrnutí)

1. **Vstupní stránka CLPRG1** z URL https://www.skoleni-ict.cz/kurz/Claude-Code-autonomni-agentni-vyvoj-MCP-integrace-CLPRG1.aspx → vytvořen `clprg1.html`.
2. **Přesun pokynů** z `CLAUDE.md` do `instrukce.md` a odkazy z `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`.
3. **Obchodní podmínky**: vložený text přidán do `index.html` jako sbalená sekce před patičkou, pravidlo doplněno do `instrukce.md`.
4. Spuštěny příkazy `/context` a `/compact`.
5. Žádost o tento soubor.

## 5. Stav souborů

Obsah HTML souborů teď v kontextu doslova není, jen tento popis.

### index.html (kurz CLVC, schválený vzor)

- Obsahuje sekci `#obchodni-podminky` (`<details>`): 11 odkazů na https://www.skoleni-ict.cz/kurzy_plat_podminky.aspx, 11 oddílů a odkaz na https://www.skoleni-ict.cz/ofirme_osobni_udaje.aspx, k tomu styly `.terms`.
- Ověřeno na šířce 375 px po rozbalení: nic nepřetéká. Vizuální snímek pořízen nebyl.
- **Známá chyba:** `.term{display:grid}` přebíjí atribut `hidden`, takže proběhlé termíny zůstanou vidět. První termín končí 29. 1. 2027.

### clprg1.html

- 2 dny 9:00–17:00, Praha nebo online, 15 800 Kč bez DPH (19 118 Kč s DPH), osnova o 20 modulech.
- Termíny: 18.–19. 2. 2027 (garantovaný, T=45278), 13.–14. 5. 2027 (T=45722), 5.–6. 8. 2027 (T=49214).
- Kontakt: Klára Homolková, +420 775 864 951, klara.homolkova@ictpro.cz
- Chyba se skrýváním termínů je tu opravená (`.term[hidden]{display:none}`).
- **Sekci Obchodní podmínky zatím nemá.**
- Obsah kurzu pochází ze souhrnu subagenta, ne z doslovného opisu; další termíny pod „Zobrazit všechny termíny“ se nenačítaly.

## 6. Otevřené body

- Čeká se na rozhodnutí, zda doplnit obchodní podmínky i do `clprg1.html`.
- V textu podmínek ke kontrole (neupraveno):
  - „není nepřínosné absolvování kurzu … selháním lektora“ (zřejmě obrácený význam)
  - zrušený zákon č. 101/2000 Sb. (nahrazen 110/2019 Sb.)
  - překlepy „Platbu probíhá“, „navšívit“, „a to případě“

## 7. Dostupné nástroje (shrnutí)

- Přímo načtené: soubory (Read, Write, Edit, Glob, Grep), PowerShell, subagenti, vestavěný prohlížeč, artefakty, dokumenty, nástroje aplikace.
- Na vyžádání (ToolSearch): Gmail, Google Kalendář, Google Drive, Canva (design a video), Claude in Chrome, ovládání počítače, plánované úlohy, terminál, správa relací, WebSearch a další.
- Typy subagentů: claude, claude-code-guide, Explore, general-purpose, Plan, statusline-setup, web-fetch.
- Skills: anthropic-skills (docs, docx, pdf, pptx, xlsx, prohlížeče, deep-research a další), discord, dataviz, code-review, security-review, init, run, loop, schedule a další.
- Nepřipojený server: `plugin:discord:discord` (spojení uzavřeno).
