# Okta Auth as a Service
Vi bruker Okta som auth server med oidc. 

## Problemer med Okta
Vi får ikke avgrenset mulig eposter å bruke ved registration av bruker til kun "@samfundet.no". Dette gjør at vi i web må lage en bruker/gi permissions til alle på samf individuelt. Dette suger og en bedre løsning må finnes før prod. **Auth0 kan være en løsning på dette og bør undersøkes nærmere med mindre vi får til å lage en custom auth service før release**

Koden i frontend ser litt wack ut. Bedre løsning burde finnes syns jeg.

## Bra med Okta
Det var sjukt lett å sette opp, bare å følge guide på nettsiden deres. Minimalt med kode