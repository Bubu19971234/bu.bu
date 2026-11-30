# AI Som: stato al 27/11/2026 (sera)

## Fatto oggi
- **Regole di sicurezza del database:** applicate e verificate con tre attacchi di prova, tutti respinti.
- **Richieste del legale:** allergie non inviate al fornitore dell'AI, IP mai in chiaro, doppia accettazione dei termini (anche al pagamento diretto), esportazione dei dati, regime forfettario.
- **Testi legali:** pubblicati su `/privacy`, `/termini`, `/accordo-dati` con i dati del Registro Imprese (sorgenti in `ai-som-saas/content/legale`).
- **Pagina menù per iPad:** sezioni a sinistra, piatti su due colonne.
- **Pulizia:** cancellati 8 locali di prova e 8 account; restano «Da Marco», «Locale di prova» e il dimostrativo «Kintsugi Bistrot» (`/locale/kintsugi-bistrot-demo`), attivo, tradotto in 8 lingue, con bartender.

## Prova dal vero con il menù Orfeo (27/11, sera)
Menù reale di una pizzeria: pieghevole a nove colonne, 121 piatti e 43 bevande. Lettura in 59 s, nessun prezzo sbagliato, allergeni non inventati.
- **Corretto e pubblicato:** traduzione sei piatti alla volta e automatica dopo l'importazione (36 piatti in 28 s; prima 120 piatti in dieci minuti); ritraduzione automatica quando si corregge il testo di un piatto; logo ritagliato intero e mostrato più grande; «‹ Indietro» in tutte le schermate del pannello.
- **Verificato, già funzionante:** allergeni indicati con simboli e legenda in fondo (15 piatti su 15; un simbolo non in legenda viene segnalato, non indovinato). Restano da confermare piatto per piatto dal titolare.
- **Percorso del cliente rifatto e pubblicato:** il QR apre il menù (non più una domanda); carta dei vini sempre in vista; dopo il primo piatto due pulsanti affiancati, «Il tuo menù» e «Che vino ci abbino?»; il consiglio compare sotto il riepilogo solo se richiesto; il vino scelto entra nel riepilogo da mostrare al cameriere. Tolti dal menù numero del tavolo e persone: tornano con le comande.
- **Cambio lingua:** i titoli delle sezioni non venivano tradotti; ora sì, e i menù già importati si sistemano quando il titolare apre la pagina Menù.
- **Idea per dopo (non sviluppata):** comande dal tavolo che arrivano in cassa, come servizio superiore a circa 550 €/anno. Il codice esiste ma è in pausa; non è nei termini di servizio.
- **Da sistemare:** coperto e diritto di taglio non vengono letti né segnalati; «impasto gluten free» e i supplementi per l'impasto finiscono tra i piatti; «Freddi» e «Caldi» (sottotitoli) diventano descrizione del piatto.

## Lavori tecnici chiusi il 27/11 (tarda sera)
- **Prova gratuita aperta** in produzione (variabili `PROVA_APERTA` e `NEXT_PUBLIC_PROVA_APERTA` su Vercel; si richiude togliendole).
- **Lettura del menù:** coperto letto, confermato dal ristoratore e mostrato ai clienti; «diritto di taglio» e rimandi al personale non entrano nel menù; «Freddi/Caldi» diventano sezioni. Riprova sul menù Orfeo: 120 piatti, nessun prezzo cambiato.
- **Marginalità** resta in vendita (decisione del titolare) e ha lo stile del pannello AI Som, con guida iniziale in cinque passi.
- **Pannello:** Anagrafica, Abbinamenti e Grafica nel nuovo stile.
- **Copia del sito:** pulsante «Carta vini» nella barra, provato a 320 e 390 px.
- **Password minima** di Supabase portata da 6 a 8 caratteri.
- **Guide per gli store:** `GOOGLE-PLAY-E-APPLE-PASSI.md`.

### Da sapere
- **Limite di letture:** un locale abbonato ha 3 letture di menù o carta con l'AI al mese. Chi riprova più volte lo stesso menù lo raggiunge in fretta.
- **Termini di servizio:** descrivono solo AI Som. Marginalità (600 €/anno o 59 €/mese) e il piano unico (800 €/anno) vanno aggiunti dal legale: finché non ci sono, si vendono servizi che il contratto non descrive.
- **Non fatto:** file orfani nell'archivio (da qui non si possono cancellare in modo pulito) e spostamento del database in un progetto dedicato (lavoro grosso, nessuna urgenza).

## Prima dell'invio agli store (30/11)
- **Sito vetrina** (`www.ai-som.it`): mostrava AI Som a 350 €/anno o 35 €/mese «IVA esclusa». Ora 39,90/390, prezzi finali, e «Prova gratis» porta alla registrazione dell'app.
- **Termini e informativa versione 5:** aggiunti Marginalità (59/600) e il piano unico (800), i dati trattati con Marginalità e l'invio di fatture e bollette al fornitore dell'AI.
- **Indirizzo dell'app `app.ai-som.it`:** aggiunto al progetto dell'app su Vercel e agli indirizzi consentiti di Supabase. **Manca il record DNS su Register.it:** tipo CNAME, nome `app`, valore `7fd02500bd3b334f.vercel-dns-017.com.` Quando risponde: impostare `NEXT_PUBLIC_SITE_URL`, l'indirizzo principale di Supabase e quello aperto dalle app native, poi rifare la schermata Home per gli store.
- **Materiale per gli store:** `MATERIALE-STORE.md` e pacchetto con 18 schermate, icone e immagine in evidenza.

## Difetti dalla prova del titolare, corretti il 30/11
- **Cambio del menù:** caricando un menù diverso i piatti si aggiungevano in coda a quelli di prima (nel locale di prova: 121 + 47), e il cliente vedeva ancora il vecchio. Ora si sceglie «Sostituisci» (predefinito) o «Aggiungi», per piatti e bevande; il vecchio si cancella solo dopo il salvataggio del nuovo. La schermata dice quante letture restano nel mese (3 al mese).
- **Allergeni tutti insieme:** «Conferma tutti insieme» con avviso, elenco e dichiarazione di responsabilità. I piatti senza allergeni indicati entrano solo con una spunta a parte. Termini versione 6, articolo 10.
- **Non fatto:** non c'è una colonna che distingua nel registro la conferma singola da quella di gruppo (si riconosce dall'orario uguale). Si può aggiungere con una piccola modifica al database.

## Ancora aperto
1. ~~Stripe~~ **Chiuso il 27/11:** pagamento reale funzionante dalla produzione.
   - Prodotto «AI Som – Abbonamento» con 39,90 €/mese (`aisom_mensile`) e 390 €/anno (`aisom_annuale`); i prezzi vecchi da 35 e 350 € sono archiviati.
   - Prova dal vero: pagamento da `/attiva`, locale attivato dal webhook, account creato, email con il link per la password arrivata, accettazione dei termini v4 e delle clausole registrata. Nessun errore nei registri di Vercel.
   - Codice FONDATORI: 10 € di sconto per 12 mesi, limitato al prodotto (Stripe non consente di limitarlo a un singolo prezzo), 20 utilizzi.
   - Pagina `/attiva` corretta dopo la prova: mostrava l'annuale preselezionato, Marginalità e il piano unico. Ora propone solo AI Som, mensile (preselezionato) e annuale affiancati. Marginalità e piano unico restano raggiungibili solo con `?piano=margini` o `?piano=combo`.
   - **Da decidere:** Marginalità (600 €/anno, 59 €/mese) e piano unico (800 €/anno) sono ancora acquistabili, ma i termini v4 descrivono solo AI Som. O si tolgono dalla vendita o si fanno aggiungere ai termini.
   - Da fare: chiudere l'abbonamento del locale usato per la prova, se era solo una prova; provare «Abbonamento e fatture» (portale) dal pannello.
2. ~~Piano di Vercel~~ **Chiuso:** il piano è Pro (confermato dal titolare il 27/11). L'accordo sul trattamento dei dati di Vercel si applica e l'uso commerciale è consentito. I registri tecnici durano un giorno: il testo dell'informativa lo copre già.
3. **Visura del 28/04/2026 (documento T 649033801): dati dei testi legali confermati.** Denominazione, sede, partita IVA, REA PT-614875 e PEC oluvida@pec.it coincidono con quanto pubblicato: nessuna modifica ai testi.
   - **Attività registrate:** grafica di pagine web (74.12.01, prevalente dal 05/05/2025), campagne di marketing e servizi pubblicitari (73.11.02), commercio su internet di cosmetici (47.75.00).
   - **Da chiedere al commercialista:** nessuno dei tre codici descrive la vendita di un software in abbonamento. Valutare l'aggiunta di un codice per software o servizi informatici prima di fatturare gli abbonamenti, anche per il coefficiente del forfettario.
   - **Regime forfettario (RF19)** e invio allo SdI tramite intermediario confermati dalla fattura n. 17 del 07/07/2026.
4. ~~Prova gratuita~~ **Aperta il 27/11.**
5. **Apple:** account attivo. Mancano i 4 segreti su GitHub per TestFlight (`GOOGLE-PLAY-E-APPLE-PASSI.md`, sezione 2).
6. **Google Play:** account da aprire come organizzazione con il D-U-N-S 507652847 (`GOOGLE-PLAY-E-APPLE-PASSI.md`, sezione 1).
7. **Database condiviso:** il progetto Supabase si chiama «check-in» e ospita anche un'altra applicazione. Funziona, ma per AI Som sarebbe più pulito un progetto dedicato.
8. **File orfani:** 3 file della copia del sito di un locale di prova cancellato restano nell'archivio `menu-clones`.
9. **Token da revocare a lavori finiti:** Supabase, Clarity e (quando inserita) Stripe, nell'ambiente «Predefinito».

---

## Storico: stato del 26/11/2026

### AI Som: stato e cosa manca (26/11/2026, dopo il controllo di sicurezza e il test d'uso)

## 1. Verificato oggi

| Cosa | Esito |
|---|---|
| Tentativi di attacco sul sito di produzione | 12 su 12 respinti |
| Percorso completo da ristoratore nuovo (telefono simulato) | registrazione → lettura PDF in 22–24 s → salvataggio → allergeni → schede dei vini → consiglio in 2,0 s → QR → cancellazione dell'account |
| Bartender visto dal titolare in prova | domanda «Cosa vuoi bere?», consiglio in 2,5 s |
| Home: riga «allergeni da confermare» | visibile dopo 2,8 s |
| Una sola prova gratuita per account | secondo locale → lettura del menù rifiutata |
| Cancellazione dell'account con abbonamento | 7 test automatici (disdetta Stripe prima; se Stripe non risponde non si cancella nulla) |
| Test automatici | 217 superati |

## 2. Bloccanti: senza questi non si può vendere

1. **Stripe non ancora in modalità reale.**
   - I prezzi nuovi (39,90 e 390) esistono solo in modalità di prova, nell'account condiviso con gli altri siti. In produzione il pagamento resta **chiuso**: il sito vede ancora i prezzi vecchi (35 e 350) e non apre il checkout se l'importo non coincide con il listino.
   - Da fare: account Stripe nuovo solo per AI Som, configurato con il prompt di `STORE-STRIPE-DUNS.md` (sezione 1), poi le due chiavi su Vercel e una prova reale a 0 € con il codice sconto.
   - Stripe Tax spento finché il commercialista non conferma il regime (forfettario o ordinario).
   - In produzione: prezzi trovati per lookup key (niente ID da copiare su Vercel), checkout in italiano con partita IVA, voce «Abbonamento e fatture» nel pannello, locale acceso durante i tentativi di pagamento.
2. **Testi legali.** `NEXT_PUBLIC_PRIVACY_URL` e `NEXT_PUBLIC_TERMINI_URL` non sono impostate: alla registrazione si accettano termini che non si possono leggere. Servono i testi approvati dall'avvocato, pubblicati, e i due link su Vercel.
3. **Prova gratuita chiusa.** `PROVA_APERTA` e `NEXT_PUBLIC_PROVA_APERTA` non sono impostate: in produzione nessuno può registrarsi da solo. È voluto finché non ci sono i testi legali; poi vanno messe a `1`.
4. **Fattura elettronica (SdI).** Stripe non la invia: serve un collegamento (Fatture in Cloud, A-Cube…) e la conferma del commercialista sull'IVA. `STRIPE_TAX` non è impostata.
5. **Regole del database da applicare** (`supabase-sicurezza-2026-11-26.sql` nel repository dell'app, punti 2–4). Il controllo automatico ha bloccato l'esecuzione da qui: vanno incollate nell'editor SQL di Supabase. Finché non si applicano:
   - un utente può ancora creare righe «locale» scrivendo direttamente nel database (senza quota di AI, ma sporca i dati);
   - il titolare può scrivere i vini direttamente, saltando il limite del piano;
   - il titolare può riscrivere la data del proprio consenso ai termini.

## 3. Per pubblicare sugli store

1. Apple Developer Program: **fatto** il 26/11/2026 (come persona). Google Play Console: da aprire, dopo la risposta sul D-U-N-S (`STORE-STRIPE-DUNS.md`, sezioni 3 e 3-bis).
2. Compilazione: **automatica su GitHub**, senza Mac (iOS verso TestFlight, Android APK e pacchetto per Play). Dettagli in `APP-STORE-PRONTEZZA.md`.
3. Prova su telefoni veri: finora tutto è stato provato su telefoni simulati.
4. Icona e schermata di avvio: **fatte**. Screenshot definitivi a ridosso dell'invio.
5. Scheda privacy (App Store) e Data safety (Google Play); classificazione per età (alcolici).
6. Account di prova per i revisori.
7. Notifiche (segnalazioni dei clienti, menù pronto): servono la chiave APNs di Apple e un progetto Firebase.
8. Google Play, account personale: test chiuso con 12 tester per 14 giorni.

## 4. Da completare nel prodotto

- **Grafica:** fatte Home, accesso, barra in basso, Altro, Menù, Carta, Clienti, QR e configurazione guidata. Mancano la modalità iPad a due colonne per il cliente e le rifiniture delle schermate secondarie (Abbinamenti, Grafica, Card, Anagrafica).
- **Accesso con Google e Apple:** codice pronto e spento; mancano le chiavi (`ACCESSO-GOOGLE-APPLE.md`). Nell'app servirà la versione nativa e la revoca Apple alla cancellazione dell'account.
- **Dominio:** il sito gira su `ai-som-saas.vercel.app`. Per usare `ai-som.it` va collegato il dominio a Vercel, impostato `NEXT_PUBLIC_SITE_URL` e aggiornato l'elenco degli indirizzi consentiti in Supabase.
- **Scheda «Marginalità · Non incluso»:** nascosta nell'app, ancora visibile sul sito.
- **Menù lunghi:** la lettura resta 20–26 s; oltre i 3 MB di PDF o le 10 foto va caricato a pezzi.

## 5. Pulizia e manutenzione

- Locali di prova nel database (11, tutti di test tranne «Da Marco» e «Locale di prova»): da cancellare a test finiti, con conferma.
- Token di Supabase nell'ambiente «Predefinito»: da revocare a lavori finiti.
- `PROVA_AGENT_TOKEN` su Vercel è salvato come variabile leggibile: conviene ricrearlo come «sensitive».
- Password minima in Supabase: 6 caratteri (il nostro modulo ne chiede 8). Si alza a 8 da Authentication → Policies.
- Chiave segreta di «Accedi con Apple» (quando ci sarà): scade ogni 6 mesi.
