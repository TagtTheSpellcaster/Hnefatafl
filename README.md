# Hnefatafl

[![Versione](https://img.shields.io/badge/versione-1.0-blue)](https://github.com/)
[![Licenza: GPL
v3](https://img.shields.io/badge/licenza-GPL--3.0-blue.svg)](https://www.gnu.org/licenses/gpl-3.0.html)
[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-yellow)](https://developer.mozilla.org/docs/Web/JavaScript)
[![HTML5](https://img.shields.io/badge/HTML5-HTML5-orange)](https://developer.mozilla.org/docs/Web/HTML)

Hnefatafl è una versione digitale del gioco strategico nordico noto
anche come *gioco del re*. Si gioca su una tavola di 11 × 11 caselle:
gli attaccanti cercano di catturare il re, mentre il re e i suoi
difensori devono aprirsi una via di fuga.

L'applicazione funziona direttamente nel browser, senza installazione.

[Puoi giocarci qui](https://tagtthespellcaster.github.io/Hnefatafl/)

## Caratteristiche

-   Tavola da gioco di 11 × 11 caselle, con 37 pezzi: 24 attaccanti, 12
    difensori e il re.
-   Tre insiemi di regole selezionabili:
    -   **Angoli (classico):** il re vince raggiungendo uno dei quattro
        angoli; per catturarlo occorre circondarlo.
    -   **Angoli, re vulnerabile:** come nella variante classica, ma il
        re può essere catturato da due attaccanti su lati opposti, salvo
        che si trovi sul trono.
    -   **Bordo, re disarmato:** il re vince raggiungendo una qualsiasi
        casella del bordo; non partecipa alle catture e gli angoli sono
        caselle ordinarie.
-   Partita contro il computer, con tre livelli di difficoltà, oppure
    partita locale per due giocatori.
-   Possibilità di scegliere il lato: attaccanti, difensori o
    assegnazione casuale.
-   Suggerimenti, annullamento dell'ultima mossa e proposta di patta.
-   Coordinate della tavola, evidenziazione delle mosse legali e
    indicazione delle vie libere del re.
-   Cronaca delle mosse e delle catture.
-   Regole illustrate e tutorial interattivo con partita guidata e
    lezioni.
-   Sezione narrativa dedicata alla storia dell'hnefatafl.
-   Interfaccia in italiano e inglese.
-   Effetti sonori e colonna sonora generata dal browser, attivabili
    dalle impostazioni.
-   Interfaccia adattabile a schermi desktop e dispositivi mobili;
    supporto per la preferenza di movimento ridotto del sistema.

## Regole e varianti

L'applicazione propone tre interpretazioni delle regole. Non sono
presentate come un regolamento storico ufficiale: la documentazione
interna del gioco segnala che le fonti lasciano aperte diverse
possibilità e che i tre insiemi sono adattamenti adottati per questa
implementazione.

Le regole comuni sono:

-   Gli attaccanti muovono per primi; i due lati si alternano.
-   Ogni pezzo si muove in orizzontale o in verticale, per un numero
    qualsiasi di caselle libere. Non può saltare altri pezzi.
-   Solo il re può fermarsi sul trono e sulle case d'angolo quando
    queste sono riservate dalla variante scelta.
-   Un pezzo ordinario viene catturato quando, in seguito alla mossa
    avversaria, rimane stretto tra due nemici su lati opposti.
-   Il trono vuoto e, secondo la variante, gli angoli possono
    comportarsi come case ostili e contribuire a una cattura.
-   Un pezzo che si colloca autonomamente tra due nemici non viene
    catturato da quella mossa.

Le condizioni specifiche di vittoria, cattura del re e patta dipendono
dall'insieme di regole selezionato e sono illustrate nella sezione
**Regole, strategia, note e fonti** del gioco.

## Come si gioca

1.  Aprire `hnefatafl.html` in un browser moderno.
2.  Scegliere l'insieme di regole.
3.  Selezionare il computer o la modalità per due giocatori.
4.  Contro il computer, scegliere il lato e il livello di difficoltà.
5.  Selezionare un pezzo e poi una delle destinazioni evidenziate per
    eseguire una mossa.

Le opzioni della tavola permettono di mostrare o nascondere coordinate,
destinazioni possibili e vie libere del re. Gli effetti sonori e la
colonna sonora possono essere gestiti separatamente.

## Requisiti

-   Browser moderno con supporto a HTML5, CSS e JavaScript.
-   Connessione Internet facoltativa: è necessaria per caricare i
    caratteri web ospitati da Google Fonts; il gioco e il motore sono
    contenuti nel file HTML.

## Installazione ed esecuzione

Non è richiesta un'installazione.

Scaricare o clonare il progetto e aprire `hnefatafl.html` con un
browser. Per pubblicarlo online è sufficiente ospitare il file su un
server statico, per esempio GitHub Pages.

## Tecnologie

-   HTML5
-   CSS
-   JavaScript senza framework
-   SVG per la tavola, i pezzi e le illustrazioni
-   Canvas e Web Audio API per gli elementi narrativi e sonori

## Licenza

Distribuito secondo i termini della **GNU General Public License,
versione 3**. Consultare il file `LICENSE` per il testo integrale della
licenza.

------------------------------------------------------------------------

Officina degli Enigmi\
Copyright © 2026 by Alessandro Valli
