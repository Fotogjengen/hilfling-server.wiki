## Git

### Git commit
* Vi bruker [gitemojis]( https://gitmoji.carloscuesta.me/) i alle commit-meldinger
* Alle commits skrives på engelsk
* Holde commits så clean som mulig

### Merge eller rebase?
* Velg merge, ikke rebase når du kan

### Branches
* Master-branch brukes som deploy
* Fotogjengen har som mål å push til master hver proggehelg

#### Feature branch
Det lages en branch per issue. Disse navngies på følgende måte.
* `feature/<kallenavn>/<issue name>`
* `bug/<kallenavn>/<issue name>`
* `fix/<kallenavn>/<issue name>`


## Code review
* Når man merger inn i dev skal det bestandig lages Pull Requests
* Alle på teamet skal godkjenne en PR før den merges
* Når PR er blitt godkjent av alle, kan siste person som godkjenner det merge den inn i dev.

