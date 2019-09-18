## 1 Git

### 1.1 Git commit
* Vi bruker [gitemojis]( https://gitmoji.carloscuesta.me/) i alle commit-meldinger
* Alle commits skrives på engelsk
* Holde commits så clean som mulig

### 1.2 Merge eller rebase?
* Velg merge, ikke rebase når du kan

### 1.3 Branches
* Når du pusher til master, blir det sendt til Travis som kjører tester. Dersom testene blir godkjent, blir det du pushet lagt i staging.
* Fra staging klikk-pusher man til prod

#### 1.3.1 Feature branch
Det lages en branch per issue. Disse navngies på følgende måte.
* `feature/<kallenavn>/<issue name>`
* `bug/<kallenavn>/<issue name>`
* `fix/<kallenavn>/<issue name>`


## 2 Code review
* Når man merger inn i dev skal det bestandig lages Pull Requests
* Alle på teamet skal godkjenne en PR før den merges.
* Dersom man ikke godkjenner en PR, skal personen som opprettet PRen fikse kommentarene man har fått
* Når PR er blitt godkjent av alle, kan siste person som godkjenner det merge den inn i dev