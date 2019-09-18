## 1 Tools and languages

### 1.1 Languages
* Intern-frontend: ReactJS + TypeScript + SASS
* Extern-frontend: ReactJS + TypeScript + SASS
* Photo-backend: Node + ExpressJS + TypeScript
* Auth-backend: GO
* Photo-database: Postgress
* User-backend: ?

### 1.2 Tools
* Testing: Jest
* CI/CD: Travis
[TODO: Fill inn]

### 1.3 Lint
* Eslint + prettier

## 2 Board
Issues board can be found at [TODO: Chose where]

Explanation of the columns:
* [TODO: Fill in]

## 3 Workflow

## 4 Definition of Done

## 5 Git

### 5.1 Git commit
* Vi bruker [gitemojis]( https://gitmoji.carloscuesta.me/) i alle commit-meldinger
* Alle commits skrives på engelsk
* Holde commits så clean som mulig
* The message should be describing and accurate
* **Put some effort into writing the commit**

### 5.2 Merge eller rebase?
* Velg merge, men gjerne rebase noen egne commits hvis det er mye små commits for å fikse på en og samme ting

### 5.3 Branches
* Når du pusher til master, blir det sendt til Travis som kjører tester. Dersom testene blir godkjent, blir det du pushet lagt i staging.
* Fra staging klikk-pusher man til prod

#### 5.3.1 Feature branch
Det lages en branch per issue. Disse navngies på følgende måte.
* `feature/<kallenavn>/<issue name>`
* `bug/<kallenavn>/<issue name>`
* `fix/<kallenavn>/<issue name>`


## 6 Code review
* Når man merger inn i dev skal det bestandig lages Pull Requests
* Alle på teamet skal godkjenne en PR før den merges.
* Dersom man ikke godkjenner en PR, skal personen som opprettet PRen fikse kommentarene man har fått
* Når PR er blitt godkjent av alle, kan siste person som godkjenner det merge den inn i dev