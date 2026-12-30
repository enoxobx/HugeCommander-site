---
title: Guida
toc: true
alt: /guide
---
# HugeCommander — guida per l'utente

Questa guida spiega come usare HugeCommander. In ogni sezione trovi cosa fa e
con quali tasti. Tutte le scorciatoie si vedono con F1.

## Primi passi

All'avvio si riapre la sessione dell'ultima volta: pannelli, schede, cartelle e
dimensione della finestra.
Si lavora con due pannelli affiancati. Tab passa da un pannello all'altro. F5
copia e F6 sposta nell'altro pannello, F7 crea una cartella, F8 o Canc mandano
nel Cestino. Se arrivi da Total Commander, le tue scorciatoie vengono importate
da sole.

## Pannelli, schede e disposizioni

Da due a quattro pannelli, ognuno con le sue schede. Cinque disposizioni:
Alt+1 singolo, Alt+2 due affiancati, Alt+3 due sovrapposti, Alt+4 uno grande e
due, Alt+5 griglia 2×2. Alt+0 apre la scelta. I divisori si trascinano; un
doppio clic li riporta a metà. Anche il bordo della barra laterale si
trascina; un doppio clic la riporta alla larghezza standard.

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
- **Vista a colonne (Ctrl+Maiusc+F3):** come la vista a colonne del Finder,
  una colonna per cartella, dalla cartella in cui la si accende fino a quella
  aperta, e dopo il contenuto della cartella sotto il cursore (per un file:
  miniatura o icona, tipo, dimensione e date). ↑↓ nella colonna, → entra
  nella cartella, ← torna alla colonna prima (dalla prima, la cartella sopra
  diventa la prima); Invio, filtra mentre scrivi, F3…F8, Ctrl+C/X/V, menu,
  trascinamento ed etichette valgono per la colonna col cursore, che è la
  cartella della scheda. Un clic in un'altra colonna ci porta il cursore; file
  trascinati su una colonna o su una sua cartella ci vanno dentro. Larghezza
  delle colonne (anche trascinando un bordo) e ultima colonna del file in
  Impostazioni › Pannelli. Non sui server FTP/SFTP, dentro gli archivi e
  nell'elenco delle condivisioni (lì la scheda resta a elenco).
- **Colonne:** clic destro sull'intestazione per scegliere quali mostrare;
  si trascinano per cambiarne l'ordine. Oltre a nome, date, tipo, dimensione e
  attributi ci sono le proprietà di Windows: dimensioni dell'immagine, data
  di acquisizione, durata, titolo, autori, versione del file, modello della
  fotocamera, velocità in bit. Si leggono in sottofondo solo per le righe a
  schermo e si ricordano; si ordinano come le altre (i file senza il valore
  in fondo). Non si leggono nelle cartelle di rete, sui server FTP/SFTP e
  dentro gli archivi; dei file solo online (OneDrive) si usa la cache di
  Windows, senza scaricarli.
- Ctrl+Maiusc+S salva le schede dei pannelli con un nome («Schede salvate» nella
  barra laterale); un clic le riapre.
- **Vista piatta (Ctrl+B):** la scheda mostra in un solo elenco tutti i file
  della cartella e delle sue sottocartelle, ognuno con la sua cartella davanti
  al nome in grigio (`docs\manuali\guida.pdf`), come la «branch view» di Total
  Commander. Ordinamento, filtro mentre scrivi (sul nome del file), selezione,
  F3, F4, F5, F6, F8, F2 e l'anteprima funzionano come sempre; Ctrl+R rilegge.
  La lettura avviene in sottofondo: nella barra di stato quante cartelle e
  file ha letto, × o Esc la annullano. Si ferma a 200.000 file (lo dice la
  barra di stato). Ctrl+B di nuovo, un clic su «Vista piatta» o uscire dalla
  cartella riportano all'elenco normale. Le cartelle non compaiono, come in
  Total Commander, a meno di accendere Impostazioni › Pannelli › «Vista piatta (Ctrl+B):
  anche le cartelle». Non sui server FTP/SFTP e dentro gli archivi. Se la
  lettura non riesce, la scheda torna all'elenco normale e un avviso dice
  perché (lo stesso per una ricerca salvata).
- **Etichette colorate:** come nel Finder del Mac, ai file e alle cartelle si
  danno etichette rosse, arancioni, gialle, verdi, blu, viola o grigie.
  Ctrl+1…Ctrl+9 mettono la prima…nona etichetta ai file segnati (o a quello
  sotto il cursore); se ce l'hanno già tutti, la tolgono. Ctrl+0 le toglie
  tutte. Anche con il clic destro › «Etichette…» e nel pannello dei dettagli
  (Alt+Maiusc+P), dove un clic su un pallino la mette o la toglie. Accanto al
  nome compaiono i pallini colorati, in elenco, a miniature e nella vista
  piatta; la colonna «Etichette» (clic destro sull'intestazione) ordina per
  etichetta. Appena un file ne ha una, nella barra laterale compare la
  sezione «Etichette»: un clic su un'etichetta mostra tutti i file che
  l'hanno, su tutti i dischi. In Impostazioni › Pannelli si rinominano,
  se ne aggiungono altre (fino a 64) e si sceglie di colorare tutta la riga.
  Le etichette seguono il file quando lo rinomini o lo sposti, anche con
  altri programmi, e quando lo copi con F5; vanno nel Cestino con lui (un
  file nuovo salvato con lo stesso nome parte senza etichette). Valgono
  per i dischi del PC e le cartelle di rete, non sui server FTP/SFTP e dentro
  gli archivi. Il file resta com'è: sono scritte solo in `tags.json` (vedi
  l'[informativa sulla privacy](privacy.md)).

## Navigazione

- Frecce, PgSu, PgGiù, Home, Fine muovono la selezione.
- Invio apre; Backspace o Alt+↑ sale di una cartella; Ctrl+\ va alla radice del disco.
- Alt+← e Alt+→, o i tasti laterali del mouse: indietro e avanti.
- **Cartelle recenti (Alt+↓, o clic destro sulle frecce ← →):** le cartelle
  aperte di recente; scrivendo si filtra, Invio apre, Canc toglie. Quante
  tenerle e se ricordarle al riavvio in Impostazioni › Pannelli.
- Ctrl+L: vai a un percorso, anche `\\server\condivisione`. Nei campi di testo
  Maiusc+frecce seleziona, Ctrl+frecce salta di una parola.
- **Terminale (Ctrl+Maiusc+T):** già nella cartella del pannello; si sceglie in
  Impostazioni › Generale tra PowerShell 7 (predefinito, se installato), Windows
  PowerShell, Prompt dei comandi e Git Bash, e vale anche per le chat di Claude
  Code. Si apre nella finestra scelta in Windows (Windows Terminal o la console), in Windows Terminal con il
  profilo della shell, quindi con i suoi colori e il suo carattere;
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
  Tutto si aggiorna da solo, anche dopo un comando git dato in un terminale.
  Alt+Maiusc+D confronta il file con com'è nell'ultimo commit; nel
  visualizzatore F3, Alt+B mostra chi ha scritto ogni riga e quando. Serve git
  installato. Per sicurezza i segni non compaiono nelle unità di rete e nei
  repository la cui configurazione farebbe eseguire a git un programma (per
  esempio un archivio estratto con dentro un `.git` preparato apposta).

Selezione: Spazio o Ins segnano un file, Ctrl+A tutti, Maiusc+frecce un
intervallo. `+`, `-`, `*` del tastierino numerico selezionano un gruppo
(`*.txt`), lo tolgono, invertono la selezione; Esc toglie la selezione.

## Operazioni sui file

- **Copia e sposta (F5, F6):** vanno in sottofondo, in un pannello in basso a
  destra con avanzamento, velocità e tempo rimasto. Si possono mettere in
  pausa, annullare (i file già copiati restano) e, se qualcosa non riesce,
  «Riprova» ripete solo i file falliti. «In background» chiude il pannello e
  lascia una pillola nella barra di stato. Non sovrascrive mai senza chiedere.
  Due file con lo stesso nome nella stessa operazione (dalla vista piatta, da
  una ricerca salvata o dalle colonne) non finiscono uno sopra l'altro: il
  secondo arriva come «nome (2)» e l'avviso finale lo dice. Spostando su un
  altro disco si cancellano solo i file arrivati: quello che non si è potuto
  copiare, o è comparso intanto, resta al suo posto.
- **Cestino (F8, Canc):** i file vanno nel Cestino, con conferma. Una cartella
  di rete o un disco rimovibile non hanno il Cestino: lì la conferma dice che
  l'eliminazione è definitiva.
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
- **Due immagini** si confrontano come immagini: Alt+1 affiancate (stesso
  zoom e stessa posizione: la rotella ingrandisce, trascinando si spostano
  tutte e due), Alt+2 solo i pixel diversi, in magenta, con quanti sono e la
  percentuale, Alt+3 una sopra l'altra con un cursore (← → o un clic) per
  quanto si vede la destra. + e − ingrandiscono e riducono, 0 adatta alla
  finestra. Con dimensioni diverse sono allineate in alto a sinistra; le due
  dimensioni sono sotto i nomi.
- **Due file binari** (o uno binario e uno di testo) si confrontano byte per
  byte: righe di 16 byte con l'offset, esadecimale e caratteri di ogni lato,
  i byte diversi evidenziati. F7 e F8 (o Alt+↑↓) passano da un blocco di
  differenze all'altro, ↑↓ e PgSu/PgGiù scorrono. Funziona su file di
  qualsiasi dimensione; dopo 10.000 blocchi di differenze il confronto si
  ferma e lo dice.
- Ctrl+R rilegge i file, Ctrl+U scambia i lati, Esc chiude: in tutti e tre i
  confronti. Anche dal confronto di cartelle, Ctrl+Maiusc+D sulla coppia
  sceglie il confronto giusto da solo.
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
il fine riga restano quelli del file; se il file ne mescola due, diventano tutti
quello della prima riga, e lo dice l'intestazione), Esc chiude e chiede se salvare. Se un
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
- **Markdown:** nei file .md i pulsanti Testo, Affiancati e Vista (o
  Ctrl+Maiusc+V) mostrano il documento impaginato, che segue quello che scrivi.
  Un collegamento a un'altra nota la apre; le immagini su internet non vengono
  scaricate. In Impostazioni › Generale scegli come si aprono.
- **Finestra a parte:** «Stacca» o Ctrl+Maiusc+N porta l'editor in una sua
  finestra, una per ogni file. Restano aperte anche se chiudi quella
  principale, e chiedono se salvare prima di chiudersi. In Impostazioni ›
  Generale, «Editor in una finestra a parte» le apre sempre così.

## Anteprima

- **Ctrl+Q:** anteprima nell'altro pannello, aggiornata mentre ti muovi.
  Ctrl+→ (o un clic) sposta le frecce sull'anteprima; Esc, Tab o Ctrl+← tornano alla lista.
- **F3:** anteprima a tutta finestra. N e P: file successivo e precedente. Esc chiude.
- **Immagini:** la rotellina ingrandisce nel punto del mouse e trascinando ci
  si sposta; **+** e **−** ingrandiscono e riducono, le frecce spostano, **0**
  la mostra intera, **1** (o doppio clic) a grandezza reale. Il doppio clic
  su una ingrandita la rimette intera. In basso a destra c'è la percentuale.
- **In una finestra a parte:** Ctrl+Maiusc+N, o il pulsante in alto a destra
  nell'anteprima. Se ne possono tenere aperte quante si vuole, una per file,
  e restano anche chiudendo la finestra principale. N e P cambiano file, F4
  lo apre nell'editor, Esc chiude; le azioni rapide restano nella finestra
  principale. In Impostazioni › Visualizzatore, «Visualizzatore in una
  finestra a parte» fa aprire F3 sempre così.
- Alt+W manda a capo le righe lunghe. Si vedono codice, CSV, immagini e file
  binari (esadecimale). Nell'anteprima il testo si seleziona e Ctrl+C lo copia.
- **PDF:** le pagine vere, una alla volta, intere o larghe quanto l'anteprima
  (Impostazioni › Visualizzatore). ← → o PgSu/PgGiù cambiano pagina, Home e
  Fine vanno alla prima e all'ultima.
- **Documenti Office** e altri file di cui Windows sa fare la miniatura: la
  prima pagina, come la mostra Windows.
- **Audio e video** (mp3, m4a, wav, flac, wma, mp4, mov, mkv, avi, wmv…):
  li riproduce Windows, con i codec che ha. Di un video si vede subito il
  primo fotogramma con risoluzione e durata; di un brano la copertina, se
  c'è, con titolo, artista e album. Non parte niente da solo (si può
  cambiare in Impostazioni › Visualizzatore, con il volume iniziale e la
  ripetizione). Con le frecce sull'anteprima (F3, o Ctrl+→ in Ctrl+Q):
  **Spazio** riproduce o mette in pausa, **← →** vanno indietro e avanti di
  5 secondi, **↑↓** cambiano il volume, **M** toglie e rimette l'audio. Un
  clic o un trascinamento sulla barra del tempo va a quel punto. Passare a
  un altro file o chiudere l'anteprima ferma tutto; il file resta libero
  anche mentre suona (si può rinominare o cancellare). Non si riproducono i
  file sui server FTP/SFTP né dentro gli archivi (va estratto prima); un
  file di OneDrive solo online si scarica solo quando si preme Spazio.
  HEVC, AV1, VP9 e Ogg chiedono le estensioni gratuite del Microsoft Store:
  il messaggio dice quale.
- **Azioni rapide:** in alto nell'anteprima, nel menu del clic destro e
  nella palette dei comandi (Ctrl+Maiusc+P). Valgono per i file marcati, o
  per quello selezionato; girano in background, con l'avanzamento nel
  pannello delle operazioni, e un file nuovo non va mai sopra uno che c'è
  già (diventa «nome (2)»).
  - Immagini: **R** e **L** (nell'anteprima) le ruotano a destra e a
    sinistra, al loro posto, senza perdere niente: i JPEG senza perdita
    quando i lati sono multipli di 16 (altrimenti prima chiede), con i loro
    metadati e partendo da come l'immagine si vede (l'orientamento EXIF);
    le PNG con i loro metadati, le WebP con profilo colore ed EXIF, le BMP.
    PNG e WebP animate, WebP con metadati XMP e TIFF (pagine e metadati) non
    si ruotano al loro posto: l'errore lo dice e il file resta com'è; per una
    copia ruotata si converte prima in PNG. Ctrl+Z le riporta esattamente
    com'erano.
    **Ridimensiona…** (50%, 1920x1080 o il lato lungo) e **Converti…**
    (PNG, JPEG, WebP, BMP, TIFF) creano file nuovi.
  - PDF: **Unisci** i PDF marcati in uno nuovo, nell'ordine della lista;
    **Copia pagine…** e **Togli pagine…** (per esempio `1-3, 8`) creano un
    PDF nuovo; **Dividi** ne crea uno per pagina. L'originale resta com'è.
  - Testo: **Codifica e fine riga…** converte in UTF-8, UTF-8 con BOM,
    UTF-16 o ANSI, o porta i fine riga a CRLF o LF. Prima dice quanti file
    cambiano e chiede conferma: i file si riscrivono al loro posto e Ctrl+Z
    non li riporta indietro. Il file resta lo stesso: permessi, attributi,
    data di creazione e flussi alternativi (il «contrassegno del Web» dei file
    scaricati) restano; un collegamento simbolico resta tale e cambia il file
    a cui punta; un file con più collegamenti fisici è riscritto al suo posto,
    così tutti i suoi nomi vedono il contenuto nuovo.
  - Ctrl+Z mette nel Cestino i file creati. In Impostazioni › Visualizzatore:
    la qualità dei JPEG creati e se i file nuovi vanno accanto all'originale
    o nella cartella dell'altro pannello.
- **Dettagli (Alt+Maiusc+P o Alt+Invio, o «…» › Pannello dei dettagli):** nell'altro
  pannello, al posto dell'anteprima, le proprietà del file selezionato:
  nome, tipo, dimensione, date e attributi, poi quelle di Windows divise in
  gruppi come in Esplora risorse › Proprietà › Dettagli, con i nomi di
  Windows. Titolo, tag, valutazione, autori e commenti si modificano: un clic
  sul valore, oppure Ctrl+→, ↑↓ e Invio (o F2); Esc o Tab tornano alla
  lista. Le proprietà vuote che si possono aggiungere compaiono con
  «aggiungi» (si nascondono in Impostazioni › Pannelli).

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
  `<` `..`), `cartella:` o `file:`, `tag:rosso` (anche `etichetta:`, il
  colore in inglese come `tag:red`, `tag:rosso;blu` per l'una o l'altra,
  `tag:` da solo per un'etichetta qualsiasi). Esempio: `fattura ext:pdf dm:anno`.
  Una ricerca salvata con `tag:` è una «cartella intelligente»: mostra ogni
  volta i file che hanno l'etichetta adesso.
  Valgono anche le parole di Everything (`size:`, `today`, `folder:`). Il
  pulsante «?» accanto al nome mostra tutta la sintassi con esempi: un clic
  ne aggiunge uno.
- **File doppi:** scrivi `doppi:` (con altri filtri se vuoi, per esempio
  `doppi: ext:jpg dim:>1mb`) e premi Invio: trova i file con lo stesso
  contenuto, confrontandoli davvero. I gruppi partono da quelli che liberano
  più spazio, il file più vecchio per primo. Ins segna un file, Ctrl+Maiusc+A
  segna tutte le copie tranne la più vecchia, F8 manda i segnati nel Cestino
  (Ctrl+Z li riporta).
- **Ricerche salvate:** Ctrl+S (o «Salva…») nella ricerca la tiene con un
  nome, con i suoi filtri, il testo, la cartella o «tutti i dischi». Compare
  in «Ricerche salvate» nella barra laterale e in Ctrl+D dopo i preferiti: un
  clic (o Invio) la rifà e ne mostra i risultati di adesso nella scheda, come
  una cartella con il percorso davanti al nome; ci si lavora come in una
  cartella (F3, F5, F8…). Ctrl+R la ripete; Ctrl+B o uscire riportano alla
  cartella. Al passaggio del mouse la matita la rinomina e × la toglie (i
  file restano); lo stesso nome salvato di nuovo la aggiorna.

## Spazio occupato

Ctrl+Maiusc+U mostra cosa occupa spazio nella cartella del pannello: a sinistra
cartelle e file dal più grande, con una barra e la percentuale; a destra il
treemap, dove ogni rettangolo è grande quanto pesa e le cartelle mostrano cosa
contengono, con i file colorati per tipo. Invio o doppio clic entra in una
cartella (o mostra il file nel pannello), Backspace o «Su» sale, Esc o
«Chiudi» chiude. Con
l'indice dei dischi si apre subito anche per un disco intero.

## Archivi, rete e preferiti

- **Archivi:** Invio su un `.zip`, `.7z`, `.rar`, `.tar` o `.tar.gz` lo apre
  come una cartella, con l'anteprima; F5 copia fuori. Alt+F5 comprime: il formato segue il nome che scrivi (`.zip` se
  non lo cambi). Alt+F9 estrae. Se l'archivio è stato scaricato da internet,
  anche i file che ne escono sono segnati come scaricati, così Windows e
  Office li aprono con le stesse cautele.
- **Modificare un archivio:** in un `.zip`, `.7z`, `.tar` o `.tar.gz` aperto
  come cartella, F5 dall'altro pannello (o Ctrl+V, o trascinando) copia i file
  dentro, F7 crea una cartella, F2 rinomina, F8 elimina. Dentro un archivio
  non c'è il Cestino e Ctrl+Z non annulla: F8 lo chiede prima. L'archivio
  viene riscritto accanto e sostituito solo alla fine: se annulli o qualcosa
  va storto, resta com'era (serve spazio libero per una copia). I file
  aggiunti a un archivio con password prendono la stessa password. Spostare
  (F6) dentro o fuori non si può: copia, poi elimina.
- **RAR:** si leggono (anche RAR5 e quelli divisi in parti, `.part1.rar` o
  `.r00`) con il lettore che Windows ha già; non si creano.
- **Archivi con password:** zip, 7z e RAR protetti da password si aprono, si
  vedono in anteprima e si estraggono: la prima volta compare la finestra
  «Archivio protetto da password»; se la password è sbagliata lo dice e puoi
  riprovare. La password resta in memoria finché l'app è aperta, mai su
  disco. Per creare un archivio con password, in Alt+F5 premi Tab e scrivi la
  password (solo `.zip` e `.7z`, cifratura AES-256; nei `.7z` sono cifrati
  anche i nomi dei file). Un file aperto da un archivio con password è una
  copia temporanea non cifrata.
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
  programma non si collega e lo dice. Lo stesso per un server FTPS con
  «Accetta un certificato non valido»: si conferma l'impronta del certificato,
  e se cambia la connessione è rifiutata. I file scaricati da un server sono
  segnati come scaricati da internet. Ctrl+Maiusc+F chiude il collegamento.
- **Preferiti:** Ctrl+D (1–9 per aprire, Canc per togliere; sotto i preferiti
  anche le ricerche salvate), oppure la stella nell'intestazione del pannello.

## Unità esterne

Chiavette, dischi USB e schede compaiono e spariscono da sole sotto
«Posizioni», senza riavviare. Ogni unità mostra il nome e lo spazio libero.

- **Rimozione sicura:** Ctrl+Maiusc+E sull'unità del pannello attivo, oppure il
  pulsante che compare sull'unità passandoci sopra con il mouse. Funziona anche
  dalla «Rimozione sicura dell'hardware» di Windows.
- Se l'unità è in uso (da un'operazione in corso o da un altro programma), non
  viene rimossa e un avviso lo dice.
- Se un'unità viene tolta, le schede che erano su di essa passano alla cartella Home.
- Gli avvisi compaiono in un riquadro in basso a destra e restano finché non
  li chiudi (× o Esc); le altre notizie spariscono da sole dopo qualche secondo.

## Scorciatoie e legenda (F1)

Le scorciatoie di Total Commander vengono importate da sole. F1 apre la legenda:
a sinistra le sezioni, a destra le scorciatoie di quella scelta (↑↓ o un clic
per cambiarla). Scrivendo si cerca in tutte le sezioni, per comando o per tasto. Dalla
legenda, F2 le modifica: clic su un tasto per cambiarlo, × per toglierlo, + per
aggiungerne uno. «Ripristina predefinite» annulla le modifiche.

**Avviare HugeCommander con un tasto.** La versione dello Store ha un percorso
fisso, che resta valido dopo ogni aggiornamento:
`%LOCALAPPDATA%\Microsoft\WindowsApps\HugeCommander.exe` (da Esegui o da un
terminale basta `HugeCommander`). Con PowerToys › Keyboard Manager si assegna a
un tasto: rimappa un collegamento, azione «Esegui programma», quel percorso
come programma e «Mostra finestra» se è già in esecuzione; il tasto apre
HugeCommander o lo porta davanti. L'alias si spegne in Impostazioni di Windows
› App › Impostazioni app avanzate › Alias di esecuzione delle app.

## Comandi utente e barra dei pulsanti

Un **comando utente** avvia un programma con i file dei pannelli, come in Total
Commander. Si creano in Impostazioni › Tastiera › «Comandi utente e barra dei
pulsanti» (o dalla palette, Ctrl+Maiusc+P): Ctrl+N ne crea uno, poi nome,
programma (anche «Sfoglia…»), parametri e cartella di avvio (vuota: la cartella
del pannello attivo). Le caselle: **Come amministratore** (Windows chiede il
consenso), **Tieni aperta la console** (per leggere cosa scrive un programma a
riga di comando), **Chiedi i parametri prima di eseguire** (mostra i parametri
già riempiti, da cambiare o da annullare con Esc: è il `?` di Total Commander,
che l'importazione tiene) e **Pulsante nella barra**. In fondo si vede la riga
che partirebbe con i file di adesso. Invio salva, Esc annulla.

Un comando si avvia dalla palette, da un tasto (F1 › F2, sezione «Comandi
utente», o «Assegna un tasto…» nella finestra) o dal suo pulsante; trascinando
dei file sul pulsante, il comando parte con quei file al posto della selezione.

| Nei parametri | Diventa |
|---|---|
| `%P` | Cartella del file sotto il cursore, con `\` finale: quella del pannello attivo, ma nella vista piatta, in una ricerca salvata o nelle colonne quella in cui il file sta davvero, e per i file trascinati su un pulsante quella del primo; senza un file sotto il cursore, la cartella del pannello |
| `%N` | Nome del file sotto il cursore (`%P%N`: il percorso completo) |
| `%O` / `%E` | Il nome senza estensione / l'estensione |
| `%S` | Ogni file selezionato, ognuno un parametro tra virgolette |
| `%L` | Un file di testo con i percorsi selezionati, uno per riga, nella codifica ANSI di Windows come in Total Commander (un nome che non ci sta va con il nome breve 8.3, se c'è, altrimenti con `?` al posto delle lettere che mancano) |
| `%UL` / `%WL` | Lo stesso file in UTF-8 / in UTF-16 con BOM |
| `%T` | Come `%P`, nell'altro pannello |
| `%M` | Nome del file sotto il cursore nell'altro pannello |
| `%%` | Un `%` (per le variabili di cmd: `%%PATH%%`) |

I nomi dei file sono sempre passati come testo: un nome con `&`, `%`, `;` o
virgolette non può diventare un comando. Le variabili d'ambiente nel programma
(`%WINDIR%\notepad.exe`) vengono espanse. Un programma scritto senza
cartella (`build`, `git.exe`) si cerca prima nel `PATH` e poi nella cartella di
avvio, così un file con quel nome nella cartella aperta non prende il posto del
programma vero, e parte con il suo percorso completo: se è un file `.bat` o `.cmd`,
i nomi arrivano a cmd nella forma sicura per cmd. Se non si trova e un nome
contiene `& | < > ^ % !`, il comando non parte e l'avviso chiede il percorso
completo. Un nome di file che comincia con `-` o `/` all'inizio di un parametro
arriva come `.\-nome`, così il programma non lo scambia per un'opzione.

I **pulsanti** stanno nella barra laterale, nella sezione «Pulsanti» sotto i
Preferiti: il + della sezione apre la finestra dei comandi. Per il primo
pulsante: +, Ctrl+N, nome e programma, «Pulsante nella barra», Invio; per un
comando dell'app, clic destro su «Pulsanti» › «Aggiungi un pulsante…» e lo si
sceglie nella palette. In Impostazioni › Pannelli › «Barra dei pulsanti» si
possono mettere sopra i pannelli, come la barra di Total Commander, o
nascondere. Un pulsante avvia un comando utente (con l'icona del programma) o
un comando dell'app (con il suo nome). Clic destro su un pulsante: modifica,
togli dalla barra, aggiungi un pulsante. Nella finestra dei comandi Alt+↑↓
sposta il pulsante scelto e Canc lo toglie.

«Importa comandi e pulsanti da Total Commander» (Impostazioni › Tastiera) legge
i comandi `em_` di `usercmd.ini` e la barra indicata in `wincmd.ini`: si
aggiungono a quelli che ci sono; i pulsanti di comandi che qui non esistono
vengono saltati e contati.

## Claude Code

Se usi [Claude Code](https://claude.com/claude-code), nell'intestazione del
pannello compare ✦ con il numero di chat del progetto aperto (il repository git,
o la cartella fuori da git), con un pallino se una è stata scritta negli ultimi
10 minuti. Un clic, o Ctrl+Maiusc+J, apre l'elenco delle chat di tutte le aree
di lavoro, da qualsiasi cartella: ogni area (un repository, con i suoi worktree,
o una cartella fuori da git) è un gruppo, con l'area della cartella aperta in cima
e già aperta, le altre chiuse dalla più recente. → ← o un clic sul nome aprono e
chiudono un'area. Ogni chat mostra la sottocartella in cui è stata aperta, il
ramo git su cui lavorava (se non è main o master) e la data. Scrivendo si cerca
in tutte le aree, anche per ramo; Invio riprende la chat nel terminale
(`claude --resume`), la prima riga apre una chat nuova nella cartella. Le chat sono lette da
`%USERPROFILE%\.claude\projects` senza modificarle. Canc sposta nel Cestino la
chat scelta, dopo una conferma: il suo file, la cartella accanto con lo stesso
nome (spesso la parte più pesante), la sua cronologia dei file e i suoi file
temporanei. Per spostarne più di una si selezionano con Maiusc+↑↓, come i file;
Ins o Ctrl+clic ne aggiunge o toglie una, Esc le deseleziona tutte. Una chat
scritta negli ultimi 5 minuti non si sposta, perché può essere ancora aperta.

Ctrl+P, o la puntina a destra della riga, fissa una chat: resta nel gruppo
«Fissate» in cima all'elenco, da qualsiasi cartella lo apri. Ctrl+E, o la
scatola, la archivia: passa nel gruppo «Archiviate» in fondo, chiuso, e non
conta più nel ✦; la ricerca la trova lo stesso. Lo stesso tasto la rimette nella
sua area. Con più chat selezionate valgono per tutte. È un ordine solo di
HugeCommander: i file delle chat non cambiano.

**Immagini e video della chat.** F3 su una chat dell'elenco, o l'icona a destra
della riga, apre una finestra con le immagini, i video e gli audio di cui Claude
ha scritto il percorso completo, o che ha inviato. Parte dall'ultimo e passa da
sola ai nuovi mentre Claude lavora: puoi tenerla accanto al terminale. N e P
scorrono tutti i file; se ne guardi uno precedente, uno ingrandito o un video in
corso, resta lì. Un'immagine rifatta con lo stesso nome si aggiorna. I file sui
server di rete (`\\server\…`) non compaiono. Per l'ultima chat del progetto c'è
anche il comando nella palette (Ctrl+Maiusc+P).

Dal terminale la apre `HugeCommander.exe --chat <id della chat>`, nella finestra
già aperta se c'è.

«Pulisci i resti delle chat cancellate», nella palette dei comandi
(Ctrl+Maiusc+P), cerca i file temporanei e la cronologia dei file di chat che
non ci sono più, dice quante cartelle sono e quanto occupano e, dopo una
conferma, le sposta nel Cestino. Lascia stare quelle toccate nell'ultimo giorno.

In Impostazioni › Claude Code si sceglie il colore del contatore e si cambiano
alcune impostazioni di Claude Code: per quanto tiene le chat del terminale, la
lingua delle risposte, gli aggiornamenti, la firma nei commit e la memoria tra
le sessioni. Ogni cambio mostra prima la riga che verrà scritta nel suo
`settings.json`; il file com'era resta in `settings.json.bak` e Ctrl+Z lo
rimette. «Apri settings.json» apre il file nell'editor per tutto il resto.

## Impostazioni, tema e lingua

**Ctrl+,** apre le impostazioni (anche l'ingranaggio nella barra): ↑↓ scelgono,
Ctrl+↑↓ cambiano sezione, ← → cambiano il valore, Spazio o Invio attivano. Se i
valori sono più di tre stanno in una tendina: Spazio o Invio la apre, ↑↓
scelgono, Invio conferma, Esc la chiude senza cambiare. Le
modifiche valgono subito. Ctrl+Maiusc+L passa da tema Sistema a Chiaro a Scuro.

**Aspetto:** scegli quale tema usare quando Windows è chiaro e quale quando è
scuro. «Modifica tema…» cambia dal vivo ogni colore (interfaccia e sintassi,
con un avviso se il testo si legge male), i caratteri, le dimensioni e
l'altezza delle righe. I temi propri si creano, duplicano, rinominano,
esportano e importano; «Da VS Code…» importa i temi del VS Code installato.
I temi «Chiaro» e «Scuro» non si toccano: la prima modifica ne fa una copia.

La lingua segue Windows (italiano o inglese); si cambia nelle impostazioni, dal
prossimo avvio.

## Accessibilità

- **Tutto da tastiera.** Ogni comando ha un tasto: F1 li elenca, Ctrl+Maiusc+P
  li cerca. Ciò che nella barra laterale si fa col mouse si fa anche in
  **Ctrl+D**: aprire preferiti, ricerche salvate, schede salvate e server
  (Invio), spostare un preferito (Alt+↑↓), rinominare una ricerca salvata
  (F2), togliere (Canc). Il clic destro sull'intestazione delle colonne le
  sposta, allarga e stringe senza trascinare.
- **Contrasto.** Nei temi Chiaro e Scuro ogni testo si legge almeno a 4,5:1
  (WCAG AA); l'editor dei temi avvisa quando un tema tuo scende sotto. La voce
  scelta da tastiera ha una barra blu a sinistra.
- **Contrasto elevato di Windows** (Impostazioni › Accessibilità › Temi a
  contrasto): acceso, HugeCommander usa i colori di Windows al posto del tema.
- **Dimensione del testo di Windows** (Impostazioni › Accessibilità ›
  Dimensioni del testo): ingrandisce i testi dell'app, dal prossimo avvio.
- **Non solo colori.** Nel confronto di cartelle un segno davanti al nome
  (◆ solo da un lato, ▲ più recente, ▼ più vecchio, ≠ diverso; la barra di
  stato dice cosa vuol dire quello del nome selezionato); nel confronto di file
  un segno accanto al numero di riga e le parti diverse sottolineate; lo stato
  git con le lettere.
- **Animazioni.** Le GIF animate partono da sole solo se in Windows gli
  «Effetti di animazione» sono accesi; Spazio o un clic le ferma e le avvia.
- **Screen reader** (Assistente vocale, NVDA, JAWS). HugeCommander descrive a
  Windows ciò che c'è nella finestra: muovendosi con i tasti si sente la voce
  scelta. Di un file: il nome, le colonne visibili, se è selezionato, lo stato
  git e il segno del confronto; dei pulsanti il nome e il tasto; delle finestre
  di dialogo il testo e gli errori; di editor, F3 e confronti la riga. Gli
  avvisi e la barra di stato si annunciano da soli. Non si leggono il testo
  dentro le immagini e le pagine dei PDF.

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
| Ctrl+Maiusc+N nell'anteprima | La apre in una finestra a parte |
| + · − · 0 · 1 nell'anteprima | Immagini: ingrandisci · riduci · intera · grandezza reale |
| Spazio · ← → · ↑↓ · M nell'anteprima | Audio e video: riproduci/pausa · 5 secondi · volume · muto |
| Alt+Maiusc+P, Alt+Invio | Pannello dei dettagli (proprietà del file) |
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
| Ctrl+Maiusc+F3 | Vista a colonne; ← → la colonna prima e dopo |
| Ctrl+B | Vista piatta: i file di tutte le sottocartelle |
| Ctrl+1…9 / Ctrl+0 | Mette o toglie un'etichetta colorata / le toglie tutte |
| Ctrl+S nella ricerca | Salva la ricerca |
| Alt+A | Attributi e date |
| Ctrl+F | Connetti a un server SFTP/FTP |
| Ctrl+Maiusc+T | Terminale nella cartella |
| Ctrl+Maiusc+P | Palette dei comandi, anche quelli utente |
| Tasto scelto in F1 | Un comando utente |
| Ctrl+D | Preferiti |
| Ctrl+, | Impostazioni |
