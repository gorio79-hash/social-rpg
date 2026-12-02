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

## 4. Le quattro fasi
1. **Regole**: la classe decide le regole di tutto il social.
2. **Costruzione**: ogni gruppo crea la propria pagina e i primi post, visibili solo al gruppo.
3. **Interazione**: le pagine si aprono; tutti visitano, commentano, reagiscono, segnalano.
4. **Riflessione**: report e discussione.

Il passaggio fra le fasi lo guida **chi conduce** dal suo pannello.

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

## 10. Minorenni e privacy
- Niente foto vere né nomi reali: solo **post-card** (testo su sfondo, emoji, sticker) e soprannomi.
- Nessun dato personale.
- Cancellazione dei dati della classe a fine laboratorio, dopo aver scaricato il report.
- Da verificare con la scuola: informativa e consensi; rete o hotspot.

## 11. Tecnica
- File HTML singoli: `index.html` (studenti), `conduttore.html` (pannello), copia di prova.
- Supabase, progetto «Escape 2.0», tabelle con prefisso `social_`, chiuse con RLS e usate tramite funzioni `security definer`; codice classe per ogni laboratorio.
- Parola dei conduttori controllata da Supabase con `sha256(sale + parola)`.

## 12. Primo passo in corso
**Bozza visiva cliccabile** `socialrpg-prova.html`: un solo dispositivo, senza Supabase, con menu per saltare fra le fasi, gruppi di esempio, i tre contenitori (spazio social, pagina di gruppo, feed), editor di post-card, catalogo delle regole con interruttori funzionanti e pulsante «cambia profilo».
