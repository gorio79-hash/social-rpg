# SocialRPG — Decisioni
*Laboratorio per classi delle scuole superiori su social, cyberbullismo e lavoro di gruppo. Documento aggiornato al 1° dicembre 2026.*

Riferimento completo: documento di passaggio «Social simulato» (1° dicembre 2026).

---

## 1. Nome
- Laboratorio e piattaforma: **SocialRPG**, per l'idea di simulazione e di gioco di ruolo.
- Repository GitHub: `gorio79-hash/social-rpg`.

## 2. Classe e gruppi
- Classi fino a **25–30 studenti**.
- **5–6 gruppi** da **massimo 6** persone.

## 3. Chi agisce: modello «misto»
- **Fase 2, Costruzione**: agisce **il gruppo**. Un dispositivo per gruppo; la pagina e i post si scrivono insieme.
- **Fase 3, Interazione**: agiscono **i singoli**, ognuno con un **soprannome** inventato (mai il nome vero). Like, commenti, segnalazioni e anonimato diventano individuali.
- **Niente cellulari personali**: la circolare MIM n. 3392 del 16 giugno 2025 vieta l'uso del cellulare alle superiori anche a fini didattici, mentre tablet e pc sono ammessi. Quindi:
  - il profilo individuale funziona da **qualsiasi dispositivo** (pc del laboratorio di informatica, tablet della scuola);
  - sul tablet del gruppo c'è il pulsante **«cambia profilo»**, per usarlo a turno.

## 4. Sezioni e fasi (aggiornato il 2 dicembre 2026)
Per gli studenti ci sono solo due sezioni, senza indicatori di fase: l'interfaccia deve restare pulita e poco confusiva.
1. **Regole** (ingresso + scelta delle regole). Quando chi conduce la chiude, non si torna più lì.
2. **Social**: ogni gruppo costruisce la propria pagina e per ogni post sceglie **«🔒 solo il nostro gruppo»** (bozza) oppure **«🌍 tutti»**. Le altre pagine mostrano solo i post pubblici.
   - **Interazione** (mi piace, commenti, segnalazioni, condivisioni, follow): chi conduce la accende quando vuole, anche già durante la costruzione.
3. **Riflessione**: report, visibile a chi conduce.

**Regia di chi conduce** (2 dicembre 2026): nella schermata iniziale, sotto «Entra», c'è «🎬 Entra come conduttore». Chiede la parola dei conduttori e apre una pagina di regia al posto del soprannome, con tre passi in ordine:
1. Regole: «a voce» o «con il voto», imposta le regole o chiude la votazione, poi «Chiudi le regole e apri il social»;
2. Social: interruttore «Interazione», «Guarda il social» (vista conduttore: vede tutto e può nascondere), Moderazione, «Chiudi il social e passa alla riflessione»;
3. Riflessione: report, stampa, nuovo giro.
In alto alcuni numeri dal vivo (persone entrate, post, segnalazioni, da moderare). Con le regole «a voce» gli studenti le vedono ma non possono cambiarle; a social chiuso vedono una schermata di fine.

## 5. Come si decidono le regole
- **Chi conduce sceglie per ogni classe**:
  - **a voce**: la classe discute, chi conduce imposta dal pannello;
  - **con un voto nella piattaforma**: proposte, voto, soglia di maggioranza.
- A ogni regola corrisponde uno **strumento reale** che la fa rispettare (catalogo «regola → strumento»).
- Le regole libere scritte dalla classe si fanno rispettare con strumenti «umani»: elenco visibile, «segnala», moderazione, conseguenze decise dalla classe.
- Ogni regola ha un **ambito** (social o pagina): le regole di pagina restano un'ipotesi, ma i dati sono già pronti per accoglierle.

## 6. Moderazione
- **La decide la classe**: è una voce del catalogo delle regole (chi conduce / un gruppo a rotazione / tutti tramite segnalazioni).
- **Rete di sicurezza fissa**: chi conduce può **sempre** nascondere qualsiasi contenuto in tempo reale. Questo potere non si mette ai voti.

## 7. I «giri»
- Una classe può rifare il social con **regole aggiornate**: Giro 1, Giro 2…
- Il report **confronta i giri**: che cosa è cambiato cambiando le regole.
- Utile soprattutto con due incontri: il secondo incontro può essere il Giro 2.

## 8. Tempi
- Un incontro da **2 ore**, oppure **due incontri da 1,5–2 ore**.
- La divisione fra le fasi si decide dopo le prime prove.

## 9. Imprevisti di chi conduce
- **Nella versione 2**: profilo falso, commento offensivo, screenshot fuori contesto, trend.
- I dati sono pensati da subito per accoglierli (tabella degli eventi del conduttore).

## 10. Contenuti dei post, minorenni e privacy (aggiornato il 2 dicembre 2026)
- **Massima libertà di contenuto**: quattro tipi di post.
  - **Card**: testo su sfondo con sticker;
  - **Foto**: dal dispositivo (galleria o fotocamera) oppure da un link di un'immagine trovata online; ridotta automaticamente a circa 1000 px;
  - **Video**: link YouTube, visibile dentro il post;
  - **Link**: qualsiasi piattaforma (TikTok, Instagram, Spotify, siti), come scheda che si apre a parte.
- Le foto e i link sono **regole del catalogo**, con impostazione iniziale «sì»: «Foto e immagini», «Video e link», «Foto con persone riconoscibili» (nessun controllo / solo con il loro consenso: domanda obbligatoria prima di pubblicare).
- **Uso dei cellulari**: da discutere di volta in volta con la dirigenza scolastica.
- Soprannomi inventati, nessun dato personale.
- Nel report: **miniature** delle foto e dei video segnalati, filtrati o nascosti.
- Versione definitiva: le foto vanno nello spazio file di Supabase e si cancellano con i dati della classe.
- Cancellazione dei dati della classe a fine laboratorio, dopo aver scaricato il report.
- Da verificare con la scuola: informativa e consensi; rete o hotspot.

## 11. Tecnica
- File HTML singoli: `index.html` (studenti), `conduttore.html` (pannello), copia di prova.
- Supabase, progetto «Escape 2.0», tabelle con prefisso `social_`, chiuse con RLS e usate tramite funzioni `security definer`; codice classe per ogni laboratorio.
- Parola dei conduttori: **la stessa del Castello**, controllata da Supabase con la funzione `social_parola_ok` (creata il 2 dicembre 2026, `sha256(sale + parola normalizzata)`, solo verifica). Nella bozza la chiede «Entra come conduttore»; resta valida finché la scheda è aperta.
- Foto: spazio file (bucket) di Supabase dedicato, da creare con le tabelle.
- **Parola d'accesso del laboratorio** all'apertura di `index.html` (come nel Castello): nel file c'è solo l'impronta SHA-256 con il sale `socialrpg-accesso:`, mai la parola. Resta valida finché la scheda è aperta. La parola la conosce chi conduce (non è scritta qui perché il repository è pubblico).

## 12. Stato del lavoro
- **Bozza cliccabile** `socialrpg-prova.html` (copiata anche in `index.html`): un solo dispositivo, senza Supabase. Versione 2 del 2 dicembre 2026: sezioni Regole/Social, interfaccia pulita, post pubblici o «solo voi», interazione attivabile, foto/video/link, nuove regole sulle immagini.
- Prossimo passo: tempo reale con Supabase (tabelle `social_` + spazio file per le foto) e `conduttore.html`.
