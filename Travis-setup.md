## Hva skal vi gjøre?
I denne Travis setup-guiden skal vi se på hvordan man lager et [private/public key-pair](https://en.wikipedia.org/wiki/Public-key_cryptography), ofte blir dette omtalt som en ssh-key.

Vi skal også kryptere denne privatnøkkelen slik at vi kan lagre privatnøkkelen vår på en trygg måte i public space, og så blir denne dekryptert når travis ssh-er inn på serveren.

Etter det må det lages noen nice scripts som tester og deployer appen. Et eksempel på hvordan deploye er å finne nederst på siden. :)

1. Lag en ssh-key på server hvis det ikke er en der fra før av. 
    * **Dersom den finnes fra før** av ligger det i `~/.ssh` og heter som regel id_rsa for private key og id_rsa.pub for public key. ALDRI del id_rsa med noen og ALDRI ha den med i en eneste git commit!
    * **Dersom du må lage en ny** ssh-nøkkel skriver du: `ssh-keygen`
2. Kopier den private ssh-key over til prosjektmappe på din PC/Mac
`scp hilfling@<hilfling's server-IP>:<path til private key> <path til sted på din pc du vil lagre private key>`
3. `touch .travis.yml && travis encrypt-file <path til private key> --add && rm -rf <path til private key>`
    * Dette lager en travis config fil, legger inn den krypterte versjonen av private key i denne config filen og sletter den private key'en fra repoet. Den ser slik ut: 

        `- openssl aes-256-cbc -K $encrypted_5d6890140f0b_key -iv $encrypted_5d6890140f0b_iv
  -in <private key>.enc -out <private key> -d`

4. Det neste du trenger er et fint lite oppsett av environment. Her har vi lagt til IP adressen på hilfling-serveren som en environment variabel.
 
```
language: node_js
node_js:
- node
env:
- SERVER_IP_ADDRESS=157.245.40.180
```

5. Etter dette må vi definere hva som skal kjøre under test stadiet. Det gjøres ved å legge til et build step. Dette gjør vi ved å legge til et script på bånn av .travis.yml filen vår til nå.
```
test:
  - bash scripts/test.sh
```
6. Vi gjør det samme med et deploy script som kjøres når testene er completed (og ingen failer)
```
after_success:
  - bash scripts/deploy.sh
```
7. Til slutt legger vi til de resterende bitene i `before_install` "funksjonen". Legg dette etter den autogenererte kodesnutten. Det det gjør er å godkjenne ssh, dekryptere private keyen og legge den til som en ssh-nøkkel
```
- eval "$(ssh-agent -s)"
- chmod 600 ./deploy_key
- echo -e "Host $SERVER_IP_ADDRESS\n\tStrictHostKeyChecking no\n" >> ~/.ssh/config
- ssh-add ./deploy_key
```

## Hele filen skal da se ca slik ut: 
```
language: node_js
node_js:
- node
env:
- SERVER_IP_ADDRESS=157.245.40.180
before_install:
- openssl aes-256-cbc -K $encrypted_5d6890140f0b_key -iv $encrypted_5d6890140f0b_iv
  -in deploy_key.enc -out ./deploy_key -d
- eval "$(ssh-agent -s)"
- chmod 600 ./deploy_key
- echo -e "Host $SERVER_IP_ADDRESS\n\tStrictHostKeyChecking no\n" >> ~/.ssh/config
- ssh-add ./deploy_key
test:
- bash scripts/test.sh
after_success:
- bash scripts/deploy.sh
```

## Eksempel på deploy.sh script
```
#!/usr/bin/env bash

ssh -i ./deploy_key hilfling@$SERVER_IP_ADDRESS '
cd /var/www/hilfling-frontend-extern &&
git fetch --all && 
git reset --hard origin/master && 
git pull origin master 
docker-compose up -d --build
'
```
* Det er viktig å ha med git-kommandoene da de sørger for at man ikke får merge-conflicts inne på serveren.