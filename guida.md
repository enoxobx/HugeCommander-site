---
title: Guida
toc: true
alt: /guide
---
# HugeCommander — guida per l'utente

Questa guida spiega come usare HugeCommander. In ogni sezione trovi cosa fa e
con quali tasti. Tutte le scorciatoie si vedono con F1.

## Primi passi

All'avvio si riapre la sessione dell'ultima volta: pannelli, schede e cartelle.
Si lavora con due pannelli affiancati. Tab passa da un pannello all'altro. F5
copia e F6 sposta nell'altro pannello, F7 crea una cartella, F8 o Canc mandano
nel Cestino. Se arrivi da Total Commander, le tue scorciatoie vengono importate
da sole.

## Pannelli, schede e disposizioni

Da due a quattro pannelli, ognuno con le sue schede. Cinque disposizioni:
Alt+1 singolo, Alt+2 due affiancati, Alt+3 due sovrapposti, Alt+4 uno grande e
due, Alt+5 griglia 2×2. Alt+0 apre la scelta. I divisori si trascinano; un
doppio clic li riporta a metà.

- Ctrl+T nuova scheda, Ctrl+W chiude, Ctrl+Tab e Ctrl+Maiusc+Tab cambiano scheda.
- Ctrl+U scambia i due pannelli.
- **Schede bloccate (Alt+L, o clic destro sulla scheda):** la scheda ha un
  lucchetto e resta sulla sua cartella; aprire un'altra cartella da lì apre una
  nuova scheda accanto. In Impostazioni › Pannelli si può scegliere invece che
  la scheda navighi e torni alla sua cartella quando la riselezioni, e se
  Ctrl+W può chiuderla.
- **Miniature (Ctrl+Maiusc+F1):** la scheda mostra la cartella a riquadri con
  le miniature di Windows; le frecce si muovono tra i riquadri. Grandezza e
  miniature anche nelle cartelle di rete in Impostazioni › Pannelli.
- Ctrl+Maiusc+S salva le schede dei pannelli con un nome («Schede salvate» nella
  barra laterale); un clic le riapre.

## Navigazione

- Frecce, PgSu, PgGiù, Home, Fine muovono la selezione.
- Invio apre; Backspace o Alt+↑ sale di una cartella; Ctrl+\ va alla radice del disco.
- Alt+← e Alt+→, o i tasti laterali del mouse: indietro e avanti.
- **Cartelle recenti (Alt+↓, o clic destro sulle frecce ← →):** le cartelle
  aperte di recente; scrivendo si filtra, Invio apre, Canc toglie. Quante
  tenerle e se ricordarle al riavvio in Impostazioni › Pannelli.
- Ctrl+L: vai a un percorso, anche `\\server\condivisione`. Nei campi di testo
  Maiusc+frecce seleziona, Ctrl+frecce salta di una parola.
- **Terminale (Ctrl+Maiusc+T):** PowerShell o il Prompt dei comandi (si sceglie
  in Impostazioni › Generale) già nella cartella del pannello;
  Ctrl+Alt+Maiusc+T lo apre come amministratore.
- Ctrl+R ricarica (di solito non serve: le liste si aggiornano da sole).
- Ctrl+H mostra o nasconde i file nascosti.
- Ctrl+F3, Ctrl+F4, Ctrl+F5, Ctrl+F6 ordinano per nome, estensione, data, dimensione.
- Scrivendo delle lettere si filtra l'elenco (ricerca rapida).
- In un repository git, accanto al nome c'è la lettera di `git status`: M
  modificato, U nuovo, A aggiunto, R rinominato, D eliminato, ! conflitto; una
  cartella con modifiche dentro ha un punto, i file ignorati sono in grigio.
  Nell'intestazione del pannello c'è il ramo (↑ commit da inviare, ↓ da
  ricevere, ● file cambiati), in basso l'ultimo commit del file selezionato.
  Alt+Maiusc+D confronta il file con com'è nell'ultimo commit; nel
  visualizzatore F3, Alt+B mostra chi ha scritto ogni riga e quando. Serve git
  installato.

Selezione: Spazio o Ins segnano un file, Ctrl+A tutti, Maiusc+frecce un
intervallo. `+`, `-`, `*` del tastierino numerico selezionano un gruppo
(`*.txt`), lo tolgono, invertono la selezione; Esc toglie la selezione.

## Operazioni sui file

- **Copia e sposta (F5, F6):** vanno in sottofondo, in un pannello in basso a
  destra con avanzamento, velocità e tempo rimasto. Si possono mettere in
  pausa, annullare (i file già copiati restano) e, se qualcosa non riesce,
  «Riprova» ripete solo i file falliti. «In background» chiude il pannello e
  lascia una pillola nella barra di stato. Non sovrascrive mai senza chiedere.
- **Cestino (F8, Canc):** i file vanno nel Cestino, con conferma.
- **Rinomina (F2 o Maiusc+F6):** seleziona il nome senza l'estensione.
- **Attributi e date (Alt+A):** sola lettura, nascosto, sistema, archivio,
  data di modifica e di creazione dei file selezionati, anche dentro le
  sottocartelle.
- **Accesso negato:** se un'operazione non riesce perché Windows nega
  l'accesso, il pannello delle operazioni offre «Riprova come
  amministratore», che ripete solo quegli elementi dopo la conferma di Windows
  (dal Cestino l'eliminazione diventa definitiva, e il pulsante lo dice).
- **Rinomina multipla (Ctrl+M):** maschera del nome, cerca e sostituisci (anche
  con espressione regolare, Alt+R), maiuscole (Alt+C). L'anteprima mostra ogni
  nuovo nome; con un nome in rosso non rinomina niente.
- **Annulla (Ctrl+Z):** annulla l'ultima operazione (copia, spostamento,
  rinomina, cestino, nuova cartella), dopo una conferma che dice cosa succede.
- **Copia, taglia, incolla (Ctrl+C, Ctrl+X, Ctrl+V):** con gli appunti di
  Windows, anche da e verso Esplora risorse.
- **Dimensione delle cartelle:** Spazio su una cartella, oppure Alt+Maiusc+Invio
  per tutte quelle mostrate. Il calcolo va in sottofondo.
- **Checksum (Ctrl+Maiusc+H):** SHA-256, SHA-1 o MD5 (Tab cambia). Incollando
  il checksum pubblicato da un sito, il file uguale diventa verde.
- Ctrl+Maiusc+C copia i percorsi completi, Alt+Maiusc+C solo i nomi.
- **Clic destro**, Maiusc+F10 o il tasto Menu: il menu del programma con i
  comandi che valgono per la selezione, ognuno con il suo tasto; in fondo
  «Altre opzioni di Windows…» apre il menu di Windows (Maiusc+clic destro lo
  apre subito). In Impostazioni › Generale, «Menu del clic destro» può dare al
  clic destro il menu di Windows, e allora Maiusc+clic destro apre quello del
  programma. Maiusc+Invio: «Apri con».
- **Barra dei tasti** in basso: F3 Visualizza, F4 Modifica, F5 Copia, F6
  Sposta, F7 Nuova cartella, F8 Elimina, Alt+F7 Cerca, anche con un clic. Si
  toglie in Impostazioni › Pannelli.
- **Palette dei comandi (Ctrl+Maiusc+P)** e il pulsante «…» nella barra in
  alto: tutti i comandi per nome, con il loro tasto; scrivi per cercare,
  Invio esegue.

## Confronto di cartelle e sincronizzazione

- **Maiusc+F2** confronta le due cartelle su tutto l'albero. Colori: viola
  solo da un lato, verde più recente, grigio più vecchio, arancione diverso. Un
  secondo Maiusc+F2 mostra solo le differenze, un terzo spegne il confronto.
- **Righe allineate:** come in Beyond Compare, lo stesso file sta sulla stessa
  riga nei due pannelli; dove manca da un lato c'è una riga vuota tratteggiata.
  I due lati scorrono insieme.
- **Criteri:** sopra i pannelli si vedono i criteri attivi; un clic su uno lo
  accende o lo spegne e ripete il confronto. «Criteri…» o Ctrl+Maiusc+F2 apre
  tutti i criteri (data, dimensione, contenuto, filtri).
- **Ctrl+Maiusc+Y:** la navigazione si muove insieme nei due lati.
- **Ctrl+Maiusc+→ / ←:** copia la selezione a destra o a sinistra.
- **Ctrl+Maiusc+F5:** sincronizza, con l'elenco di ogni copia e il suo verso
  (Tab cambia la direzione per tutti, Spazio per una riga). Non cancella niente;
  Ctrl+Z toglie ciò che ha creato.

Con più di due pannelli, il programma chiede prima quali due confrontare.

## Confronto e unione di file

- **Ctrl+Maiusc+D** confronta due file di testo (uno per pannello, o due
  marcati). Le differenze si saltano con F7 e F8 o con ◀ ▶. Le frecce accanto
  a ogni blocco lo copiano; Invio, F2 o un doppio clic modifica la riga, Tab
  (o un clic sul nome del file) cambia lato, Ctrl+S salva,
  Ctrl+Z annulla. Alt+1 tutte le righe, Alt+2 solo le differenze, Alt+3 solo
  le uguali, Alt+4 ignora le differenze minori (spazi, righe vuote).
- **Ctrl+Maiusc+M**, unione a 3 vie (base, mio, loro): su un file con i
  conflitti di git, su tre file marcati o su due (chiede la base). Per ogni
  conflitto: Ctrl+Maiusc+← mio, → loro, ↓ entrambi, ↑ la base. F7 e F8 passano
  da un conflitto all'altro, Ctrl+Z annulla, Ctrl+S salva (solo con tutti
  risolti), Esc chiude. Ogni comando ha anche il suo pulsante.

## Editor

F4 apre il file nell'editor interno, anche dal visualizzatore F3 alla riga che
mostra; Maiusc+F4 lo apre con l'editor esterno, che scegli in Impostazioni ›
Generale (Notepad++, VS Code o qualsiasi programma; `%1` negli argomenti è il
file). I comandi principali sono anche pulsanti in alto. Ctrl+S salva (la codifica e
il fine riga restano quelli del file), Esc chiude e chiede se salvare. Se un
altro programma cambia il file mentre è aperto, senza modifiche qui viene
ricaricato da solo; con modifiche un avviso chiede se tenerle o ricaricare.

- **Cercare:** Ctrl+F (le occorrenze si evidenziano mentre scrivi), F3 e
  Maiusc+F3 per la successiva e la precedente; Alt+C distingue maiuscole e
  minuscole, Alt+R usa un'espressione regolare. Ctrl+H sostituisce: Invio una
  alla volta, Ctrl+Alt+Invio tutte. Ctrl+G va a una riga.
- **Righe:** Ctrl+D duplica, Alt+↑/↓ sposta, Ctrl+Maiusc+K elimina, Ctrl+/
  commenta o toglie il commento, Tab e Maiusc+Tab cambiano il rientro.
- **Git:** a sinistra dei numeri una barretta segna le righe cambiate
  dall'ultimo commit (verde aggiunte, arancione modificate, rossa dove ne
  mancano).
- Alt+W manda a capo le righe lunghe.

## Anteprima

- **Ctrl+Q:** anteprima nell'altro pannello, aggiornata mentre ti muovi.
  Ctrl+→ (o un clic) sposta le frecce sull'anteprima; Esc, Tab o Ctrl+← tornano alla lista.
- **F3:** anteprima a tutta finestra. N e P: file successivo e precedente. Esc chiude.
- Alt+W manda a capo le righe lunghe. Si vedono codice, CSV, immagini e file
  binari (esadecimale). Nell'anteprima il testo si seleziona e Ctrl+C lo copia.
- **PDF:** le pagine vere, una alla volta, intere o larghe quanto l'anteprima
  (Impostazioni › Visualizzatore). ← → o PgSu/PgGiù cambiano pagina, Home e
  Fine vanno alla prima e all'ultima.
- **Documenti Office** e altri file di cui Windows sa fare la miniatura: la
  prima pagina, come la mostra Windows.

## Ricerca

- **Alt+F7:** cerca per nome, per testo dentro i file o per tutti e due. Tab
  passa da un campo all'altro.
- **Ricerca istantanea:** per nome i risultati arrivano mentre scrivi, in questa
  cartella o su tutti i dischi (Alt+D o un clic). Non servono i diritti di
  amministratore. Si attiva e si spegne nelle impostazioni.
- **Ricerca nel testo:** ogni risultato mostra la prima riga trovata. Invio apre
  il file a quella riga. Salta i file binari, quelli oltre 32 MB e quelli solo nel cloud.
- **Filtri:** nel nome si possono aggiungere `ext:pdf` (anche `ext:jpg;png`),
  `dim:>100mb` (o `<`, `>=`, `1mb..10mb`), `dm:oggi` (`ieri`, `settimana`,
  `mese`, `anno`, una data come `2024`, `05/2024`, `12/05/2024`, anche con `>`
  `<` `..`), `cartella:` o `file:`. Esempio: `fattura ext:pdf dm:anno`.
  Valgono anche le parole di Everything (`size:`, `today`, `folder:`). Il
  pulsante «?» accanto al nome mostra tutta la sintassi con esempi: un clic
  ne aggiunge uno.
- **File doppi:** scrivi `doppi:` (con altri filtri se vuoi, per esempio
  `doppi: ext:jpg dim:>1mb`) e premi Invio: trova i file con lo stesso
  contenuto, confrontandoli davvero. I gruppi partono da quelli che liberano
  più spazio, il file più vecchio per primo. Ins segna un file, Ctrl+Maiusc+A
  segna tutte le copie tranne la più vecchia, F8 manda i segnati nel Cestino
  (Ctrl+Z li riporta).

## Spazio occupato

Ctrl+Maiusc+U mostra cosa occupa spazio nella cartella del pannello: a sinistra
cartelle e file dal più grande, con una barra e la percentuale; a destra il
treemap, dove ogni rettangolo è grande quanto pesa e le cartelle mostrano cosa
contengono, con i file colorati per tipo. Invio o doppio clic entra in una
cartella (o mostra il file nel pannello), Backspace o «Su» sale, Esc o
«Chiudi» chiude. Con
l'indice dei dischi si apre subito anche per un disco intero.

## Archivi, rete e preferiti

- **Archivi:** Invio su un `.zip`, `.7z`, `.tar` o `.tar.gz` lo apre come una
  cartella, con l'anteprima; F5 copia fuori. Dentro un archivio non si scrive.
  Alt+F5 comprime: il formato segue il nome che scrivi (`.zip` se non lo
  cambi). Alt+F9 estrae. I file rar non sono supportati.
- **Rete e NAS:** scrivi `\\server` per l'elenco delle condivisioni (Ctrl+L),
  oppure `\\server\condivisione`. Se il server chiede di accedere, compare la
  finestra «Accesso alla rete»: nome utente (anche `DOMINIO\utente`) e
  password; «Ricorda le credenziali» le salva nel Gestore credenziali di
  Windows. Backspace torna all'elenco.
- **Server SFTP, FTP e FTPS (Ctrl+F):** protocollo, server, utente e password
  (o la chiave privata per SFTP); il server si apre come una cartella e resta
  sotto «Rete». F5 e F6 copiano e spostano tra il computer e il server, F2
  rinomina, F7 crea una cartella, F8 elimina definitivamente (sul server non
  c'è un Cestino), F3 mostra una copia scaricata. La prima volta che ti colleghi
  a un server SFTP si conferma l'impronta della sua chiave; se poi cambia, il
  programma non si collega e lo dice. Ctrl+Maiusc+F chiude il collegamento.
- **Preferiti:** Ctrl+D (1–9 per aprire, Canc per togliere), oppure la stella
  nell'intestazione del pannello.

## Unità esterne

Chiavette, dischi USB e schede compaiono e spariscono da sole sotto
«Posizioni», senza riavviare. Ogni unità mostra il nome e lo spazio libero.

- **Rimozione sicura:** Ctrl+Maiusc+E sull'unità del pannello attivo, oppure il
  pulsante che compare sull'unità passandoci sopra con il mouse. Funziona anche
  dalla «Rimozione sicura dell'hardware» di Windows.
- Se l'unità è in uso (da un'operazione in corso o da un altro programma), non
  viene rimossa e un avviso lo dice.
- Se un'unità viene tolta, le schede che erano su di essa passano alla cartella Home.
- Gli avvisi compaiono in un riquadro in basso a destra.

## Scorciatoie e legenda (F1)

Le scorciatoie di Total Commander vengono importate da sole. F1 apre la legenda
con tutte le scorciatoie: scrivendo si filtra per comando o per tasto. Dalla
legenda, F2 le modifica: clic su un tasto per cambiarlo, × per toglierlo, + per
aggiungerne uno. «Ripristina predefinite» annulla le modifiche.

## Impostazioni, tema e lingua

**Ctrl+,** apre le impostazioni (anche l'ingranaggio nella barra): ↑↓ scelgono,
Ctrl+↑↓ cambiano sezione, ← → cambiano il valore, Spazio o Invio attivano. Le
modifiche valgono subito. Ctrl+Maiusc+L passa da tema Sistema a Chiaro a Scuro.

**Aspetto:** scegli quale tema usare quando Windows è chiaro e quale quando è
scuro. «Modifica tema…» cambia dal vivo ogni colore (interfaccia e sintassi,
con un avviso se il testo si legge male), i caratteri, le dimensioni e
l'altezza delle righe. I temi propri si creano, duplicano, rinominano,
esportano e importano; «Da VS Code…» importa i temi del VS Code installato.
I temi «Chiaro» e «Scuro» non si toccano: la prima modifica ne fa una copia.

La lingua segue Windows (italiano o inglese); si cambia nelle impostazioni, dal
prossimo avvio.

## Dove sono i dati

HugeCommander funziona sul tuo computer e non invia dati. Quali file salva e
dove è scritto nell'[informativa sulla privacy](privacy.md).

## Se il programma si chiude per un errore

L'errore viene scritto in `crash.log`, nella cartella `%APPDATA%\HugeCommander`.
Il file resta sul tuo computer: allegalo tu, se vuoi, quando segnali il problema.

## Tasti più usati

| Tasto | Azione |
|---|---|
| F1 | Legenda delle scorciatoie |
| Tab | Passa all'altro pannello |
| F5 / F6 | Copia / sposta nell'altro pannello |
| F7 | Nuova cartella |
| F8, Canc | Cestino |
| F2 | Rinomina |
| Ctrl+M | Rinomina multipla |
| Ctrl+Z | Annulla l'ultima operazione |
| Ctrl+Q / F3 | Anteprima nel pannello / a tutta finestra |
| Alt+F7 | Cerca (anche `doppi:` per i file doppi) |
| Ctrl+Maiusc+U | Spazio occupato |
| Maiusc+F2 | Confronta cartelle |
| Ctrl+Maiusc+F5 | Sincronizza cartelle |
| Ctrl+Maiusc+D | Confronta file |
| Ctrl+Maiusc+M | Unione a 3 vie |
| Ctrl+Maiusc+H | Checksum |
| Ctrl+Maiusc+E | Rimozione sicura dell'unità |
| Alt+1…5 | Disposizione dei pannelli |
| Ctrl+T / Ctrl+W | Nuova scheda / chiudi scheda |
| Ctrl+L | Vai a un percorso |
| Alt+↓ | Cartelle recenti |
| Alt+L | Blocca la scheda |
| Ctrl+Maiusc+F1 | Miniature |
| Alt+A | Attributi e date |
| Ctrl+F | Connetti a un server SFTP/FTP |
| Ctrl+Maiusc+T | Terminale nella cartella |
| Ctrl+D | Preferiti |
| Ctrl+, | Impostazioni |
