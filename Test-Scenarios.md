# Test Scenarios

### Test 1: Register ny bruker
1. Naviger til registeringssiden.
2. Fyll ut registreringsskjema med e-post og passord.
3. Klikk på "registrer" knappen.

**Forventet resultat:**
- Ny bruker blir opprettet i databasen.
- Bruker blir sendt videre til bruker siden. 

**Faktisk resultat:**
- Oppdateres med resultat etter testen kjøres.

---
### Test 2: Sende inn rapport
1. Logg inn med eksisterende bruker.
2. Naviger til siden for å sende inn rapporter.
3. Marker i kartet hva som skal innmeldes
4. Beskriv innsendingen.
5.Trykk på send inn.

**Forventet resultat:**
- Innsendt rapport lagres i databasen. 
- Bruker blir videresendt til oversikt over sine innsendte rapporter.

**Faktisk resultat:**
- Oppdateres med resultat etter testen kjøres.

---

### Test 3: Registrere bruker med feil/ugyldig e-post
1. Naviger til registeringssiden
2. Fyll ut registreringsskjema med ugyldig e-post (eks. ugyldigepost.com) og et gyldig passord.
3. Klikk på registrer knappen

**Forventet resultat:**
- Det vil bli vist en feilmelding som informerer om at eposten ikke er gyldig.
- Brukeren må fylle ut e-post feltet på nytt.

**Faktisk resultat:** 
- Oppdateres med resultat etter testen kjøres.

---
### Test 4: Rediger innsendt rapport
1. Log inn
2. Naviger til oversikt over innsendte rapporter
3. Trykk på "rediger" knappen
4. Legg til eller fjern noe fra beskrivelsen på rapporten.
5. Trykk på "lagre" knappen

**Forventet resultat:**
- Endringen blir lagret i databasen
- endringen blir vist i oversikten til brukeren
- brukeren navigeres tilbake til oversikten over innsendte rapporter. 

**Faktisk resultat:**
- Oppdateres med resultat etter testen kjøres.

---
### Test 5: Logg inn som administrator og vis detaljer til rapport
1. Naviger til Logg inn siden
2. Logg in med eksisterende administrator bruker:
- E-post: admin@admin.com
- Passord: Admin123
3. Naviger til oversikt over alle innsendte rapporter.
4. Trykk på "vis detaljer"
5. Kontroller at informasjon om den innsendte rapporten vises:
- E-post til innsender
- Rapportens beskrivelse
- Tilknyttet kart med markeringer

**Forventet resultat:**
- Administrator skal kunne se detaljene til en innsendt rapport når de klikker på "vis detaljer" knappen.
- Det vises en oversikt over innsenders epost, beskrivelse og kart med markering.


**Faktisk resultat:**
- Oppdateres med resultat etter testen kjøres.




