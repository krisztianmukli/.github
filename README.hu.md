🇬🇧 [en](README.md)&nbsp;&nbsp;|&nbsp;&nbsp;🇭🇺 [hu](README.hu.md)

# GitHub közösségi irányelvek

*Alapértelmezett [közösségi irányelvek](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)
minden nyílt forráskodú projektemhez.*

Ez a repó tartalmazza a projektjeim **alapértelmezett közösségi irányelveit**,
valamint **hibajegy- és PR-sablonjait**. A GitHub alapértelmezésként a támogatott
közösségi fájlokat használja, ha az adott projektnek nincs megfelelő saját
fájlja. A saját hibajegysablonokkal vagy sablonkonfigurációval rendelkező
projektek a saját hibajegysablonjaikat használják.

A projektirányítási modell közös útmutató. A projektek hivatkozhatnak rá, vagy
saját példányt használhatnak. A kódtulajdonosok automatikus felülvizsgálatához a projekt
saját tárolójában kell beállítani a CODEOWNERS fájlt.

Célja, hogy minden projekt egységes szabványokkal és hozzájárulási folyamattal 
működjön.

## Milyen útmutatásokat tartalmaz?

- **[Közreműködők Magatartási Kódexe](CODE_OF_CONDUCT.hu.md)**: meghatározza a hozzájárulók elvárt 
viselkedését. 
- **[Közreműködési útmutató](CONTRIBUTING.hu.md)**: útmutató a hozzájárulók számára, hogy tudnak részt
venni a projektben. 
- **[Projektirányítási modell](GOVERNANCE.hu.md)**: a projekt irányítási modellje (szerepkörök, 
felelősségek, döntéshozatal). 
- **[Biztonsági házirend](SECURITY.hu.md)**: útmutató a sebezhetőségek bejelentéséhez, valamint a 
támogatott verziók kezeléséhez. 
- **[Támogatás és Segítség](SUPPORT.hu.md)**: leírja, hol és hogyan kérhetsz segítséget és mit nem vállal a projekt.

## Milyen további sablonokat tárol?

- **Hibajegyek sablonjai**: az alábbi kategóriák állnak rendelkezésre. Az
alapértelmezett [konfiguráció](.github/ISSUE_TEMPLATE/config.yml) letiltja az
üres hibajegyek nyitását.
    - [hibák](.github/ISSUE_TEMPLATE/bug.yml)
    - [karbantartási javaslatok vagy hibák](.github/ISSUE_TEMPLATE/chore.yml)
    - [dokumentációs javaslatok vagy hibák](.github/ISSUE_TEMPLATE/documentation.yml)
    - [funkciókérések](.github/ISSUE_TEMPLATE/feature.yml)
    - [lokalizációs javaslatok vagy hibák](.github/ISSUE_TEMPLATE/localization.yml)
    - [a projekt használatával kapcsolatos kérdések](.github/ISSUE_TEMPLATE/question.yml)
    - [refaktorálással kapcsolatos javaslatok](.github/ISSUE_TEMPLATE/refactoring.yml)
    
- **[Pull Request sablon](.github/PULL_REQUEST_TEMPLATE.md)**: megadja a beolvasztási kérelmek
elfogadott formáját.
- **[CODEOWNERS](.github/CODEOWNERS)**: meghatározza, kik felelnek ennek a
repónak a fájljaiért és könyvtáraiért. A GitHub az egyes projektek saját
CODEOWNERS fájlját az alábbiakhoz használja:
    - Automatikusan bekéri a kijelölt kódtulajdonosok review-ját
    - Kényszeríthető, hogy a kódtulajdonos jóváhagyása nélkül ne lehessen 
merge-elni
    - Meghatározza, ki a felelős bizonyos komponensek vagy útvonalak 
karbantartásáért
- **[FUNDING.yml](.github/FUNDING.yml)**: a támogatási és szponzorációs linkek
alapértelmezett beállításait tartalmazza. Jelenleg minden támogatási lehetőség
ki van kapcsolva.
