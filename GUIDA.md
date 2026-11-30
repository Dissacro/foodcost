# Food Cost – guida per provarla e pubblicarla

App gratuita di Food & Beverage Consulting per calcolare food cost, margini e prezzo giusto dei piatti. Funziona offline, senza account e senza server: i dati restano sul telefono di chi la usa.

## Cosa c'è in questa cartella

| Cartella | Cosa contiene |
|---|---|
| `www/` | L'app vera e propria (una pagina web). È la stessa per web, iPhone e Android. |
| `android/` | Progetto Android, pronto per Google Play. |
| `ios/` | Progetto iPhone, pronto per Xcode e App Store. |
| `store/` | Icone, screenshot, immagine in evidenza e testi della scheda (`scheda-store.md`). |
| `.github/workflows/` | Automazioni GitHub: pubblicano la versione web e costruiscono l'app Android a ogni modifica. |

## 1. Provarla subito (versione web)

Indirizzo: **https://dissacro.github.io/foodcost/** (attivo dopo il passo 2).

- **iPhone:** apri il link con Safari → Condividi → "Aggiungi alla schermata Home".
- **Android:** apri il link con Chrome → menu ⋮ → "Installa app".

Dopo l'installazione ha la sua icona, si apre a tutto schermo e funziona anche senza internet. Questa versione si può già dare ai clienti, senza aspettare gli store.

## 2. Repository GitHub (una volta sola, 2 minuti)

1. Vai su https://github.com/new
2. Nome: `foodcost` · Visibilità: **Public** (GitHub Pages gratis richiede un repo pubblico) · niente README.
3. Crea il repository e avvisa Claude: carica i file, attiva la pagina web e la build Android.

## 3. Provare l'app Android vera (senza Google Play)

Ogni volta che il codice cambia, GitHub costruisce un file `.apk` di prova e lo pubblica qui:
**https://github.com/Dissacro/foodcost/releases/tag/prova-android** → tocca `FoodCost-prova.apk`.
Aprilo dal telefono Android e installalo (Android chiede di permettere l'installazione da fonti sconosciute). Il link si può girare anche ai tester.

## 4. Google Play (25 $ una tantum)

Cose che puoi fare solo tu:
1. Crea l'account sviluppatore: https://play.google.com/console/signup (25 $, documento d'identità). Come nome sviluppatore usa "Food & Beverage Consulting".
2. **Attenzione:** per gli account personali nuovi Google chiede un **test chiuso con almeno 12 tester per 14 giorni** prima di poter pubblicare. Servono 12 persone con Android (clienti, amici, colleghi) che installino l'app di test. Con un account "organizzazione" (serve partita IVA e numero D-U-N-S) questo obbligo non c'è.
3. Crea l'app: nome "Food Cost – Margini del menu", lingua italiano, App, Gratis.
4. Carica il file `.aab` firmato: GitHub → Actions → "Build Android" → **foodcost-google-play-aab**. Prima vanno inseriti una volta i dati della chiave di firma in GitHub → Settings → Secrets and variables → Actions (`ANDROID_KEYSTORE_B64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`): Claude ti guida. La chiave è nella cartella `firma-android` del progetto: **non perderla e non condividerla**.
5. Compila la scheda con i testi di `store/scheda-store.md` e le immagini di `store/`.
6. Invia in revisione (di solito 1–7 giorni).

## 5. App Store (99 $ l'anno)

Cose che puoi fare solo tu:
1. Iscriviti all'Apple Developer Program: https://developer.apple.com/programs/enroll/ (99 $/anno, con il tuo Apple ID e verifica identità; approvazione in 1–2 giorni).
2. Sul MacBook installa **Xcode** (gratis, App Store del Mac, circa 15 GB) e **Node.js** (https://nodejs.org, versione LTS, installer .pkg: non serve Homebrew).
3. Scarica il repository `foodcost` con GitHub Desktop.
4. Apri il Terminale nella cartella e lancia:
   ```
   npm install
   npx cap sync ios
   npx cap open ios
   ```
5. In Xcode: seleziona il progetto "App" → **Signing & Capabilities** → Team: il tuo account sviluppatore.
6. Menu **Product → Archive**, poi **Distribute App → App Store Connect → Upload**.
7. Su https://appstoreconnect.apple.com crea l'app (ID `com.foodbeverageconsulting.foodcost`), compila la scheda con `store/scheda-store.md`, carica gli screenshot di `store/screenshots/iphone/` e invia in revisione (1–3 giorni).

Claude può guidarti passo passo mentre lo fai.

**Rischio da conoscere:** Apple a volte rifiuta app considerate "troppo semplici" (regola 4.2). Questa ha funzioni reali, lavora offline e non è un sito impacchettato, quindi ha buone probabilità. Se la rifiutassero, si aggiungono funzioni (es. foto del piatto, PDF del report) e si ripresenta.

## Carico merce dalla foto della bolla

- Nella home o nel Magazzino tocca **Bolla**, poi **Scatta una foto** oppure **Scegli una foto già fatta**.
- L'app legge sul telefono, senza server e anche senza internet: fornitore, **partita IVA**, data e numero del DDT, articoli, quantità, unità e prezzi. Se la bolla riporta solo l'importo della riga, il prezzo unitario è importo ÷ quantità (già al netto degli sconti).
- **Fornitore = partita IVA.** Se la P.IVA letta è già in archivio, la bolla va a quel fornitore anche se il nome è scritto in modo diverso. Non si possono avere due fornitori con lo stesso nome o la stessa P.IVA. All'apertura l'app unisce da sola i doppioni già presenti, con tutti i loro articoli, carichi e ordini.
- In **Altro → Impostazioni** inserisci la **partita IVA del locale**, così l'app non la scambia per quella del fornitore.
- Nella schermata di controllo vedi per ogni articolo la giacenza prima → dopo e il valore caricato. Puoi correggere quantità, prezzi, nomi e unità dei nuovi articoli. Se l'unità della bolla (es. cartoni) è diversa da quella dell'articolo, compare un avviso.
- Toccando **Registra carico** giacenze, prezzi e valore del magazzino si aggiornano.
- Per risultati migliori: foto dritta, ben illuminata, con la tabella degli articoli tutta visibile. È una funzione Pro (inclusa nella prova di 14 giorni).

## Aggiornare l'app

Le modifiche si fanno in `www/`. Su GitHub la versione web si aggiorna da sola. Per gli store: aumenta il numero di versione (Android: `versionCode` in `android/app/build.gradle`; iPhone: "Version" in Xcode), ricostruisci e ricarica.

## Dipende da Claude?

No. L'app gira tutta sul telefono. La versione web è ospitata gratis su GitHub, nel tuo account. Le versioni store sono tue, sui tuoi account Apple e Google. Claude serve solo per modificarla.

## Collegamento con Instagram

- In alto a destra nell'app c'è l'icona Instagram che apre il profilo @foodbeverageconsulting.
- In ogni schermata principale ci sono "Richiedi la consulenza" (apre i DM) e "Seguici su Instagram" / "Condividi l'app".
- "Condividi l'app" manda il link `https://dissacro.github.io/foodcost/?ref=condividi` su WhatsApp, Instagram, email.
- **Link da mettere nella bio Instagram:** `https://dissacro.github.io/foodcost/?utm_source=instagram&utm_medium=bio&utm_campaign=foodcost`
- **Link per le storie / post:** `https://dissacro.github.io/foodcost/?utm_source=instagram&utm_medium=storie&utm_campaign=foodcost`
- Nota: i parametri servono a distinguere da dove arrivano le persone, ma per contarle serve uno strumento di statistiche. Ora l'app non ne ha (scelta privacy: zero tracciamento). Instagram mostra comunque i clic sul link della bio negli Insight del profilo.

## Vendere la licenza Pro

- **Gratis per sempre:** ricette (fino a 10) e calcolo del food cost.
- **Prova gratuita:** 14 giorni di gestionale completo dal primo utilizzo.
- **Pro (149 € all'anno per locale, prezzo modificabile):** ricette illimitate, magazzino, inventario, fornitori, ordini, report ed export.
- Il cliente chiede la licenza dall'app (pulsante che apre i DM di @foodbeverageconsulting, parola chiave **LICENZA**).
- Tu incassi (bonifico, PayPal, Satispay) e generi il codice con **genera-licenze.html** (cartella `app-foodcost-licenze` del progetto: aprilo con Chrome o Safari sul Mac). Ti prepara il messaggio con link di attivazione e codice, da incollare su WhatsApp o Instagram.
- Il codice è firmato: non si può falsificare né modificare la scadenza. Funziona senza server e senza internet.
- **Attenzione:** `genera-licenze.html` e `lic-priv.json` contengono la chiave segreta. Non pubblicarli e non inviarli a nessuno. Se li perdi non puoi più creare licenze valide per le app già installate.
- **Store:** Apple e Google chiedono di vendere le funzioni digitali con il loro sistema di pagamento in-app (trattengono il 15%). Le licenze con codice vanno bene per la versione web e l'APK; per le versioni negli store va aggiunto l'acquisto in-app prima della pubblicazione.
