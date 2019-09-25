# Travis setup

1. Lag en ssh-key på server hvis det ikke er en der fra før av. De ligger i `~/.ssh` og heter som regel id_rsa for private key og id_rsa.pub for public key. ALDRI del id_rsa med noen og ALDRI ha den med i en eneste git commit!
2. Kopier den private ssh-key over til prosjektmappe på din PC/Mac
`scp hilfling@<hilfling's server-IP>:<path til private key> <path til sted på din pc du vil lagre private key>`
3. `touch .travis.yml && travis encrypt-file <path til private key> --add && rm -rf <path til private key>`
    * Dette lager en travis config fil og legger inn den krypterte versjonen av private key i denne config filen. Den ser slik ut: 

`- openssl aes-256-cbc -K $encrypted_5d6890140f0b_key -iv $encrypted_5d6890140f0b_iv
  -in deploy_key.enc -out ./deploy_key -d`

4. Det neste du trenger er et fint lite oppsett av environment. Her har vi lagt til IP adressen på hilfling-serveren som en environment variabel.
 
``
   language: node_js
   node_js:
   - node
   env:
   - SERVER_IP_ADDRESS=157.245.40.180
``

5. Etter dette må vi definere hva som skal kjøre under test stadiet. 
## 
`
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
script:
- bash scripts/test.sh
after_success:
- bash scripts/deploy.sh

`