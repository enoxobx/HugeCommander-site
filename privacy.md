---
title: Informativa sulla privacy
alt: /privacy#english
---
# HugeCommander — Informativa sulla privacy / Privacy policy

Ultimo aggiornamento / Last updated: 30/12/2026

- [Italiano](#italiano)
- [English](#english)

---

## Italiano

HugeCommander è un file manager che funziona interamente sul tuo computer.

**Nessun dato raccolto o inviato.** HugeCommander non raccoglie dati
personali, non usa statistiche d'uso, pubblicità o telemetria, e non invia
niente a noi né a terzi. Il programma non si collega a internet da solo: si
collega in rete solo alle cartelle condivise, ai computer e ai server che
apri tu (per esempio `\\server\condivisione`, o un server SFTP, FTP o FTPS
con Ctrl+F). Se quel computer o server chiede di accedere, nome utente e
password che scrivi vanno solo a lui; il programma non scrive la password in
nessun file. Se scegli «Ricorda le credenziali» o «Ricorda la password», la
conserva Windows nel suo Gestore credenziali, dove puoi toglierla. Con FTP
senza TLS la password viaggia in chiaro, come avvisa la finestra di
connessione.

**Cosa resta sul tuo computer.** Per funzionare, HugeCommander salva alcuni
file solo sul tuo computer:

- `%APPDATA%\HugeCommander\settings.json`: le tue preferenze, i preferiti,
  le schede e le ricerche salvate, le cartelle aperte all'ultima chiusura e
  quelle visitate di recente, le scorciatoie che hai cambiato, i comandi
  utente, i server che hai salvato (indirizzo, nome utente, file della chiave;
  mai la password) e gli identificativi delle chat di Claude Code che hai
  fissato o archiviato.
- `%APPDATA%\HugeCommander\tags.json`: solo se dai etichette colorate ai
  file, il percorso di ogni file etichettato, le sue etichette e il numero
  con cui Windows identifica il file (così le etichette lo seguono quando
  viene spostato). I file etichettati non vengono modificati.
- `%APPDATA%\HugeCommander\known_hosts`: le chiavi pubbliche dei server SFTP
  che hai accettato e l'impronta (SHA-256) dei certificati dei server FTPS
  che hai accettato pur non essendo riconosciuti da Windows, per accorgersi
  se cambiano.
- `%APPDATA%\HugeCommander\crash.log`: solo se il programma si chiude per un
  errore, il messaggio dell'errore e il punto del programma in cui è
  avvenuto. Resta sul tuo computer: lo invii tu, se vuoi, quando segnali un
  problema.
- `%APPDATA%\HugeCommander\grammars` e `%APPDATA%\HugeCommander\lang`:
  solo se ci metti tu dei file (grammatiche per i colori della sintassi,
  traduzioni).
- `%APPDATA%\HugeCommander\themes`: i temi che crei o importi (colori e
  caratteri).
- `%LOCALAPPDATA%\HugeCommander\index`: l'elenco dei nomi di file e cartelle
  dei dischi interni, per la ricerca istantanea. Si può disattivare nelle
  impostazioni (Ricerca).
- `%TEMP%\explorer-remote`: le copie dei file di un server che apri per
  vederli (F3, anteprima).
- `%TEMP%\explorer-archive`: le copie dei file che apri da un archivio; da
  un archivio con password la copia non è cifrata. La password dell'archivio
  invece resta solo in memoria finché il programma è aperto.
- `%TEMP%\explorer-git`: la versione dell'ultimo commit (HEAD) di un file
  che confronti con «Confronta con HEAD».
- `%TEMP%\HugeCommander`: solo se un tuo comando utente usa `%L` o simili,
  l'elenco dei percorsi selezionati da passare al programma. Gli elenchi più
  vecchi di un giorno vengono cancellati quando se ne crea un altro.
- `%TEMP%\HugeCommander-admin-….json`: solo durante «Riprova come
  amministratore», i percorsi dei file su cui riprovare; cancellato alla fine.

Le copie in `%TEMP%\explorer-remote`, `%TEMP%\explorer-archive` e
`%TEMP%\explorer-git` vengono cancellate all'avvio del programma quando
hanno più di un giorno.

**Cosa legge da altri programmi.** Se presenti, HugeCommander legge (senza
modificarli) le scorciatoie di Total Commander (`%APPDATA%\GHISLER\wincmd.ini`)
e le grammatiche dei colori di Visual Studio Code; i temi di Visual Studio
Code solo quando chiedi di importarne uno.

**Claude Code.** Se usi Claude Code, HugeCommander legge sul tuo computer
le sue chat (`%USERPROFILE%\.claude\projects`: la cartella, il titolo, il ramo
git e la data di ognuna) per mostrarle raggruppate per area di lavoro. Quando
apri «Immagini e video della chat», cerca nel testo di quella chat i percorsi
dei file da mostrare, finché la finestra è aperta. Non invia le chat da nessuna
parte e non le modifica. Le sposta nel Cestino solo se lo chiedi (Canc, dopo una
conferma), con la loro cronologia dei file e i loro file temporanei
(`%TEMP%\claude`); lo stesso per i resti di chat già cancellate («Pulisci i
resti delle chat cancellate», dopo una conferma). Scrive nelle impostazioni di Claude Code
(`%USERPROFILE%\.claude\settings.json`) solo quando cambi una voce in
Impostazioni › Claude Code e confermi, lasciando il file com'era in
`settings.json.bak`.

**Come cancellare i dati.** Disinstallando HugeCommander dal Microsoft Store,
o cancellando le cartelle `%APPDATA%\HugeCommander`,
`%LOCALAPPDATA%\HugeCommander`, `%TEMP%\HugeCommander`,
`%TEMP%\explorer-remote`, `%TEMP%\explorer-archive` e
`%TEMP%\explorer-git`; le password ricordate si tolgono dal Gestore credenziali di Windows.

**Contatti.** Per domande su questa informativa: supporto@ESEMPIO-DA-DEFINIRE

---

## English

HugeCommander is a file manager that runs entirely on your computer.

**No data collected or sent.** HugeCommander does not collect personal data,
uses no usage statistics, advertising or telemetry, and sends nothing to us
or to third parties. The program never connects to the internet on its own:
it only connects to the shared folders, computers and servers you open (for
example `\\server\share`, or an SFTP, FTP or FTPS server with Ctrl+F). If
that computer or server asks you to sign in, the user name and password you
type go only to it; the program writes the password to no file. If you
choose "Remember my credentials" or "Remember the password", Windows keeps
it in its Credential Manager, where you can remove it. With FTP without TLS
the password travels in clear text, as the connection dialog warns.

**What stays on your computer.** To work, HugeCommander saves a few files on
your computer only:

- `%APPDATA%\HugeCommander\settings.json`: your preferences, favorites,
  saved tabs and searches, the folders open when you last closed it and those
  visited lately, the shortcuts you changed, your user commands, the servers
  you saved (address, user name, key file; never the password) and the ids of
  the Claude Code chats you pinned or archived.
- `%APPDATA%\HugeCommander\tags.json`: only if you give files colored
  tags, the path of each tagged file, its tags and the number Windows uses
  to identify the file (so the tags follow it when it is moved). The tagged
  files themselves are not changed.
- `%APPDATA%\HugeCommander\known_hosts`: the public keys of the SFTP
  servers you accepted and the fingerprint (SHA-256) of the FTPS server
  certificates you accepted although Windows does not recognize them, to
  notice if they change.
- `%APPDATA%\HugeCommander\crash.log`: only if the program closes because of
  an error, the error message and where in the program it happened. It stays
  on your computer: you send it yourself, if you wish, when reporting a
  problem.
- `%APPDATA%\HugeCommander\grammars` and `%APPDATA%\HugeCommander\lang`:
  only if you put files there yourself (syntax color grammars,
  translations).
- `%APPDATA%\HugeCommander\themes`: the themes you create or import (colors
  and fonts).
- `%LOCALAPPDATA%\HugeCommander\index`: the list of file and folder names on
  the internal drives, for instant search. It can be turned off in the
  settings (Search).
- `%TEMP%\explorer-remote`: copies of the server files you open to view
  them (F3, preview).
- `%TEMP%\explorer-archive`: copies of the files you open from an archive;
  from a password-protected archive the copy is not encrypted. The archive's
  password instead stays only in memory while the program is open.
- `%TEMP%\explorer-git`: the last-commit (HEAD) version of a file you
  compare with "Compare with HEAD".
- `%TEMP%\HugeCommander`: only if one of your user commands uses `%L` or the
  like, the list of selected paths to hand to the program. Lists more than a
  day old are deleted when another one is made.
- `%TEMP%\HugeCommander-admin-….json`: only during "Retry as administrator",
  the paths of the files to retry; deleted at the end.

The copies in `%TEMP%\explorer-remote`, `%TEMP%\explorer-archive` and
`%TEMP%\explorer-git` are deleted when the program starts, once they are
more than a day old.

**What it reads from other programs.** If present, HugeCommander reads
(without changing them) the Total Commander shortcuts
(`%APPDATA%\GHISLER\wincmd.ini`) and the Visual Studio Code color grammars;
Visual Studio Code themes only when you ask to import one.

**Claude Code.** If you use Claude Code, HugeCommander reads its chats on
your computer (`%USERPROFILE%\.claude\projects`: the folder, title, git
branch and date of each) to show them grouped by workspace. When you open
"Images and videos of the chat", it looks in that chat's text for the paths of
the files to show, while the window is open. It does not send the chats
anywhere and does not change them. It moves them to the Recycle Bin only when
you ask (Del, after a confirmation), with their file history and temporary
files (`%TEMP%\claude`); the same goes for what already deleted chats left
behind ("Clean up after deleted chats", after a confirmation). It writes to Claude Code's settings
(`%USERPROFILE%\.claude\settings.json`) only when you change an item in
Settings › Claude Code and confirm, keeping the file as it was in
`settings.json.bak`.

**How to delete the data.** Uninstall HugeCommander from the Microsoft Store,
or delete the folders `%APPDATA%\HugeCommander`,
`%LOCALAPPDATA%\HugeCommander`, `%TEMP%\HugeCommander`,
`%TEMP%\explorer-remote`, `%TEMP%\explorer-archive` and
`%TEMP%\explorer-git`; remembered passwords are removed from Windows' Credential Manager.

**Contact.** For questions about this policy: supporto@ESEMPIO-DA-DEFINIRE
