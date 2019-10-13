## ToC
* Storybook
  * Hva er det?
  * Oppsett
  * Lage en komponent
* Publisere nye versjoner til NPM
  * Typescript Compiler (tsc)
    * Hva skjer med CSS?
  * Hvorfor babel også?

## Storybook
[Storybook Docs](https://storybook.js.org)

### Hva er det?
Storybook er en komponentoversikt vi bruker til å vise hvordan react-komponentene våre ser ut i forskjellige states og hva slags props de har. Rett og slett automagisk dokumentasjon av GUI-elementene våre.

### Oppsett
Vi bruker storybook med typescript. For å gjøre dette må vi legge til typescript i storybook webpacken `.storybook/webpack.config.js`. Vi bruker også css-modules i dette prosjektet. Det er også lagt i webpack configen til storybook. Fordi storybook allerede har en default regel på hvordan den skal behandle css, må vi filtrere bort den regelen på starten av filen. [Se webpackfilen her](https://github.com/Fotogjengen/hilfling-gui/blob/master/.storybook/webpack.config.js)

### Lage en komponent
Først må du selvfølgelig skrive en ny komponent. Det er to veldig viktige ting å huske på her for at komponenten kan bli publisert til NPM og for at komponenten skal vises riktig. Det første er at alle filer må være enten ts, tsx eller css. Det er per nå ikke lagt inn støtte for css preprocessors. Mer om disse tingene kommer senere i denne docen.

Når du skal bruke css modules er det viktig at filene har extensionen ´<komponentnavn>.module.css´. Hvis ikke blir de ikke rendret verken i storybook eller i den publisert npm pakken. Global styling ser følgende ut `<global-type (f.eks. variables)>.css`.

For å rendre komponenten i storybook må filen hete `<komponentnavn>.stories.tsx`. [Eksempelfil Button.stories.tsx](https://github.com/Fotogjengen/hilfling-gui/blob/master/src/components/Button/Button.stories.tsx).

## Publisere nye versjoner til NPM
### TL;DR
1. `npm login` med fotogjengen-web bruker
2. `npm version patch` eller `npm version <version number>`, sistnevnte for breaking changes
3. `npm publish`

For å publisere til NPM må vi logge inn med kommandoen `npm login`. Vi logger inn med fotogjengen-web brukeren vår.

Deretter må versjonsnummeret til pakken oppdateres. Dette kan gjøres på 3 forskjellige måter:
1. Redigere package.json (Ikke anbefalt)
2. `npm version <version-number>` (Dersom vi skal oppgradere major version med breaking changes)
3. `npm version patch` (Dersom vi skal inkrementere versionsnummer, altså ingen breaking changes)

Etter det er det bare å kjøre `npm publish`. Dette scriptet kjører først `npm run prepare` som kompilerer prosjektet og så blir prosjektet publisert til npm. [package.json finnes her](https://github.com/Fotogjengen/hilfling-gui/blob/master/package.json).

### Typescript Compiler (tsc)
Configen finnes [her](https://github.com/Fotogjengen/hilfling-gui/blob/master/tsconfig.json)

Compileren blir kjørt når vi publisher til NPM. Den oversetter til typescript til jsnext og genererer declaration filer (<filnavn>.d.ts) som gjør at vi får autocomplete når pakken blir brukt i andre prosjekter. På grunn av at compileren genererer declaration filer kan vi ikke ha .js filer i src/, det er derfor slik at .js blir også ignorert av git, så IKKE lag dem!

#### Hva skjer med CSS?
Typescriptcompileren blåser i alt av CSS, så dette kopieres med et annet script etter at kompileringen av prosjektet er ferdig. Scriptet som kopierer finnes [her](https://github.com/Fotogjengen/hilfling-gui/blob/master/copy-css-files.bash). Vi bruker rsync for å beholde samme mappestruktur som i src/.


### Hvorfor babel også?
Babel er teknisk sett ikke nødvendig å bruke for oss her, det eneste babel egentlig gjør er å kompilere javascripten som typescript kompileren allerede har kompilert ned til en eldre versjon av js. Den sitter igjen fra debug-fasen. Det gjør ingenting at den er der som et ekstra steg i publish-prosessen, men den er unødvendig.
