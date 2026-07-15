# Sviluppare da remoto con una VPS, agent AI e smartphone

## Schema generale

```text
VPS
├── Projects
│   ├── Repo 1
│   ├── Repo 2
│   └── altri repository
│
├── Dev servers
│   ├── pnpm dev → porta 3000
│   ├── pnpm dev → porta 3001
│   └── altri servizi locali
│
├── Agents
│   ├── Codex CLI
│   └── Claude Code
│
└── CCGram
    └── collega Telegram alle sessioni degli agent
```

Accesso da smartphone:

```text
Browser
└── Tailscale Serve
    └── preview delle applicazioni

Termius
└── Tailscale + SSH
    └── accesso completo alla shell della VPS

Telegram
└── Bot Telegram + CCGram
    └── controllo di Codex dal telefono
```

Il concetto centrale è questo:

> La VPS è il computer di sviluppo sempre acceso. Lo smartphone è il telecomando.

---

# Ruolo dei tre accessi mobile

## Telegram

Serve per parlare con l’agent senza usare un terminale mobile:

- inviare task;
- mandare messaggi vocali;
- seguire l’esecuzione;
- ricevere risposte e notifiche;
- approvare il passaggio finale a commit e pull request.

Flusso:

```text
Telegram
→ Telegram Bot API
→ CCGram
→ Codex dentro tmux
→ repository
```

## Browser

Serve per verificare visivamente le modifiche alle web app:

```text
Browser
→ Tailscale Serve
→ dev server sulla VPS
→ applicazione
```

## Termius

Serve per accedere direttamente alla macchina:

```text
Termius
→ Tailscale
→ SSH
→ shell della VPS
```

Da Termius puoi usare:

- Git;
- tmux;
- Codex;
- Claude Code;
- log;
- processi;
- dev server;
- GitHub CLI.

---

# Tecnologie utilizzate

| Tecnologia      | Ruolo                                               | Link                                                                                                             |
| --------------- | --------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Ubuntu Server   | Sistema operativo della VPS                         | [https://ubuntu.com/server](https://ubuntu.com/server)                                                           |
| GitHub          | Repository remoti e pull request                    | [https://github.com](https://github.com)                                                                         |
| Codex CLI       | Coding agent principale                             | [https://developers.openai.com/codex](https://developers.openai.com/codex)                                       |
| Claude Code     | Coding agent alternativo da terminale               | [https://code.claude.com](https://code.claude.com)                                                               |
| CCGram          | Bridge tra Telegram e coding agent                  | [https://github.com/alexei-led/ccgram](https://github.com/alexei-led/ccgram)                                     |
| tmux            | Sessioni terminale persistenti                      | [https://github.com/tmux/tmux](https://github.com/tmux/tmux)                                                     |
| Tailscale       | Rete privata tra VPS e dispositivi                  | [https://tailscale.com](https://tailscale.com)                                                                   |
| Tailscale Serve | Reverse proxy HTTPS privato per le preview          | [https://tailscale.com/kb/1312/serve](https://tailscale.com/kb/1312/serve)                                       |
| Termius         | Client SSH mobile                                   | [https://termius.com](https://termius.com)                                                                       |
| Wispr Flow      | Dettatura vocale per l'input da mobile               | [https://wisprflow.ai](https://wisprflow.ai)                                                                     |
| systemd         | Mantiene CCGram attivo e lo riavvia automaticamente | [https://systemd.io](https://systemd.io)                                                                         |
| Whisper API     | Trascrizione dei vocali Telegram                    | [https://platform.openai.com/docs/guides/speech-to-text](https://platform.openai.com/docs/guides/speech-to-text) |

---

# 1. Preparazione della VPS

Configurazione consigliata:

```text
Ubuntu 24.04
4 vCPU
8 GB RAM
80 GB SSD o superiore
```

Creare un utente normale, evitando di lavorare come `root`.

Pacchetti base:

```bash
sudo apt update

sudo apt install -y \
  git \
  tmux \
  curl \
  jq \
  ripgrep \
  unzip \
  build-essential \
  ca-certificates \
  gh
```

Directory dei progetti:

```bash
mkdir -p ~/projects
```

Struttura:

```text
/home/dev/projects/
├── repo-1
├── repo-2
└── repo-3
```

---

# 2. Configurazione GitHub

## Chiave SSH della VPS

```bash
ssh-keygen -t ed25519 -C "vps-dev"
```

Visualizzare la chiave pubblica:

```bash
cat ~/.ssh/id_ed25519.pub
```

Aggiungerla su GitHub:

```text
GitHub
→ Settings
→ SSH and GPG keys
→ New SSH key
```

Verifica:

```bash
ssh -T git@github.com
```

Clonazione di un repository:

```bash
cd ~/projects
git clone git@github.com:USERNAME/REPOSITORY.git
```

## GitHub CLI

```bash
gh auth login
gh auth status
```

Configurazione identità Git:

```bash
git config --global user.name "Nome Cognome"
git config --global user.email "email@example.com"
```

---

# 3. Node.js e pnpm

`pnpm` non si installa normalmente con:

```bash
sudo apt install pnpm
```

Con Node.js già disponibile:

```bash
node -v
npm -v
```

Installazione tramite Corepack:

```bash
sudo npm install -g corepack
sudo corepack enable
corepack prepare pnpm@latest --activate
```

Verifica:

```bash
pnpm -v
```

Installazione delle dipendenze:

```bash
cd ~/projects/repo-1
pnpm install
```

---

# 4. Codex CLI

Installazione:

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

Se il comando non viene trovato subito:

```bash
source ~/.bashrc
```

oppure:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Verifica:

```bash
codex --version
```

Avvio:

```bash
cd ~/projects/repo-1
codex
```

---

# 5. Configurazione Codex

File:

```bash
nano ~/.codex/config.toml
```

Configurazione con accesso completo alla VPS dedicata:

```toml
model = "gpt-5.5"
model_reasoning_effort = "medium"

sandbox_mode = "danger-full-access"
approval_policy = "never"

[features]
hooks = true

[projects."/home/dev/projects/repo-1"]
trust_level = "trusted"

[projects."/home/dev/projects/repo-2"]
trust_level = "trusted"
```

`danger-full-access` evita i problemi di Bubblewrap e user namespace incontrati su alcune VPS Ubuntu.

Questa modalità va usata solo su una VPS personale e dedicata, perché concede all’agent accesso completo alla macchina.

Dopo ogni modifica al file bisogna ricreare la sessione Codex.

---

# 6. Sandbox e pericoli degli agent

La configurazione sopra privilegia la praticità:

```toml
sandbox_mode = "danger-full-access"
approval_policy = "never"
```

Questo significa che Codex non gira dentro una sandbox restrittiva. I comandi proposti dall'agent vengono eseguiti con i permessi dell'utente `dev` sulla VPS.

È comodo su una VPS personale, ma aumenta molto il perimetro di rischio.

## Cosa può andare storto senza sandbox

Con `danger-full-access`, un agent può:

- leggere file fuori dal repository corrente;
- modificare o cancellare file in altre directory dell'utente;
- accedere a chiavi SSH, token, file `.env` e configurazioni locali leggibili dall'utente;
- eseguire comandi Git sensibili, inclusi commit, push, checkout e reset, se non viene fermato dalle istruzioni;
- lanciare script di installazione o comandi di package manager con effetti collaterali;
- usare la rete senza un passaggio di approvazione;
- lasciare processi attivi dentro `tmux`;
- propagare un errore su più repository se la VPS contiene molti progetti.

Il rischio principale non è che l'agent "voglia" fare danni, ma che esegua una richiesta ambigua, interpreti male un comando, segua istruzioni malevole presenti in un file o in una pagina web, oppure lanci uno script di terze parti con effetti imprevisti.

## Perché la sandbox aiuta

La sandbox serve a mettere un confine tecnico attorno all'agent:

- limita dove può scrivere;
- impedisce l'accesso libero a parti della macchina fuori dal workspace;
- può bloccare la rete di default;
- forza una richiesta di approvazione quando l'agent deve uscire dai limiti previsti.

Una configurazione più prudente per Codex è:

```toml
sandbox_mode = "workspace-write"
approval_policy = "on-request"
approvals_reviewer = "user"

[sandbox_workspace_write]
network_access = false
```

Con questa modalità Codex può lavorare nel repository, ma deve chiedere conferma per operazioni fuori dal perimetro.

Su Linux la sandbox locale di Codex usa meccanismi del sistema operativo. Su Ubuntu può essere necessario installare `bubblewrap`:

```bash
sudo apt install -y bubblewrap
```

Su alcune VPS Ubuntu possono comparire problemi legati a user namespace o AppArmor. In quel caso si può scegliere tra:

- sistemare Bubblewrap/AppArmor e usare `workspace-write`;
- accettare consapevolmente `danger-full-access` perché la VPS è dedicata, isolata e contiene solo materiale sacrificabile o versionato.

Per Claude Code vale la stessa cautela operativa: se viene lanciato direttamente nella shell della VPS, bisogna ragionare sui permessi effettivi dell'utente che lo esegue. Se serve isolamento forte e uniforme per tutti gli agent, conviene avviarli dentro un container, una VM o un'altra sandbox a livello sistema operativo.

## CCGram, tmux e systemd non sono sandbox

CCGram collega Telegram a una sessione terminale. `tmux` mantiene vive le sessioni. `systemd` riavvia CCGram se cade.

Questi componenti non isolano l'agent.

Il modello reale è:

```text
Telegram
→ CCGram
→ tmux
→ Codex
→ permessi effettivi dell'agent
→ filesystem, rete e repository
```

Quindi, se Codex è configurato con `danger-full-access`, anche un comando arrivato da Telegram può arrivare fino alla VPS con accesso completo da utente `dev`.

Per ridurre il rischio:

- usare sempre un utente non `root`;
- tenere i repository sotto `~/projects`;
- non mettere segreti inutili sulla VPS;
- usare chiavi GitHub con permessi minimi;
- mantenere regole Git permanenti in `AGENTS.md`;
- chiedere all'agent di fermarsi prima di commit, push e pull request;
- preferire `workspace-write` quando la sandbox funziona correttamente sulla VPS.

---

# 7. Regole Git permanenti per Codex

File globale:

```bash
mkdir -p ~/.codex
nano ~/.codex/AGENTS.md
```

Contenuto:

```md
# Personal Codex defaults

When working in a Git repository:

- Never edit files on `main` or `master`.
- Before every requested code, content, UI, config or documentation change, create a new branch.
- Use branch names like `ai/<short-task-slug>`.
- Keep changes focused and minimal.
- Do not commit, push or create a PR until explicitly requested.

Only when I explicitly ask to create a PR:

1. Run the relevant checks.
2. Commit the changes.
3. Push the current branch.
4. Create a draft PR with `gh pr create --draft --fill`.
5. Return to `main`.
6. Run `git pull --ff-only`.

Never merge or force-push.

Always report:

- branch name;
- commit hash;
- checks executed;
- PR URL;
- final current branch.
```

Flusso:

```text
“Implementa questa modifica”
→ creazione branch
→ implementazione
→ test
→ attesa

“Crea PR”
→ commit
→ push
→ draft PR
→ ritorno a main
```

---

# 8. Claude Code

Installazione:

```bash
curl -fsSL https://claude.ai/install.sh | bash
source ~/.bashrc
```

Verifica:

```bash
claude --version
```

Avvio:

```bash
cd ~/projects/repo-1
claude
```

Claude può essere usato direttamente da Termius.

Per mantenere viva la sessione dopo una disconnessione SSH:

```bash
tmux new -s work
```

Dentro:

```bash
cd ~/projects/repo-1
claude
```

Detach:

```text
Ctrl+B
D
```

Rientro:

```bash
tmux attach -t work
```

---

# 9. Regole Git permanenti per Claude

Claude utilizza `CLAUDE.md`.

File globale:

```bash
mkdir -p ~/.claude
nano ~/.claude/CLAUDE.md
```

Contenuto:

```md
# Personal Claude Code defaults

When working in a Git repository:

- Never edit on `main` or `master`.
- Create a branch before every requested modification.
- Use branch names like `ai/<short-task-slug>`.
- Do not commit, push or create a PR until explicitly requested.

When explicitly asked to create a PR:

1. Run relevant checks.
2. Commit the changes.
3. Push the branch.
4. Create a draft PR.
5. Return to `main`.
6. Run `git pull --ff-only`.

Never merge or force-push.
```

Dentro Claude, verificare i file caricati con:

```text
/memory
```

---

# 10. CCGram

CCGram collega i topic Telegram a sessioni terminale nelle quali gira Codex.

## Installazione di `uv`

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.bashrc
```

Installazione Python:

```bash
uv python install 3.14
```

Installazione CCGram:

```bash
uv tool install --python 3.14 ccgram
```

Verifica:

```bash
ccgram --version
```

---

# 11. Configurazione del bot Telegram

Creare il bot tramite:

```text
@BotFather
→ /newbot
```

Creare un gruppo privato Telegram e:

- abilitare i topic;
- aggiungere il bot;
- renderlo amministratore;
- disabilitare la privacy mode tramite `/setprivacy`.

File CCGram:

```bash
mkdir -p ~/.ccgram
nano ~/.ccgram/.env
```

Configurazione:

```env
TELEGRAM_BOT_TOKEN=TOKEN_DEL_BOT
ALLOWED_USERS=TELEGRAM_USER_ID
CCGRAM_GROUP_ID=-100TELEGRAM_GROUP_ID
```

## Recuperare user ID e group ID

Dopo aver scritto un messaggio nel gruppo:

```bash
export TELEGRAM_BOT_TOKEN="TOKEN"

curl -s \
  "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/getUpdates" \
  | jq
```

Esempio:

```json
{
  "from": {
    "id": 123456789
  },
  "chat": {
    "id": -1001234567890,
    "type": "supergroup"
  }
}
```

Quindi:

```env
ALLOWED_USERS=123456789
CCGRAM_GROUP_ID=-1001234567890
```

---

# 12. Hook Codex per CCGram

Installazione:

```bash
ccgram hook --provider codex --install
```

Controllo:

```bash
cat ~/.codex/hooks.json
```

Nel config Codex deve esserci:

```toml
[features]
hooks = true
```

Non usare la vecchia proprietà deprecata:

```toml
codex_hooks = true
```

Gli hook consentono a CCGram di associare la finestra tmux al transcript Codex e inoltrare la risposta completa su Telegram.

---

# 13. Avvio persistente di CCGram con systemd

File:

```bash
sudo nano /etc/systemd/system/ccgram.service
```

Contenuto:

```ini
[Unit]
Description=CCGram Telegram bridge
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=dev
WorkingDirectory=/home/dev/projects
ExecStart=/home/dev/.local/bin/ccgram
Environment=HOME=/home/dev
Environment=PATH=/home/dev/.local/bin:/usr/local/bin:/usr/bin:/bin
Restart=always
RestartSec=5
KillMode=process

[Install]
WantedBy=multi-user.target
```

`KillMode=process` è importante: evita che un riavvio di CCGram termini anche le altre sessioni tmux che contengono i dev server.

Attivazione:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now ccgram
```

Controllo:

```bash
sudo systemctl status ccgram
sudo journalctl -u ccgram -f
```

Architettura:

```text
systemd
└── processo CCGram

tmux session ccgram
└── finestre Codex associate ai topic Telegram
```

---

# 14. Dev server persistenti

Ogni applicazione può avere un dev server separato.

## Primo repository

```bash
tmux new-session -d \
  -s repo-1-dev \
  'cd ~/projects/repo-1 && pnpm dev --host 127.0.0.1 --port 3000'
```

## Secondo repository

```bash
tmux new-session -d \
  -s repo-2-dev \
  'cd ~/projects/repo-2 && pnpm dev --host 127.0.0.1 --port 3001'
```

Controllo:

```bash
tmux ls
```

Esempio:

```text
ccgram
repo-1-dev
repo-2-dev
work
```

Log:

```bash
tmux attach -t repo-1-dev
```

Detach:

```text
Ctrl+B
D
```

---

# 15. Tailscale

Installazione sulla VPS:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

Installare Tailscale anche sul telefono, usando lo stesso account.

Controllo:

```bash
tailscale status
tailscale ip -4
```

---

# 16. Preview con Tailscale Serve

Primo dev server:

```bash
sudo tailscale serve --bg localhost:3000
```

Secondo dev server:

```bash
sudo tailscale serve --bg --https=8444 localhost:3001
```

Controllo:

```bash
tailscale serve status
```

Il browser del telefono può raggiungere le applicazioni solo quando Tailscale è attivo.

## Problema Vite con hostname Tailscale

Errore:

```text
Blocked request. This host is not allowed.
```

In `vite.config.ts`:

```ts
export default defineConfig({
  server: {
    host: "127.0.0.1",
    allowedHosts: ["nome-server.nome-tailnet.ts.net"],
  },
});
```

Poi riavviare il dev server.

---

# 17. Termius

Installare Termius sul telefono e creare un host SSH.

Configurazione:

```text
Address: IP Tailscale della VPS
Port: 22
Username: dev
Authentication: chiave SSH
```

Creare una chiave Ed25519 dentro Termius e copiare la public key nella VPS:

```bash
nano ~/.ssh/authorized_keys
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

Termius entra nella shell normale della VPS. Non entra automaticamente in tmux.

Per comandi rapidi non serve tmux.

Per processi interattivi che devono sopravvivere alla perdita della connessione:

```bash
tmux new -s work
```

Per l'input vocale da mobile dentro Termius è stato usato [Wispr Flow](https://wisprflow.ai/), che detta il testo direttamente nel campo di input della shell.

---

# 18. Trascrizione dei messaggi vocali

In `~/.ccgram/.env`:

## OpenAI

```env
CCGRAM_WHISPER_PROVIDER=openai
OPENAI_API_KEY=...
```

## Groq

```env
CCGRAM_WHISPER_PROVIDER=groq
GROQ_API_KEY=...
```

Riavvio:

```bash
sudo systemctl restart ccgram
```

Dopo la configurazione, un messaggio vocale Telegram viene:

```text
audio
→ trascrizione
→ testo
→ Codex
```

---

# 19. Reset completo di CCGram

Quando topic, binding o sessioni rimangono in uno stato incoerente:

```bash
sudo systemctl stop ccgram
tmux kill-session -t ccgram 2>/dev/null
```

Reset ordinario:

```bash
rm -f ~/.ccgram/session_map.json
rm -f ~/.ccgram/session_map.lock
```

Reset completo dello stato:

```bash
rm -f ~/.ccgram/session_map.json
rm -f ~/.ccgram/session_map.lock
rm -f ~/.ccgram/state.json
rm -f ~/.ccgram/monitor_state.json
rm -f ~/.ccgram/events.jsonl
```

Non cancellare:

```text
~/.ccgram/.env
```

Riavvio:

```bash
sudo systemctl start ccgram
```

Controllo:

```bash
sudo journalctl -u ccgram -n 30 --no-pager
```

Risultato atteso:

```text
Loaded 0 tracked sessions from state
Tmux session 'ccgram' ready
```

Dopo un reset completo conviene eliminare i vecchi topic Telegram e ricrearli.

---

# 20. Alias utili

In `~/.bashrc`:

```bash
alias tls='tmux ls'

alias ccg='tmux attach -t ccgram'

alias repo1dev='tmux attach -t repo-1-dev'
alias repo2dev='tmux attach -t repo-2-dev'

alias repo1git='cd ~/projects/repo-1 && git status'
alias repo2git='cd ~/projects/repo-2 && git status'

alias ts-serve='tailscale serve status'

alias work='tmux attach -t work || tmux new -s work'
```

Ricaricare:

```bash
source ~/.bashrc
```

---

# Utilizzo quotidiano

## Telegram

```text
“Implementa questa modifica”
```

Codex:

```text
crea branch
→ modifica il repository
→ esegue test
→ attende
```

Dopo il controllo:

```text
“Crea PR”
```

Codex:

```text
commit
→ push
→ draft PR
→ checkout main
→ git pull
```

## Browser

Aprire gli URL restituiti da:

```bash
tailscale serve status
```

## Termius

Controllo rapido:

```bash
tmux ls
git status
sudo systemctl status ccgram
tailscale serve status
```

Sessione di lavoro manuale:

```bash
work
cd ~/projects/repo-1
claude
```

---

# Architettura finale

```text
                         SMARTPHONE

Browser
    │
    │ HTTPS tramite Tailscale Serve
    ▼

┌──────────────────────────────────────────────┐
│                    VPS                       │
│                                              │
│  Projects                Dev servers         │
│  ├── Repo 1              ├── pnpm dev :3000  │
│  ├── Repo 2              └── pnpm dev :3001  │
│  └── altri repo                              │
│                                              │
│  Agents                                      │
│  ├── Codex                                   │
│  └── Claude Code                             │
│                                              │
│  CCGram                                      │
│  └── Telegram Bot                            │
│                                              │
│  tmux                                        │
│  ├── sessioni agent                          │
│  ├── dev server                              │
│  └── sessione manuale                        │
└──────────────────────────────────────────────┘
       ▲                              ▲
       │                              │
Tailscale + SSH                 Telegram API
       │                              │
    Termius                        Telegram
```
