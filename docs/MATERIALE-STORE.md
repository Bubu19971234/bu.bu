# Materiale per App Store e Google Play (30/11/2026)

Tutto ciò che va copiato nelle schede. Le immagini sono nel pacchetto `AI-Som-materiale-store.zip`.

> Gli indirizzi qui sotto usano `app.ai-som.it`. Finché il record DNS non è attivo, al suo posto funziona `ai-som-saas.vercel.app`.

## 1. Immagini

| File | Dove va | Misura |
|---|---|---|
| `iphone-6.9-*.png` (6) | App Store, iPhone 6,9" | 1320×2868 |
| `ipad-13-*.png` (6) | App Store, iPad 13" | 2064×2752 |
| `android-*.png` (6) | Google Play, telefono | 1236×2196 |
| `grafica/google-play-immagine-in-evidenza-1024x500.png` | Google Play, immagine in evidenza | 1024×500 |
| `grafica/icona-512.png` | Google Play, icona | 512×512 |
| `grafica/icona-1024.png` | App Store, icona (se richiesta a parte) | 1024×1024 |

Ordine consigliato delle schermate: 5 (vino consigliato), 4 (menù del cliente), 1 (home), 2 (menù), 3 (carta), 6 (QR).

Nelle schermate non compaiono prezzi dell'abbonamento né inviti all'acquisto, come nell'app.

## 2. Testi della scheda

| Campo | Testo |
|---|---|
| Nome | AI Som |
| Sottotitolo (Apple, max 30) | Menù digitale e sommelier AI |
| Descrizione breve (Google, max 80) | Menù digitale, carta dei vini e sommelier AI per il tuo locale. |
| Parole chiave (Apple, max 100) | menù digitale,carta vini,sommelier,ristorante,QR menù,allergeni,abbinamento vino,enoteca,bar |
| Testo promozionale (Apple, max 170) | Il menù del tuo locale in 8 lingue, con un sommelier che consiglia i vini della tua carta. I clienti inquadrano il QR: non installano nulla. |
| Categoria | Apple: Food & Drink, secondaria Business. Google: Affari (Business) |
| Prezzo | Gratuita. Nessun acquisto in app |

**Descrizione (Apple e Google):**

```
AI Som è lo strumento per ristoranti, enoteche e bar che vogliono un menù digitale curato e un sommelier sempre presente in sala.

COSA FA
• Carica il menù da PDF, foto o dal tuo sito: l'intelligenza artificiale lo legge e lo ordina per te.
• Gli allergeni li confermi tu, dopo averli controllati: non vengono mai dedotti.
• I clienti inquadrano il QR, scelgono i piatti e, se vogliono, ricevono il consiglio sul vino dalla tua carta, in pochi secondi e in 8 lingue.
• Bartender: cocktail e birre consigliati in base ai gusti del cliente.
• Vedi cosa cercano i clienti e quali vini scelgono.
• QR da stampare per ogni tavolo, oppure un tablet fisso al banco.

PER CHI È
L'app è riservata ai titolari e ai gestori dei locali. I clienti del locale non installano nulla: aprono il menù dal QR.

ACCOUNT
Per usare l'app serve un account AI Som, che si crea dal sito. L'app non vende abbonamenti.

I consigli sono generati da un'intelligenza artificiale e possono contenere errori: per allergie e intolleranze vale sempre quanto conferma il personale del locale.
```

## 3. Indirizzi

| Campo | Indirizzo |
|---|---|
| Sito di marketing | https://www.ai-som.it |
| Assistenza | https://app.ai-som.it/assistenza |
| Privacy | https://app.ai-som.it/privacy |
| Termini | https://app.ai-som.it/termini |
| Cancellazione dell'account (Google la chiede) | https://app.ai-som.it/elimina-account |
| Email di contatto | info@ai-som.it |

## 4. Privacy dell'app (Apple) e Sicurezza dei dati (Google)

Risposte basate su ciò che l'app fa davvero, verificato sul codice il 30/11/2026.

| Domanda | Risposta |
|---|---|
| L'app raccoglie dati? | Sì |
| Tracciamento a fini pubblicitari | No. Nessuno strumento di analisi o di pubblicità nell'app |
| Dati venduti a terzi | No |
| Dati cifrati in transito | Sì |
| L'utente può chiedere la cancellazione | Sì, dall'app («Altro» → «Cancella account») e dalla pagina `/elimina-account` |

**Dati raccolti, tutti collegati all'account e usati solo per far funzionare l'app:**

| Tipo (nomi usati dagli store) | Cosa | Obbligatorio |
|---|---|---|
| Informazioni di contatto: email | Email dell'account | Sì |
| Informazioni di contatto: nome | Nome del locale | Sì |
| Informazioni di contatto: indirizzo, telefono | Anagrafica del locale, se inserita | No |
| Contenuti dell'utente: foto | Foto del menù scattate per la lettura | No |
| Contenuti dell'utente: altri contenuti | Menù, carta, prezzi, allergeni, documenti caricati | Sì |
| Identificativi: ID utente | Identificativo dell'account | Sì |
| Dati di utilizzo: interazioni con il prodotto | Conteggi d'uso per i limiti del piano | Sì |

**Non raccolti:** posizione, contatti, cronologia di navigazione, dati sanitari, dati finanziari (i pagamenti avvengono sul sito, tramite Stripe), identificativi del dispositivo, dati diagnostici.

**Elaborazione da parte di terzi da dichiarare:** i contenuti caricati (menù, foto) sono inviati al fornitore dell'intelligenza artificiale (Anthropic) per essere letti; non sono usati per addestrare i modelli.

**Permessi del dispositivo:** fotocamera e libreria foto, solo per fotografare o scegliere le pagine del menù.

## 5. Classificazione dei contenuti

| Domanda | Risposta |
|---|---|
| Violenza, contenuti sessuali, linguaggio volgare, gioco d'azzardo | No |
| Riferimenti ad alcol, tabacco o droghe | Sì: riferimenti ad alcolici (carta dei vini, consigli). Apple: «poco frequenti/moderati». Nessuna vendita di alcolici nell'app |
| Contenuti generati dagli utenti condivisi tra utenti | No |
| Contenuti generati dall'intelligenza artificiale | Sì: testi dei consigli. C'è la funzione «Segnala» |
| Pubblico di riferimento | Adulti (18+): professionisti della ristorazione |
| Pubblicità | No |

## 6. Note per il revisore

```
AI Som è uno strumento professionale per titolari di ristoranti, enoteche e bar: serve a gestire il menù digitale e la carta dei vini del proprio locale.

ACCOUNT DIMOSTRATIVO
Email: [dal file AI-Som-locale-dimostrativo.txt]
Password: [dal file AI-Som-locale-dimostrativo.txt]
L'account apre un locale dimostrativo già configurato («Kintsugi Bistrot»).

COME PROVARLA
1. Accedi con l'account dimostrativo.
2. Home: statistiche del locale. Menù: piatti e allergeni. Carta: vini e drink.
3. «Altro» → «QR e iPad»: il QR che i clienti del locale inquadrano.
4. Per vedere ciò che vedono i clienti: Menù → «Anteprima». Scegli due piatti e premi «Che vino ci abbino?».

ACQUISTI
L'app non contiene acquisti, prezzi dell'abbonamento né link a pagamenti. Il servizio è venduto alle imprese sul sito; l'app è lo strumento con cui i clienti già abbonati gestiscono il proprio locale.

INTELLIGENZA ARTIFICIALE
I consigli sono generati da un'intelligenza artificiale e sono sempre indicati come tali. Ogni consiglio ha il pulsante «Segnala». Gli allergeni non sono mai dedotti dall'AI: li conferma il titolare.

CANCELLAZIONE DELL'ACCOUNT
«Altro» → «Cancella account», oppure https://app.ai-som.it/elimina-account
```

Le credenziali vanno scritte solo nel campo riservato al revisore, mai nella scheda pubblica.

## 7. Prima dell'invio
- `app.ai-som.it` attivo e impostato nell'app (vedi `STATO-E-COSA-MANCA.md`).
- Schermata 1 (home) da rifare dopo il cambio di dominio: mostra l'indirizzo del locale.
- Apple: app creata in App Store Connect e prima versione arrivata su TestFlight.
- Google: account approvato e app creata in Play Console.
