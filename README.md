# 🚲 Ølholmer-cyklen – Booking & Drift (7160 Ølholm)

En simpel, mobilvenlig og 100 % gratis web-app til booking, låsekodevisning, betaling og fejlmelding af Ølholms fælles bycykler (**Ølholm 1**, **Ølholm 2** samt mulighed for at tilføje flere).

Systemet er bygget til at fungere i et lille lokalsamfund med **0 kr. i faste driftsomkostninger**, så eventuelle indtægter fra årskort og enkeltture går ubeskåret til slanger, bremser og vedligehold af cyklerne.

---

## 1. Overblik & Arkitektur

Løsningen består af to dele, der snakker sammen over internettet:

1. **Frontend (`index.html`):**
   * Én selvstændig HTML/CSS/JavaScript-fil uden eksterne afhængigheder.
   * Lyst, venligt design med høj kontrast til udendørs læsning på mobilen og rene danske 24-timers tidspunkter.
   * Indeholder kun én konfigurationslinje i bunden (`const API_URL = "..."`), som peger på Google Apps Script-backend'en.
2. **Backend & Database (Google Sheets + Google Apps Script):**
   * Et almindeligt Google Sheet i Google Drev fungerer som database og kassekladde.
   * Et tilknyttet Google Apps Script (`Code.gs`) udgør API'et (udgivet som Webapp på en `/exec`-adresse).

### Faner i Google Sheet-databasen
Når funktionen `setupSheets()` køres i Apps Script, oprettes disse 6 faner automatisk:

| Fane | Formål |
| :--- | :--- |
| **`Indstillinger`** | MobilePay-nummer, pris pr. tur, pris for årskort, åben/lukket for selvbetjening samt Vinterhi-status og forventet returdato. |
| **`Cykler`** | Oversigt over cykler (ID, navn, beskrivelse, 4-cifret låsekode, status `Klar` / `Ude af drift` og evt. fejlnote). |
| **`Brugere`** | Godkendte borgere samt nye anmodninger (`Status: Afventer` eller `Aktiv`), ordning (`Årskort` eller `Pr. gang`) og udløbsdato. |
| **`Bookinger`** | Alle bookinger med start-/sluttidspunkt, betalingsform, beløb, brugerbekræftelse af MobilePay og kasserer-afstemning. |
| **`Fejlmeldinger`** | Indmeldte fejl og punkteringer med kategori, beskrivelse, dato og status (`Åben` / `Løst`). |
| **`Tovholdere`** | Personlige adgangskoder (PIN) til de enkelte tovholdere. |

---

## 2. Hverdagsdrift for Tovholdere

Tovholderne styrer hele systemet direkte fra mobilen eller computeren via linket **`Tovholder-login`** nederst på forsiden – uden at skulle åbne regnearket.

### De vigtigste opgaver i Tovholder-panelet:
* **Godkend nye borgere:** Nye anmodninger fra fanen *Bliv oprettet* ligger øverst i en gul boks. Klik **Godkend** (eller **Afvis**).
* **Opret borger manuelt:** Under *4. Borgere* kan tovholderen oprette eller redigere borgere direkte (f.eks. hvis en ældre borger ringer og beder om hjælp til at blive sat på).
* **Skift låsekode eller tilføj/fjern cykel:** Under *2. Cykler* kan man ændre den 4-cifrede låsekode, sætte en cykel *Ude af drift* / *Klar* eller oprette nye cykler (f.eks. *Ølholm 3*).
* **Sæt cyklerne i vinterhi:** Under *1. Vinterhi & Sæson* kan man slå vinterhi til og angive en forventet returdato. Forsiden viser da en infoboks til borgerne og låser for nye bookinger.
* **Afstem MobilePay:** Under *5. MobilePay-tjek* kan kassereren klikke **Set i MobilePay ✓** ud for enkeltbookinger, når overførslen er tjekket i MobilePay.
* **Luk fejlmeldinger:** Når en punktering eller bremse er lavet, markeres fejlen som løst under *6. Åbne fejlmeldinger* (husk også at sætte cyklens status tilbage til **Klar**).

### Sådan fungerer booking & betaling for borgerne:
* **Årskort:** Borgere med aktivt årskort ser den 4-cifrede låsekode med det samme ved booking (0 kr.).
* **Betal pr. gang:** Borgeren får vist MobilePay-nummer, beløb og et unikt booking-ID (f.eks. `B-482910`) og klikker *"Jeg har overført via MobilePay – vis låsekode"*, hvorefter koden vises.
* **Aflever før tid:** Kommer man hjem før det bookede sluttidspunkt, kan man under fanen **Min kode** trykke *"Jeg har stillet cyklen tilbage nu (frigiv)"*, så cyklen straks bliver ledig for naboen.

---

## 3. Roller, Adgangskoder & Nød-adgang

Systemet skelner mellem to niveauer af administratoradgang ved **Tovholder-login**:

1. **Tovholdere (personlige koder):**
   * Oprettes i fanen `Tovholdere` (eller via Master-panelet).
   * Giver adgang til hele den daglige drift (brugere, låsekoder, vinterhi, priser, fejlmeldinger og MobilePay-afstemning).
2. **Systembygger / Master-kode:**
   * Ligger fast i toppen af `Code.gs` under `const MASTER_PIN = "...";`.
   * Virker altid – uanset om tovholder-koderne bliver ændret eller glemt.
   * Når man logger ind med Master-koden, vises den blå boks **Master-kontrol: Tovholder-koder** øverst, hvor man kan oprette, rette og slette personlige koder til tovholderne.
   * Under login-feltet findes linket **Glemt kode?**, som viser hjælpeteksten *"Ring til dit arbejde"*, så tovholderne ved, hvem de skal kontakte for at få nulstillet deres kode.

---

## 4. Flytning til `oelholmby.dk/cykel` & QR-koder

Appen er bygget til først at køre som test på GitHub Pages og derefter flyttes uden kodeændringer til byens egen hjemmeside **`oelholmby.dk/cykel`**.

### Tjekliste ved flytning til `oelholmby.dk`:
1. Bed webmasteren for `oelholmby.dk` oprette undermappen **`/cykel`** på webhotellet.
2. Upload præcis den samme **`index.html`**-fil ind i mappen `/cykel`.
3. **Ingen ændringer nødvendige:** `index.html` bruger relative stier og snakker videre med det eksisterende Google Sheet. Alle brugere, bookinger og låsekoder følger automatisk med.

### QR-koder på cyklerne:
Appen understøtter direkte valg af cykel via webadressen, hvilket er ideelt til laminerede QR-koder på cykelstellet eller i cykelskuret:
* **Ølholm 1:** `https://oelholmby.dk/cykel?cykel=1`
* **Ølholm 2:** `https://oelholmby.dk/cykel?cykel=2`
* *(Evt. Ølholm 3: `https://oelholmby.dk/cykel?cykel=3`)*

---

## 5. Teknisk Vedligehold & Fejlfinding

### Hvis du ændrer i Google Apps Script (`Code.gs`):
Når du retter i koden i Google Apps Script, slår ændringerne **ikke** igennem på hjemmesiden, før du udgiver en ny version:
1. Tryk **Ctrl + S** for at gemme koden i Apps Script.
2. Klik **Implementer** $\rightarrow$ **Administrer implementeringer**.
3. Klik på **blyant-ikonet (Rediger)** øverst til højre i dialogboksen.
4. Vælg **Ny version** under *Version* og klik **Implementer**.
*(Webapp-URL'en forbliver den samme, så `index.html` skal ikke opdateres.)*

### Hvis faner i Google Sheet mangler:
Åbn **Udvidelser** $\rightarrow$ **Apps Script**, vælg funktionen **`setupSheets`** øverst og klik **Kør**. Funktionen opretter eventuelt manglende faner og indstillingsnøgler uden at slette eksisterende data.
