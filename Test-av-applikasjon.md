# Test av applikasjon

## Manuell testing
Gjennom utviklingen av applikasjonen har det blitt utført manuell testing kontinuerlig. Hver gang nye funksjoner har blitt implementert, har applikasjonen blitt testet for følgende:

- Den nye funksjonen fungerer som forventet.
- Eksisterende funksjonalitet har ikke blitt påvirket av de nye endringene.

---

## Eksempler på testede funksjoner

### **Redigering av rapporter**  
Funksjonaliteten ble testet ved å sende inn en ny rapport, redigere beskrivelsen og lagre endringer. Feil ble oppdaget, forsøkt fikset og testet på nytt flere ganger. Funksjonen ble testet både som vanlig bruker, admin og saksbehandler.

### **Sletting av rapporter**  
Testet ved å sende inn en ny rapport og deretter forsøke å slette den. Bekreftet at rapporten ble fjernet både fra nettsiden og databasen. Testet for vanlig bruker, admin og saksbehandler.

### **Brukerroller**  
Testet for å verifisere at vanlige brukere kun kan se og administrere sine egne rapporter. Admin-brukere har tilgang til alle rapporter og kan endre roller for andre brukere. Saksbehandlere kan kun se oversikt over alle brukere, ikke endre roller, og kan se oversikt over alle rapporter.

### **Rolleendring**  
Testet ved at en admin har promotert en vanlig testbruker til saksbehandler, og deretter nedgradert rollen igjen. Verifisert at brukerens tilgang endrer seg etter promotering og nedgradering.

### **Valg av kartvariant**  
Testet ved å lage en testbruker som sender inn rapporter med ulike kart. Funksjonen ble verifisert ved å logge inn som admin og kontrollere at de ulike kartene ble vist i rapportene. Feil overføring av gråtonekart ble identifisert og fikset. Etter at feilen var løst, fungerte funksjonen som forventet.

### **Status og prioritering**  
Funksjonaliteten ble testet ved å logge inn som admin/saksbehandler og se på utdypende detaljer for en innsendt rapport. En ny status og prioritering ble valgt og rapporten ble oppdatert. Endringen ble verifisert ved å se den oppdaterte statusen i oversikten til admin/saksbehandler, og ved å logge inn som testbrukeren som sendte inn rapporten for å se den nye statusen på rapporten. Testet både som admin og som saksbehandler.


## Unit tester
For å teste de ulike metodene i de Controllerne ble det laget unit tester, hvor hver test verifiserer om en spesifikk funksjon fungerer som forventet. Det er noen metoder hvor det ikke ble produsert unit tester som fungerer, i disse tilfellene ble det benyttet mer manuell testing for å verifisere funksjonalitet. 

### Metoder uten unit test:
#### CaseworkerController
- `Userlist`
- `update priority and status`

#### GeoChangesController
- `Create`

