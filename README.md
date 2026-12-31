# Iniziare un nuovo progetto con cicoria e Claude Code

Aggiornata al 31 dicembre 2026.

## Il percorso in breve

Prima si mette alla prova l'idea, poi si verifica con persone vere, e solo dopo si costruisce con più agenti.

1. Crea la cartella del progetto e aprila in cicoria.
2. Fatti interrogare sull'idea con `/grill-with-docs`, rispondendo anche a voce.
3. Salva decisioni e ipotesi in `docs/validation.md`.
4. Verifica fuori da Claude l'ipotesi più rischiosa.
5. Se l'idea regge, definisci l'MVP con una seconda sessione di `/grill-with-docs`.
6. Dividi l'MVP in ticket con shortribs e falli eseguire agli agenti.

| Strumento | A cosa serve | Quando |
| --- | --- | --- |
| [cicoria](https://simonevellei.com/cicoria/docs.html) | Tiene più sessioni di agenti in un solo terminale | Sempre |
| [grill-with-docs](https://github.com/mattpocock/skills) | Ti intervista su un piano e scrive glossario e decisioni | Idea e MVP |
| [tinyasr-mic](https://simonevellei.com/tinyasr-mic) | Trascrive la voce in locale | Risposte lunghe |
| [shortribs](https://simonevellei.com/shortribs/docs.html) | Bacheca di ticket condivisa tra agenti | Costruzione, con due o più agenti |

## Preparazione, una volta sola

Sul PC attuale strumenti e microfono funzionano già. Restano da fare due cose: collegare shortribs a Claude Code e creare il comando con l'avviso sonoro.

### Collegare shortribs

```bash
claude mcp add --scope user shortribs -- shortribs mcp
```

Con `--scope user` vale per tutti i progetti e i worktree. Le sessioni di Claude Code già aperte vanno riavviate.

### Avviso sonoro per iniziare a parlare

tinyasr-mic non segnala quando inizia ad ascoltare. Il comando `ascolta` avvia l'ascolto e un secondo dopo fa suonare un bip tramite Windows: parla dopo il bip.

```bash
mkdir -p ~/.local/bin
cat > ~/.local/bin/ascolta <<'EOF'
#!/usr/bin/env bash
# Uso: ascolta [secondi] [lingua...]
secondi=${1:-15}
shift
[ $# -gt 0 ] || set -- it
# 4 secondi in più: il bip arriva dopo l'avvio dell'ascolto
tinyasr-mic --max-seconds $((secondi + 4)) "$@" &
pid=$!
sleep 1
/mnt/c/Windows/System32/WindowsPowerShell/v1.0/powershell.exe -NoProfile -Command '[console]::beep(880,300)' </dev/null >/dev/null 2>&1 || printf '\a' >&2
wait "$pid"
EOF
chmod +x ~/.local/bin/ascolta
ascolta 5
```

Per far capire "ascoltami" a Claude Code in ogni sessione, aggiungi la regola alle istruzioni globali:

```bash
cat >> ~/.claude/CLAUDE.md <<'EOF'

## Dettatura

Quando scrivo "ascoltami N secondi", esegui `ascolta N` con un timeout di almeno N + 30 secondi. Tratta la trascrizione come un mio messaggio. Se è vuota, dimmelo.
EOF
```

La regola vale dalle sessioni aperte dopo la modifica. Se non senti il bip, controlla volume e uscita audio di Windows.

### Microfono in WSL

Questo passaggio è già fatto sul PC attuale. WSL2 non vede il microfono come hardware, ma WSLg lo espone tramite PulseAudio: serve un plugin che colleghi ALSA, usato da tinyasr-mic, a quel server.

```bash
sudo apt install libasound2-plugins
cat > ~/.asoundrc <<'EOF'
pcm.!default {
    type pulse
    server "unix:/mnt/wslg/PulseServer"
}
ctl.!default {
    type pulse
    server "unix:/mnt/wslg/PulseServer"
}
EOF
tinyasr-mic --max-seconds 10 it
```

Il comando sovrascrive un eventuale `~/.asoundrc` esistente e cambia l'audio predefinito di tutti i programmi ALSA in WSL.

### Installare gli strumenti su un'altra macchina

```bash
curl -fsSL https://simonevellei.com/cicoria/install.sh | sh
curl -fsSL https://simonevellei.com/shortribs/install.sh | sh
curl -fsSL https://raw.githubusercontent.com/henomis/tinyasr-mic/main/install.sh | sh
tinyasr-mic setup it en
```

`grill-with-docs` ha bisogno anche di `grilling` e `domain-modeling`: da sola non funziona.

```bash
git clone --depth 1 https://github.com/mattpocock/skills /tmp/mp-skills
mkdir -p ~/.claude/skills
cp -r /tmp/mp-skills/skills/engineering/{grill-with-docs,domain-modeling} /tmp/mp-skills/skills/productivity/grilling ~/.claude/skills/
```

## Creare il progetto

Il progetto deve essere un repository git con almeno un commit: shortribs salva la bacheca nella cartella git e i worktree partono da un commit.

```bash
mkdir -p ~/projects/nome-progetto && cd ~/projects/nome-progetto
git init
echo "# Nome progetto" > README.md
git add README.md && git commit -m "Initial commit"
cicoria
```

Tieni il progetto nel file system di WSL, non sotto `/mnt/c`, dove git è lento. cicoria apre una sessione con l'agente predefinito, Claude Code: quello che scrivi va a lui.

Per parlare a cicoria premi `ctrl+a`, poi un tasto:

| Tasto | Azione |
| --- | --- |
| `c` | Nuova sessione |
| `a` | Vai alla prossima sessione che ti aspetta |
| `1`-`9` | Vai a una sessione |
| `d` | Apri il diff del file selezionato |
| `m` | Metti in coda un messaggio per l'agente |
| `o` | Elenca i worktree |
| `?` | Tutti i tasti |

## Validare l'idea

`/grill-with-docs` mette alla prova il ragionamento, non la domanda di mercato. Serve a scoprire quali ipotesi verificare con utenti o dati reali.

### 1. Avvia l'intervista

```text
/grill-with-docs Voglio validare un'idea prima di costruire qualsiasi cosa.
Idea: <una frase>
Per chi: <chi ha il problema>
Oggi usano: <alternativa attuale>
So già che: <prove, oppure "ancora niente">
Vincoli: <tempo, budget, competenze>
Interrogami su problema, utenti, alternative, disponibilità a pagare e
ipotesi più rischiose. Niente architettura né tecnologie per ora.
Sfidami, e consigliami di abbandonare l'idea se è debole.
```

### 2. Rispondi per numero

Esempio: `Q1 sì, Q2 no perché..., Q3 non lo so`. Un "sì" accetta la risposta consigliata. Meglio "non lo so" che tirare a indovinare: ogni dubbio è un'ipotesi da verificare.

### 3. Usa la voce per le risposte lunghe

- **Tramite Claude:** scrivi `ascoltami 30 secondi` e parla dopo il bip.
- **Da solo:** scrivi `! ascolta 30` nel prompt di Claude Code e parla dopo il bip. La trascrizione entra nella conversazione.

Di' il numero della domanda a parole: "domanda uno sì, domanda due no perché...". Ricontrolla nomi di file, comandi e termini inglesi, che possono uscire sbagliati.

### 4. Salva il risultato prima di chiudere

La skill scrive solo i termini in `GLOSSARY.md` e le decisioni importanti in `docs/adr/`. Il resto rimane nella chat, quindi chiedi:

```text
Scrivi docs/validation.md: decisioni prese, ipotesi ordinate per rischio,
il test più economico per ciascuna e la soglia per proseguire o abbandonare.
```

### 5. Fai il test più rischioso

Fallo fuori da Claude: interviste, una landing page, una prevendita o il servizio svolto a mano. Se il risultato non raggiunge la soglia, fermati o cambia idea.

### 6. Definisci l'MVP

Se l'idea regge, apri una nuova sessione:

```text
/grill-with-docs Leggi docs/validation.md. Risultati dei test: <risultati>.
Ora interrogami su cosa includere nell'MVP.
```

Alla fine chiedi: `Scrivi docs/mvp.md con ambito, esclusioni e criteri di accettazione.` Poi fai il commit di questi file: un worktree nuovo contiene solo ciò che git traccia.

## Costruire con shortribs

shortribs conviene da due agenti in su. Con uno solo basta chiedere a Claude di realizzare `docs/mvp.md`.

1. **Pianifica.** In una sessione scrivi: `Leggi docs/mvp.md. Crea la bacheca shortribs "mvp" e dividi il lavoro in ticket, con blocchi dove conta l'ordine. Non iniziare a lavorare.`
2. **Controlla il piano.** Esegui `! shortribs ticket list --board mvp` e correggi i ticket prima di partire.
3. **Apri una sessione per agente.** Premi `ctrl+a c`. Se un'altra sessione lavora già in quella cartella, cicoria propone un worktree: rispondi `y`.
4. **Assegna un nome diverso a ogni agente** e mandagli il messaggio qui sotto.
5. **Segui il lavoro.** Con `ctrl+a a` vai da chi ti aspetta, con `ctrl+a d` leggi i diff.
6. **Rivedi e unisci i branch.** Il lavoro è finito quando ready, blocked e claimed sono tutti a 0. shortribs non controlla la qualità e cicoria non unisce i branch: tocca a te, o a un agente a cui lo chiedi.

Messaggio per ogni agente, cambiando il nome:

```text
Sei impl-1. Lavora su un branch tuo. Prendi il prossimo ticket della bacheca
shortribs mvp. Se dipende da altri ticket, integra prima i loro commit.
Completa il ticket, esegui i test, fai il commit e chiudilo indicando branch
e commit nella resolution. Ripeti finché non ci sono ticket pronti.
```

Un agente si ferma anche quando i ticket rimasti sono bloccati. Quando si sbloccano, digli di riprendere.

## Problemi comuni e limiti

| Problema | Cosa fare |
| --- | --- |
| La trascrizione è vuota | Parla dopo il bip e controlla il microfono predefinito di Windows. Se resta vuota, esegui `wsl --shutdown` da PowerShell: chiude tutte le sessioni WSL |
| L'intervista fa tutte le domande insieme, senza consigli | Chiedi a Claude se ha caricato `grilling` e `domain-modeling` |
| shortribs risponde "no default database" | Sei fuori da un repository git |
| shortribs risponde "already holds ticket" | Due agenti hanno lo stesso nome, o uno non ha chiuso il suo ticket |
| Un agente si è chiuso con un ticket in mano | `shortribs ticket release <id>`: le prenotazioni non scadono |

- **shortribs:** un ticket chiuso non si riapre e la bacheca non finisce nei commit. Le decisioni durature vanno nei file del progetto.
- **Privacy:** la voce resta sul PC, ma il testo trascritto nella chat arriva ad Anthropic come ogni messaggio.
- **Dettatura in cicoria:** il sito di tinyasr-mic cita l'opzione `dictate_command`, ma cicoria v0.8.0 non la contiene. Per ora usa `ascolta`.
