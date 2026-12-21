# Miscelatori ceramici a regolazione fine

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md)

**Versione 0.1.1 · 20 dicembre 2026 · Proposta di ricerca aperta (non validata sperimentalmente)**

## 1. Obiettivo

Studiare materiali e trattamenti superficiali per i dischi scorrevoli di tenuta e regolazione delle cartucce ceramiche dei miscelatori monocomando, al fine di ottenere una regolazione più fine, progressiva e riproducibile della portata d'acqua e della temperatura. L'ipotesi centrale consiste nello studio della zirconia lucidata (ZrO₂) con rivestimento in carbonio simile al diamante (DLC), rispetto ad alternative pertinenti.

Una regolazione fine significa che un piccolo movimento intenzionale della leva produce una variazione piccola, prevedibile e riproducibile dell'acqua erogata, senza aderenza, scatti o variazioni involontarie. Una ridotta forza di azionamento non è sufficiente.

## 2. Stato delle conoscenze e ipotesi

Ziegler et al. (2023) [1](REFERENCES.md#ref-1) hanno studiato contatti in allumina rappresentativi delle cartucce dei miscelatori a diverse temperature e con vari lubrificanti. Il riassunto pubblicato segnala un compromesso fra attrito e usura: una maggiore scorrevolezza non implica una maggiore durata. Oerlikon Balzers (2022) [2](REFERENCES.md#ref-2) ha presentato il ta-C per dischi ceramici di tenuta dei rubinetti; una brochure non datata del produttore (documento HQ129EN, codice 1905) descrive il suo rivestimento commerciale ta-C BALINIT® MILUBIA per dischi di miscelatori e termostati e dichiara minore sforzo di azionamento, usura e depositi calcarei [5](REFERENCES.md#ref-5). Questi sono dati dichiarati dal fornitore, non una conferma indipendente.

Il progetto non rivendica quindi l'invenzione dei miscelatori a dischi ceramici scorrevoli né dei loro rivestimenti DLC. Il contributo proposto è un programma di ricerca comparativa sulla risoluzione riproducibile della regolazione e sull'ipotesi specifica della zirconia rivestita di DLC rispetto ad alternative pertinenti. Non si rivendicano superiorità, novità, libertà di attuazione brevettuale, certificazioni di sicurezza o prestazioni misurate; le fonti non dimostrano l'efficacia di questa combinazione.

| Candidato | Motivazione e questioni aperte |
|---|---|
| A — Allumina lucidata (Al₂O₃), senza rivestimento | Riferimento: determinare attrito, usura e perdite con un lubrificante appropriato. [1](REFERENCES.md#ref-1) |
| B — Zirconia lucidata (ZrO₂), senza rivestimento | Potenziale vantaggio di tenacità; verificare invecchiamento in acqua, finitura superficiale, attrito, usura e costo del grado scelto. [6](REFERENCES.md#ref-6) [11](REFERENCES.md#ref-11) |
| C — Carburo di silicio (SiC), senza rivestimento | Candidato per la resistenza all'usura; verificare attrito effettivo, fabbricabilità, tenuta e costo. [7](REFERENCES.md#ref-7) |
| D — Allumina + DLC | Separare l'effetto del rivestimento da quello del cambio di substrato ceramico. [2](REFERENCES.md#ref-2) [5](REFERENCES.md#ref-5) |
| E — Zirconia + DLC | Ipotesi principale: un rivestimento compatibile potrebbe ridurre l'attrito intermittente (stick-slip) mantenendo la tenuta; studiare adesione, detriti d'usura, tensioni residue e invecchiamento. |

Il DLC è una famiglia di materiali. [8](REFERENCES.md#ref-8) Documentare composizione (ad es. ta-C), spessore, metodo di deposizione, strato intermedio, superficie antagonista, grado del substrato, rugosità, planarità e tensioni residue. Provare coppie definite di dischi rivestiti/non rivestiti, senza generalizzare a ogni abbinamento. Confrontare strategie di lubrificazione compatibili con l'acqua potabile nelle stesse condizioni.

**H1:** Una coppia qualificata di dischi in zirconia rivestita di DLC potrebbe ridurre l'attrito di distacco e la differenza tra resistenza all'avvio e in movimento, consentendo movimenti riproducibili della leva più piccoli rispetto ad A.

**H2:** La geometria delle aperture e un'adeguata trasmissione dalla leva ai dischi potrebbero migliorare la risoluzione idraulica indipendentemente dal materiale.

**H3:** Ogni miglioramento deve durare dopo usura rappresentativa, esposizione alla chimica dell'acqua e inattività, senza compromettere tenuta, stabilità della regolazione o tutela della salute. La confutazione di un'ipotesi è un risultato valido.

## 3. Materiali e risoluzione idraulica

La coppia di materiali, il lubrificante, la planarità, il precarico e le guide determinano forza e continuità del movimento. La geometria delle aperture di acqua calda e fredda, la cinematica della leva, i giochi e le condizioni di alimentazione determinano la variazione di portata e miscelazione.

Precedente tecnico: la domanda di brevetto britannica pubblicata GB2108634A (Daniel Meylan, 1983) [9](REFERENCES.md#ref-9) descrive dischi ceramici con aperture interagenti e movimento relativo rotatorio e traslatorio per regolare portata e miscelazione. È una divulgazione tecnica, non una valutazione dei diritti brevettuali o una prova di prestazione.

Registrare le coordinate della leva x (apertura) e y (miscelazione), le portate di ingresso calda Qh e fredda Qc, e la temperatura di uscita T. Portata totale Q = Qh + Qc. Nella miscelazione ideale stazionaria, con proprietà dell'acqua comparabili e perdite termiche trascurabili, T ≈ (Qh·Th + Qc·Tc)/(Qh + Qc), per Q > 0. Misurare la temperatura effettiva di uscita. Questa espressione semplificata deriva dalla conservazione di massa ed energia in condizioni stazionarie; non è un risultato misurato né un modello di cartuccia di terzi.

Mappare Q(x,y) e T(x,y) con pressioni e temperature di ingresso controllate. Esaminare piccoli incrementi bidirezionali, sensibilità locale, accoppiamento delle regolazioni, isteresi e movimento involontario. Progettare aperture e meccanismo per ottenere un controllo utile a piccole portate e nell'intervallo termico desiderato, senza sacrificare la portata massima utile o la chiusura affidabile.

## 4. Protocollo sperimentale proposto

1. **Predefinire:** gradi ceramici, coppie di contatto, lubrificante, geometria, precarico, intervalli di pressione/temperatura, durezza e chimica dell'acqua, tolleranze, tempi di inattività, cicli di vita e margini di accettazione. Determinare la numerosità campionaria dalla variabilità di prove pilota; utilizzare più campioni fabbricati indipendentemente e randomizzare l'ordine delle prove. Documentare l'incertezza strumentale.
2. **Preselezionare i materiali:** a pressioni di contatto e velocità di scorrimento rappresentative, rilevare attrito di distacco e in movimento, stick-slip, usura, cambiamenti superficiali, adesione del rivestimento e detriti in condizioni umide e lubrificate rappresentative. Le prove su provini servono solo alla selezione preliminare.
3. **Isolare gli effetti dei materiali:** confrontare A–E in cartucce geometricamente equivalenti, con assemblaggio e lubrificazione controllati. Caratterizzare differenze inevitabili di planarità, rugosità o precarico.
4. **Ottimizzare separatamente la geometria:** confrontare forme delle aperture e rapporti di trasmissione con le coppie qualificate; usare la geometria originale come controllo.
5. **Provare cartucce complete:** su un banco idraulico isolato e strumentato, ripetere aperture/chiusure e regolazioni caldo/freddo, piccoli incrementi, inversioni di direzione, basse portate, diverse condizioni di alimentazione, lunghi periodi di inattività e cicli d'usura. Ripetere dopo invecchiamento con durezza dell'acqua ed esposizione chimica/ai detergenti rappresentative.
6. **Misurare e pubblicare:** coppia massima di distacco e coppia a movimento stabilizzato della leva (N·m), differenza, ampiezza dello scatto apparente e gioco (gradi o mm), variazioni minime di Q (L/min) e T (°C) distinguibili in modo affidabile, isteresi, deriva, perdite (mL/min), usura, detriti, integrità del rivestimento, condizioni di pressione/temperatura e incertezza. Registrare entrambe le direzioni e le ripetizioni.
7. **Valutare:** confrontare stime e incertezza con il riferimento e i margini predefiniti. Proseguire con un candidato solo se migliora la risoluzione utile e mantiene un funzionamento sicuro, stabile, a tenuta e adeguatamente durevole. Considerare i costi di produzione e la facilità di manutenzione; non classificare in base al solo attrito.

## 5. Sicurezza e limiti

Questo progetto è una proposta di ricerca, non un prodotto certificato, un disegno di fabbricazione o un'istruzione di riparazione. Non installare componenti sperimentali in impianti domestici o di acqua potabile. Utilizzare un banco di laboratorio isolato e protetto, gestendo i rischi di acqua calda, pressione, perdite e ustioni. Valutare l'intero insieme a contatto con l'acqua, inclusi rivestimenti, strati intermedi, lubrificanti, guarnizioni e particelle d'usura rilasciate.

Verificare le norme di conformità dei prodotti e dell'acqua potabile applicabili al mercato di destinazione. L'articolo 11 della direttiva (UE) 2020/2184 [3](REFERENCES.md#ref-3) e NSF/ANSI/CAN 61 [4](REFERENCES.md#ref-4) sono riferimenti iniziali. La conformità non può essere dedotta dalla sola denominazione generica del materiale. Valutare migrazione di sostanze, effetti sanitari pertinenti, crescita microbica se applicabile, integrità del rivestimento e sicurezza meccanica; ottenere le valutazioni o certificazioni necessarie prima dell'uso previsto.

Per le prestazioni meccaniche, EN 817:2024/AC:2025 (si veda il campo di applicazione della BS EN 817:2024) [10](REFERENCES.md#ref-10) è un riferimento iniziale per prove di tipo applicabili, tra cui prestazioni idrauliche, tenuta, resistenza alla pressione e durata. Non copre i materiali finali a contatto con l'acqua; la conformità non è stata valutata.

## 6. Ricerca aperta e riproducibilità

Pubblicare metodi, calibrazione, osservazioni grezze, analisi, incertezze, guasti, risultati negativi, variazioni del protocollo e repliche indipendenti. Distinguere osservazioni, ipotesi e conclusioni validate. Invitare esperti di materiali, tribologia, ingegneria sanitaria, produttori e specialisti dell'accessibilità a esaminare o riprodurre la ricerca. Conservare le revisioni in Git. Dichiarare conflitti di interesse e limiti; non occultare conoscenze né risultati sfavorevoli.

Questa prima versione non contiene dati sperimentali. I [riferimenti](REFERENCES.md) comuni documentano letteratura e quadri di sicurezza, non una conferma dell'ipotesi centrale.

Politica di citazione: indicare lo studio originale, l'inventore, il produttore o l'ente emittente accanto a ogni affermazione attribuibile; distinguere pubblicazioni con revisione tra pari, divulgazioni brevettuali, dichiarazioni commerciali e norme. Pubblicazioni ripetute del medesimo fornitore non sono prove indipendenti. Identificare le fonti effettivamente consultate e i limiti; non riprodurre tabelle o figure di terzi senza autorizzazione. Riconoscere i contributi precedenti anche proponendo nuove ipotesi o metodologie.

## 7. Licenza

La documentazione originale è pubblicata con licenza [Creative Commons Attribuzione 4.0 Internazionale (CC BY 4.0)](LICENSE). Attribuzione: «Precision ceramic mixer taps project contributors», con il repository di origine e la versione, se disponibili. Ridistribuzione e adattamento, anche a fini commerciali, sono consentiti alle condizioni della licenza. Le fonti di terzi mantengono i rispettivi diritti. CC BY 4.0 non concede diritti di brevetto o di marchio; questa versione non pubblica progetti hardware o software. Consultare il [testo legale](https://creativecommons.org/licenses/by/4.0/legalcode.it).
