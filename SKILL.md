---
name: riassunto-studio
description: "Analizza e sintetizza articoli o studi scientifici in formato PDF, estraendo ed evidenziando i punti chiave come tipo di studio, premesse, metodi, caratteristiche dei pazienti, endpoint primari e secondari, trattamenti/farmaci e risultati principali. Attivala quando l'utente carica un PDF di uno studio clinico o chiede un riassunto strutturato di un articolo scientifico."
---
# Riassunto Studio Scientifico

Fornisci una sintesi accurata, strutturata e rigorosa di articoli scientifici e studi clinici (PDF o testo integrativo).

## Quando Usare Questa Skill
- L'utente carica o fa riferimento al PDF di uno studio scientifico o clinico.
- L'utente chiede di estrarre endpoint, metodi, risultati o dettagli sui farmaci/pazienti da una pubblicazione medica.

## Struttura del Report Output

Compila il riassunto seguendo questa struttura chiara ed esaustiva:

### 1. Scheda Generale dello Studio
- **Titolo dello Studio:** Titolo originale ed eventuale acronimo dello studio (es. TRIAL Name).
- **Tipo di Disegno / Studio:** (Es. Studio clinico controllato randomizzato in doppio cieco, studio di coorte prospettico, meta-analisi, ecc.).
- **Obiettivo / Premessa:** Breve contesto teorico e l'ipotesi di partenza dello studio.

### 2. Trattamento / Intervento (se applicabile)
- **Farmaco / Dispositivo / Intervento:** Nome della molecola/trattamento, dosaggio, via di somministrazione e posologia.
- **Braccio di Controllo / Comparatore:** Placebo, standard of care o farmaco di confronto.

### 3. Popolazione e Caratteristiche dei Pazienti
- **Dimensione del Campione ($N$):** Numero totale di pazienti arruolati e divisi nei vari bracci.
- **Criteri di Inclusione / Esclusione Principali:** Età, patologia target, stadio di malattia, comorbilità.
- **Caratteristiche Baseline dei Pazienti:** Età media, sesso (% donne/uomini), gravità clinica o biomarker rilevanti alla baseline.

### 4. Metodologia ed Endpoint
- **Endpoint Primario/i:** L'esito principale misurato dallo studio e relativo timing di valutazione.
- **Endpoint Secondari:** Principali esiti secondari di efficacia e sicurezza (safety/tolerability).
- **Follow-up:** Durata complessiva del monitoraggio.

### 5. Risultati Principali
- **Risultati sull'Endpoint Primario:** Dati statistici chiave (Hazard Ratio, Odds Ratio, $p$-value, intervalli di confidenza al 95%, riduzione del rischio assoluto/relativo).
- **Risultati sugli Endpoint Secondari:** Sintesi dei dati statistici rilevanti.
- **Profilo di Sicurezza / Eventi Avversi:** Frequenza ed entità dei principali eventi avversi emersi nei gruppi.

### 6. Conclusioni e Limiti dello Studio
- **Messaggio Chiave (Take-Home Message):** L'impatto clinico principale ed emerso dallo studio.
- **Limiti Dichiarati:** Eventuali bias, dimensioni ridotte del campione, follow-up breve o limiti metodologici.

## Linee Guida di Stile
- Mantieni un linguaggio medico-scientifico preciso e privo di ambiguità.
- Riporta sempre gli indicatori statistici pertinenti (es. HR, RR, $p$-value, 95% CI) se presenti nel testo.
- Se una sezione non è applicabile (es. farmaco in una survey epidemiologica), indicalo espressamente.
