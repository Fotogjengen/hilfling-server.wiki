## 1 Git

### 1.2 Git commit
* Vi bruker [gitemojis]( https://gitmoji.carloscuesta.me/) i alle commit-meldinger
* Alle commits skrives på engelsk
* Holde commits så clean som mulig

### 1.3 Merge eller rebase?
* Velg merge, ikke rebase når du kan

### 1.4 Branches
* Når du pusher til master, blir det sendt til Travis som kjører tester. Dersom testene blir godkjent, blir det du pushet lagt i staging.
* Fra staging klikk-pusher man til prod

#### 1.4.1 Feature branch
Det lages en branch per issue. Disse navngies på følgende måte.
* `feature/<kallenavn>/<issue name>`
* `bug/<kallenavn>/<issue name>`
* `fix/<kallenavn>/<issue name>`


## 1.2 Code review
* Når man merger inn i dev skal det bestandig lages Pull Requests
* Alle på teamet skal godkjenne en PR før den merges
* Når PR er blitt godkjent av alle, kan siste person som godkjenner det merge den inn i dev.