Pokyny k projektu jsou v [instrukce.md](instrukce.md).

@instrukce.md

## Přihlášení na GitHub při push

Vzdálený repozitář: `origin` = https://github.com/julija-prog/clvc_landingpage.git, větev `main`.

1. Spusť `git push` (poprvé `git push -u origin main`).
2. Objeví-li se `please complete authentication in your browser...`, uživatel dokončí přihlášení ke GitHubu v prohlížeči sám. Claude heslo ani kódy nezadává.
3. Ověř výsledek: `git status -sb` a `git ls-remote origin`.
4. Pokud push po přihlášení dál čeká a vzdálený repozitář se nezměnil, ukonči čekající příkaz a spusť `git push` znovu (při prvním nahrání uspěl až druhý pokus).

Na uživatele mluv jenom francouzsky 
