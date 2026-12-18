---
title: Problemi noti
alt: /KNOWN-ISSUES#english
---
# HugeCommander — Problemi noti / Known issues

Ultimo aggiornamento / Last updated: 18/12/2026 (versione / version 0.2.4)

- [Italiano](#italiano)
- [English](#english)

---

## Italiano

**Chat di Claude Code: una chat nuova compare al cambio di cartella.** Il
contatore e l'elenco si aggiornano quando la cartella cambia o con Ctrl+R, non
mentre scrivi in Claude. Il formato dei file delle chat non è pubblico: se
Claude Code lo cambia, l'elenco può restare vuoto finché HugeCommander non si
aggiorna.

**Git: la lettera di stato non segue i comandi dati fuori.** Dopo un
`git add` o un `git commit` dati da un terminale, la lettera accanto ai file
resta quella di prima finché la cartella non viene ricaricata (Ctrl+R).

**Lettore di schede USB: espellere la scheda toglie il lettore.** Con un
lettore di schede collegato via USB, «Rimuovi in sicurezza» sulla scheda
scollega l'intero lettore, come fa la «Rimozione sicura dell'hardware» di
Windows: per usarlo di nuovo va ricollegato. In valutazione.

**Cartelle di rete con credenziali diverse: corretto nella 0.1.8.** Il commander ora chiede nome utente e password nella sua finestra e supera il limite di Windows di un solo utente per server. Se succede ancora, segnalalo.

**«Riprova come amministratore» manca nella versione dello Store.** Un'app
dello Store non può riavviarsi da sola come amministratore: quando un file
protetto non si copia o non si cancella, usa la versione zip oppure Esplora
file.

**RAR con password.** I RAR si leggono con il lettore che Windows ha già, che
non apre quelli protetti da password; i RAR non si creano. Zip e 7z con
password funzionano.

**Video HEVC, AV1, VP9 e audio Ogg.** Li riproduce Windows: servono le
estensioni gratuite del Microsoft Store, e l'anteprima dice quale.

**Lettori di schermo.** Narrator, NVDA e JAWS leggono solo il titolo della
finestra: la libreria grafica usata non espone ancora l'interfaccia a Windows.
Contrasto elevato, dimensione del testo di Windows e uso da tastiera invece
funzionano.

**Testo di Windows molto grande.** Sopra il 175% in «Dimensione testo» il
testo può uscire dai pulsanti più piccoli.

**Git LFS: nessuno stato git.** Un repository con Git LFS ha nella sua
configurazione un filtro che fa eseguire programmi: per sicurezza
HugeCommander non legge più lo stato git di quei repository.

Per segnalare un problema: «Segnala un problema» nelle impostazioni del
programma (Ctrl+,).

---

## English

**Claude Code chats: a new chat shows when the folder changes.** The counter
and the list refresh when the folder changes or with Ctrl+R, not while you
write in Claude. The chat files' format is not public: if Claude Code changes
it, the list may stay empty until HugeCommander is updated.

**Git: the status letter does not follow commands run elsewhere.** After a
`git add` or `git commit` run in a terminal, the letter next to the files stays
as it was until the folder is reloaded (Ctrl+R).

**USB card reader: ejecting the card removes the reader.** With a card reader
connected over USB, "Safely remove" on the card disconnects the whole reader,
as Windows' "Safely Remove Hardware" does: plug it in again to use it. Under
evaluation.

**Network folders with different credentials: fixed in 0.1.8.** The commander now asks for user name and password in its own window and gets past Windows' one-user-per-server limit. If it still happens, please report it.

**"Retry as administrator" is missing from the Store version.** A Store app
cannot restart itself as administrator: when a protected file cannot be copied
or deleted, use the zip version or File Explorer.

**Password-protected RAR files.** RAR files are read with the reader Windows
already has, which does not open password-protected ones; RAR files are not
created. Password-protected zip and 7z work.

**HEVC, AV1, VP9 video and Ogg audio.** Windows plays them: they need the free
extensions from the Microsoft Store, and the preview says which one.

**Screen readers.** Narrator, NVDA and JAWS read only the window title: the
graphics library the app uses does not expose its interface to Windows yet.
High Contrast, Windows text size and keyboard use do work.

**Very large Windows text.** Above 175% in "Text size", text can overflow the
smallest buttons.

**Git LFS: no git status.** A repository with Git LFS has a filter in its
configuration that runs programs: for safety HugeCommander no longer reads the
git status of those repositories.

To report a problem: "Report a problem" in the program's settings (Ctrl+,).
