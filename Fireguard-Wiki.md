Welcome to the FireGuard wiki!
Welcome to the FireGuard wiki!
# 1. Prosjektoversikt

Tittel: FireGuard Brannfarevurdering

Mål: Utvikle en løsning for BKK som gir brannfareinformasjon basert på geografiske data.

Hovedfunksjoner:

   API for brannfare basert på koordinater.

   Visualisering av risikokart.

# 2. Brukerhistorier

## Operatør:

Scenario: Beslutningstøtte ved feil i HS-nettet.

User Story: “Som en operatør vil jeg bruke FireGuard for å vurdere risikograd på lokasjoner.”

Funksjoner:

    Risikokart.

    Liste over høyrisikosoner.

## Beredskapsorganisasjon:

Scenario: Vurdering av fare i ulike scenarier, som HS-feil og planlegging.

User Stories:

   “Som en beredskapsvakt ønsker jeg å se risikograd basert på lokasjon, slik at jeg kan planlegge responsen bedre.”

   “Som en beredskapsvakt vil jeg ha en liste over høyrisikosoner, slik at jeg kan prioritere ressurser effektivt.”

Funksjoner:

   Risikokart.

   Liste over høyrisikosoner.

## Montører:

Scenario: Sikkerhetsanalyse for arbeid i felt.

User Stories:

   “Som en montør ønsker jeg å bruke FireGuard-data til å evaluere brannrisiko før jeg starter arbeidet.”

   “Som en montør vil jeg ha tilgang til risikokart som viser risikograder for arbeidslokasjonen.”

Funksjoner:

    Risikokart med fargekoder.

    Data for sikker-jobb-analyse (SJA).

# 3. Arkitektur

Diagram som viser:

   Frontend (React Native).

   Backend (FastAPI med Python).

   Database (Firestore/PostGIS).

   CI/CD Pipeline (GitHub Actions).

# 4. CI/CD Pipeline

Beskrivelse:

   Automatisert bygg og testing.

   Deploy til testmiljø (for fremtidige sprint).

Verktøy:

   GitHub Actions.

   Poetry for Python.
