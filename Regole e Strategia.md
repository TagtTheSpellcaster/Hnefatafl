# Hnefatafl 11×11 — Regole e Strategia

Documento di accompagnamento a `hnefatafl.html` (v1.0).

**Avvertenza sulle fonti.** Le indicazioni di base (tavola, movimento, cattura, vittoria, strategia, tattiche, storia) vengono dai testi di Damian Walker, «Hnefatafl: the Game of the Vikings» (tafl.cyningstan.com). Quei testi descrivono le regole in modo generale e lasciano aperte più scelte per la tavola 11×11. I tre insiemi di regole qui sotto sono **interpretazioni dell'implementazione**, non un regolamento ufficiale. Dove una regola è una scelta nostra, è indicato.

---

## 1. La tavola e i pezzi (comune alle tre versioni)

- Tavola di **11×11 case**, colonne a–k, righe 1–11 (la riga 1 in basso).
- **37 pezzi**: 24 attaccanti, 12 difensori, 1 re.
- Il re parte sul **trono** (f6). I difensori formano un diamante compatto attorno a lui: f8, e7, f7, g7, d6, e6, g6, h6, e5, f5, g5, f4.
- Gli attaccanti stanno in sei gruppi a «T» lungo i bordi: d11–h11 con f10; d1–h1 con f2; a4–a8 con b6; k4–k8 con j6.
- Le quattro **case d'angolo** (a1, a11, k1, k11) e il **trono** sono case speciali.

## 2. Regole comuni

1. Muovono per primi gli **attaccanti**; poi i lati si alternano.
2. Ogni pezzo si muove in **orizzontale o in verticale** di quante case vuole. Non può saltare altri pezzi né fermarsi su una casa occupata.
3. Solo il **re** può fermarsi sul trono e sugli angoli (nelle versioni con angoli riservati: vedi sotto). Gli altri pezzi possono **attraversare il trono vuoto**, ma non fermarvisi.
4. **Cattura ordinaria** (tutti i pezzi tranne il re): un pezzo è catturato se, per effetto della mossa dell'avversario, resta tra due nemici su due lati opposti (in orizzontale o in verticale).
5. Un pezzo che si ferma **da solo** tra due nemici **non** è catturato.
6. **Case ostili:** gli angoli (dove sono riservati) sono ostili a tutti; il trono è ostile agli attaccanti sempre e ai difensori solo quando è vuoto. Un pezzo può quindi essere catturato tra un nemico e una casa ostile.
7. **Ripetizione:** se una posizione si ripete (stessa disposizione, stesso giocatore di turno) alla seconda occorrenza, la partita è **patta** (scelta semplificativa dell'implementazione, per evitare partite infinite col computer).
8. La partita è **patta** anche per accordo.

---

## 3. Le tre versioni

### 3.1 Angoli (classico)

| Aspetto | Regola |
|---|---|
| Vittoria del re | Raggiunge **uno dei quattro angoli**. |
| Angoli | Riservati al re e **ostili** a tutti gli altri pezzi. |
| Cattura del re | Va **circondato**: 4 attaccanti sui 4 lati. Accanto al trono bastano 3 attaccanti (il trono vuoto fa da quarto lato); contro il bordo il bordo conta come un muro (3 lati). |
| Re armato | Sì: il re partecipa alle catture e conta come nemico per gli attaccanti. |
| Chi non può muovere | Perde. |

È la versione di riferimento. Il re è difficile da catturare, ma deve raggiungere un angolo: per gli attaccanti il piano principale è chiudere gli angoli.

### 3.2 Angoli, re vulnerabile (custodia)

Come il classico, con una sola differenza:

| Aspetto | Regola |
|---|---|
| Cattura del re | Basta la **cattura ordinaria** (due attaccanti su lati opposti), come per gli altri pezzi. **Sul trono** servono ancora quattro attaccanti. |

Il re è molto più esposto: i difensori devono muoverlo con cautela e proteggerlo da vicino. Nelle prove tra computer è la versione che è risultata più equilibrata (vedi §6).

### 3.3 Bordo, re disarmato (bordo)

| Aspetto | Regola |
|---|---|
| Vittoria del re | Raggiunge **una casa qualsiasi del bordo**. |
| Angoli | Case **normali** (nessuna restrizione, nessuna ostilità). |
| Cattura del re | Va circondato: 4 attaccanti (3 accanto al trono o al bordo, come nel classico). |
| Re armato | **No**: il re non partecipa alle catture. |
| Chi non può muovere | **Patta**. |

Obiettivo più facile per il re, compensato dal re disarmato. È la versione dove gli attaccanti devono chiudere tutto il perimetro, non solo gli angoli.

### 3.4 Riepilogo

| | Angoli | Re vulnerabile | Bordo |
|---|---|---|---|
| Meta del re | Angolo | Angolo | Qualsiasi casa del bordo |
| Angoli riservati/ostili | Sì | Sì | No |
| Cattura del re | Circondato (4/3) | 2 lati (4 sul trono) | Circondato (4/3) |
| Re partecipa alle catture | Sì | Sì | No |
| Senza mosse | Perde | Perde | Patta |

---

## 4. Strategia

### 4.1 Attaccanti

**Obiettivo:** impedire al re di raggiungere la meta, poi stringerlo fino a catturarlo. Gli attaccanti sono quasi sempre in superiorità numerica (24 contro 13).

1. **Bloccare, non inseguire.** Il piano è formare un **anello continuo** attorno al re e ai suoi difensori, e sigillarlo. Inseguire il re pezzo per pezzo non funziona: ha troppe vie.
2. **Guardie d'angolo.** Un angolo si chiude con **tre attaccanti in diagonale** (per l'angolo a11: c11, b10, a9; per k11: i11, j10, k9; per a1: a3, b2, c1; per k1: i1, j2, k3). Tre pezzi in diagonale non si possono catturare e nessun pezzo avversario può raggiungere le case dietro di loro. **Dodici pezzi bastano** a chiudere i quattro angoli; ne restano dodici per tutto il resto.
   - Servono tre pezzi e non due perché gli angoli sono ostili: un attaccante in a10, per esempio, può essere catturato da un difensore in a9 contro l'angolo.
3. **Stringere.** Una volta sigillato il re, ridurre gradualmente l'area che può raggiungere e portare attaccanti adiacenti a lui, senza lasciare spazi.
4. **Sorvegliare le uscite.** Chiudere subito ogni **via libera** del re (riga o colonna senza ostacoli verso una casa di vittoria) e impedirgli di raggiungere case da cui avrebbe **due vie libere** insieme: con due vie non si possono chiudere entrambe in una mossa.
5. **Attenzione ai difensori all'esterno.** Un difensore fuori dall'anello può catturare chi chiude un varco. I pezzi della guardia vanno scelti in modo da non poter essere catturati.
6. **Non perdere materiale inutilmente.** Ogni attaccante in meno è un'uscita in più.

### 4.2 Difensori

**Obiettivo:** portare il re a un angolo (o al bordo, nella versione «bordo»). Contro un buon blocco l'obiettivo realistico può essere la patta.

1. **Impedire il blocco.** È il punto centrale. Finché l'anello non è chiuso, il re ha speranze.
2. **Portare pezzi fuori dall'anello.** Un difensore all'esterno può aprire un varco o catturare gli attaccanti che chiudono.
3. **Controllare la periferia.** Pezzi vicino ai bordi rendono difficile costruire le guardie d'angolo.
4. **Tenere i varchi.** Se il blocco non si può impedire, tenere almeno un'uscita aperta; in alternativa puntare alla **patta per ripetizione**.
5. **Incudine e martello.** I difensori interni attorno al re (l'«incudine») lo proteggono; quelli esterni si muovono più liberamente (il «martello»). Meglio muovere pezzi esterni e lasciare intatto l'anello interno.
6. **Il re esce al momento giusto.** Fuori dal trono il re è più mobile ma più esposto; nella versione «re vulnerabile» il rischio è maggiore.
7. **Creare vie libere e doppie vie.** Aprire una riga o colonna libera obbliga gli attaccanti a rispondere; due vie libere insieme (o una via che nessun attaccante può bloccare) decidono la partita.

### 4.3 Tattiche

- **Mossa obbligata (forzante):** una minaccia a cui l'avversario ha una sola risposta. Si usa per guadagnare tempo o per spostare un pezzo avversario dove serve.
- **Doppia minaccia (forchetta):** una mossa che mette sotto minaccia di cattura due pezzi nemici; l'avversario ne può salvare uno solo.
- **Inchiodatura contro il re:** un difensore accanto al re che non può spostarsi perché, se lo facesse, il re diventerebbe catturabile.
- **Inchiodatura contro il bordo:** un attaccante che è l'unico ostacolo tra il re e una casa di vittoria e quindi non può muoversi.
- **Torre 2×2:** quattro pezzi dello stesso lato in blocco quadrato non si possono catturare.
- **Entrare tra due nemici:** è sicuro (la cattura avviene solo per mossa dell'avversario) e si può usare per bloccare una linea.

### 4.4 Fasi della partita

- **Apertura:** i pezzi si schierano. Gli attaccanti iniziano le guardie d'angolo; i difensori portano pezzi verso la periferia.
- **Medio gioco:** le formazioni si toccano. Si cercano catture e blocchi.
- **Finale:** il re ha vie libere o restano pochi pezzi; le tattiche (forzanti, forchette, doppie vie) decidono.

---

## 5. Come il computer applica la strategia

Il computer usa una ricerca alfa-beta con approfondimento iterativo e una valutazione che include i seguenti elementi, ricavati dai testi:

- **Blocco:** calcolo dell'area raggiungibile dal re. Un anello chiuso senza angoli dentro penalizza molto i difensori; un'uscita libera li premia.
- **Guardie d'angolo:** bonus per ogni pezzo sulle tre case diagonali di un angolo e per le guardie complete (attaccanti).
- **Difensori fuori dall'anello** e **controllo della periferia** (difensori).
- **Torri 2×2**, pezzi **inchiodati**, **vie libere** e **doppie vie** del re, distanza del re dagli angoli, attaccanti adiacenti al re.
- **Vittoria forzata:** se il re ha due vie libere (o una che nessun attaccante può bloccare) e non è catturabile subito, la posizione è valutata come vinta.

**Livelli:** Facile (profondità 1, con casualità), Medio (circa 3 semimosse, limite di nodi), Difficile (fino a 7 semimosse in circa 1,3 secondi).

Nel tutorial, ogni mossa del computer è accompagnata dalle ragioni calcolate sulla posizione (guardia d'angolo, blocco, doppia minaccia, inchiodatura, torre, ecc.).

---

## 6. Verifica delle strategie e limiti

Prove di computer contro computer, livello Medio, primo tratto casuale, limite di 160 semimosse, **10 partite per prova**:

| Prova | Attaccanti | Difensori | Patte | Semimosse medie |
|---|---|---|---|---|
| Angoli: base contro base | 0 | 8 | 2 | 44 |
| Angoli: strategia contro strategia | 0 | 8 | 2 | 54 |
| Angoli: attaccanti con strategia, difensori base | 0 | 6 | 4 | 65 |
| Angoli: attaccanti base, difensori con strategia | 0 | 6 | 4 | 49 |
| Re vulnerabile: strategia contro strategia | 4 | 4 | 2 | 59 |
| Bordo: strategia contro strategia | 0 | 2 | 8 | 37 |

**Come leggerla, con cautela:**

- Il campione è **piccolo**: le differenze sono indicative, non statisticamente significative.
- Nelle regole classiche, al livello Medio, **i difensori vincono più spesso degli attaccanti**. Il computer attaccante non sempre riesce a completare il blocco con una ricerca così corta su una tavola 11×11. L'equilibrio del gioco ai livelli bassi **non è dimostrato**.
- L'aggiunta della strategia agli attaccanti riduce le vittorie dei difensori (da 8 a 6 su 10 nel confronto con la base), ma il campione non basta a stabilire l'entità dell'effetto.
- Nella versione «bordo» prevalgono le patte.
- I tre insiemi di regole sono interpretazioni nostre: i testi di riferimento non fissano le regole esatte dell'11×11.

---

## 7. Fonti

Damian Walker, «Hnefatafl: the Game of the Vikings», tafl.cyningstan.com. Sezioni: la tavola, muovere i pezzi, catturare il nemico, ottenere la vittoria, un regolamento per l'hnefatafl, strategia generale per gli attaccanti, difendere il re e aiutarne la fuga, formare un piano strategico, tattiche a breve termine per entrambi i lati, e le sezioni di storia (origini, diffusione, declino, rinascita, oggi).
