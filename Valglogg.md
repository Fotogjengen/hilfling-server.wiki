Her dokumenterer vi valg vi gjør, når de ble gort og hvorfor de ble gjort:

TODO: Lage en tabell og putte alt i den.

27.07.21. 
Diskusjon over hva vi gjør med Mange til mange relasjoner. 
Tags skal for eksempel ligge på alt fra artikkler til Photo. Hvor gjør vi sjekken for om tags eksisterer og hvor oppdaterer vi relasjonstabellene?
Vi ble enige om at siden DTO-ene genererer ID-ene og Repositoriene tar inn entiteter hvor ide-ene er generert, så bør service laget 
sjekket om tagsene eksisterer, hvis ikke så opprettes tagsene gjennom tagRepository. PhotoRepository får da bare tags som er opprettet. Den vil opprette photo objektet for så å lage sql entitet relasjonen med en ktorm sql spørring


