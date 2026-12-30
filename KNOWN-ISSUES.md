---
title: Problemi noti
alt: /KNOWN-ISSUES#english
---
# HugeCommander — Problemi noti / Known issues

Ultimo aggiornamento / Last updated: 30/12/2026 (prossima versione / next version)

- [Italiano](#italiano)
- [English](#english)

---

## Italiano

**Chat di Claude Code: una chat nuova compare al cambio di cartella.** Il
contatore e l'elenco si aggiornano quando la cartella cambia o con Ctrl+R, non
mentre scrivi in Claude. Il formato dei file delle chat non è pubblico: se
Claude Code lo cambia, l'elenco può restare vuoto finché HugeCommander non si
aggiorna.

**Lettore di schede USB: espellere la scheda toglie il lettore.** Con un
lettore di schede collegato via USB, «Rimuovi in sicurezza» sulla scheda
scollega l'intero lettore, come fa la «Rimozione sicura dell'hardware» di
Windows: per usarlo di nuovo va ricollegato. In valutazione.

**Cartelle di rete con credenziali diverse: corretto nella 0.1.8.** Il commander ora chiede nome utente e password nella sua finestra e supera il limite di Windows di un solo utente per server. Se succede ancora, segnalalo.

**«Riprova come amministratore» manca nella versione dello Store.** Un'app
dello Store non può riavviarsi da sola come amministratore: quando un file
protetto non si copia o non si cancella, usa la versione zip oppure Esplora
file.

**Archivi.** I RAR si leggono, anche con password, ma non si creano e non si
modificano. Dentro uno zip, 7z o tar Ctrl+Z non annulla e F6 non sposta: copia,
poi elimina. Per modificarne uno serve spazio libero per una sua copia.

**Video HEVC, AV1, VP9 e audio Ogg.** Li riproduce Windows: servono le
estensioni gratuite del Microsoft Store, e l'anteprima dice quale.

**Lettori di schermo.** La finestra ora si descrive a Windows, ma l'uso con
Assistente vocale, NVDA e JAWS è nuovo e poco provato: se qualcosa non si legge o
si legge male, segnalalo. Non si leggono il testo dentro le immagini e le pagine
dei PDF.

**Finestre a parte e tema.** Se chiudi la finestra principale, editor e
visualizzatore rimasti aperti non seguono più il passaggio di Windows da chiaro a
scuro: basta riaprirli.

**Testo di Windows molto grande.** Sopra il 175% in «Dimensione testo» il
testo può uscire dai pulsanti più piccoli.

**Git: nessuno stato con filtri propri.** Un repository la cui configurazione
fa eseguire programmi (filtri diversi da quello standard di Git LFS) resta senza
stato git, per sicurezza.

Per segnalare un problema: «Segnala un problema» nelle impostazioni del
programma (Ctrl+,).

---

## English

**Claude Code chats: a new chat shows when the folder changes.** The counter
and the list refresh when the folder changes or with Ctrl+R, not while you
write in Claude. The chat files' format is not public: if Claude Code changes
it, the list may stay empty until HugeCommander is updated.

**USB card reader: ejecting the card removes the reader.** With a card reader
connected over USB, "Safely remove" on the card disconnects the whole reader,
as Windows' "Safely Remove Hardware" does: plug it in again to use it. Under
evaluation.

**Network folders with different credentials: fixed in 0.1.8.** The commander now asks for user name and password in its own window and gets past Windows' one-user-per-server limit. If it still happens, please report it.

**"Retry as administrator" is missing from the Store version.** A Store app
cannot restart itself as administrator: when a protected file cannot be copied
or deleted, use the zip version or File Explorer.

**Archives.** RAR files are read, also with a password, but not created or
changed. Inside a zip, 7z or tar Ctrl+Z does not undo and F6 does not move: copy,
then delete. Changing one needs free space for a copy of it.

**HEVC, AV1, VP9 video and Ogg audio.** Windows plays them: they need the free
extensions from the Microsoft Store, and the preview says which one.

**Screen readers.** The window now describes itself to Windows, but use with
Narrator, NVDA and JAWS is new and little tested: if something is not read, or
read wrong, please report it. Text inside images and PDF pages is not read.

**Windows of their own and theme.** Once the main window is closed, the editors
and viewers still open no longer follow Windows' change from light to dark: open
them again.

**Very large Windows text.** Above 175% in "Text size", text can overflow the
smallest buttons.

**Git: no status with filters of your own.** A repository whose configuration
runs programs (filters other than the standard Git LFS one) has no git status, for
safety.

To report a problem: "Report a problem" in the program's settings (Ctrl+,).
