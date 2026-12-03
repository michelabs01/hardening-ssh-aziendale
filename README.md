# 🔐 Protocollo SSH in Azienda: Analisi del Traffico, Hardening e Tunneling

![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![SSH](https://img.shields.io/badge/OpenSSH-Hardening-00C853?style=for-the-badge&logo=linux&logoColor=white) ![Wireshark](https://img.shields.io/badge/Tshark-Traffic_Analysis-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)

Un laboratorio pratico e riproducibile dedicato al protocollo **SSH (Secure Shell)** in ambito enterprise. Il progetto mostra come SSH viene utilizzato quotidianamente in azienda, come analizzarne il traffico sulla rete e come metterlo in sicurezza (*hardening*) passando da una configurazione standard esposta ad attacchi a un server protetto.

---

## 👥 Chi usa SSH in Azienda e Perché

| Ruolo Aziendale | Utilizzo Quotidiano | Rischio se non protetto |
| :--- | :--- | :--- |
| **System Administrator & DevOps** | Amministrazione remota dei server Linux, aggiornamenti e deploy automatizzati. | Compromissione totale dell'infrastruttura tramite accessi `root` o password deboli. |
| **Network & Security Engineer (SOC)** | Gestione apparati di rete, accessi tramite Bastion Host e creazione di tunnel cifrati (*Port Forwarding*). | Intercettazione di sessioni o movimento laterale nella rete interna. |
| **Sviluppatori Software** | Autenticazione sicura sui repository Git aziendali (`git push/pull`) e debug su server di staging. | Furto di chiavi private non protette o esposizione del codice sorgente. |
| **Sistemi Automatizzati (Service Accounts)** | Trasferimento file cifrati (`scp`/`sftp`) e backup incrementali notturni (`rsync` over SSH). | Abuso di account di servizio con privilegi eccessivi. |

---

## ⚖️ Confronto: Prima e Dopo l'Hardening (`/etc/ssh/sshd_config`)

| Controllo di Sicurezza | ❌ Prima (Configurazione Debole) | ✅ Dopo (Server Hardened) |
| :--- | :--- | :--- |
| **Accesso `root`** | `PermitRootLogin yes` (bersaglio diretto di brute-force). | `PermitRootLogin no` (obbligo di utente nominativo + `sudo`). |
| **Autenticazione** | `PasswordAuthentication yes` (vulnerabile a password deboli). | `PasswordAuthentication no` + **Chiavi Ed25519** (`PubkeyAuthentication yes`). |
| **Porta di ascolto** | Porta `22` standard (scansioni continue dai bot). | Porta non standard `2222` + limite tentativi (`MaxAuthTries 3`). |
| **Sessioni inattive** | Nessun timeout (sessioni aperte all'infinito). | Disconnessione automatica (`ClientAliveInterval 300`). |
| **Utenti autorizzati** | Qualsiasi utente di sistema può tentare il login. | Whitelist esplicita (`AllowUsers sysadmin`). |

---

## 🏗️ 1. Infrastruttura Lab e Autenticazione a Chiave Pubblica (Ed25519)

L'ambiente è composto da due container Docker su una rete isolata (`172.30.0.0/24`):
* **`ssh-corp-server` (`172.30.0.10`):** Server Linux aziendale con OpenSSH Server.
* **`ssh-admin-pc` (`172.30.0.100`):** Postazione dell'amministratore con client SSH, Nmap e Tshark.

### 🚀 Quick Start — Come riprodurre il laboratorio

Per riprodurre il laboratorio sul proprio computer (requisiti: **Docker** e **Docker Compose**):

```bash
git clone git@github.com:michelabs01/hardening-ssh-aziendale.git
cd hardening-ssh-aziendale
mkdir -p captures
docker compose up -d --build
docker exec -it ssh-admin-pc bash
```

**Spiegazione dei flag:**
* **`-d`** (`docker compose up`): avvia i container in modalità *detached* (in background), lasciando il terminale disponibile.
* **`--build`** (`docker compose up`): costruisce le immagini Docker partendo dai file `Dockerfile.server` e `Dockerfile.client` prima di avviarle.
* **`-i`** (`docker exec`): mantiene aperto lo standard input (`STDIN`) per poter digitare comandi nel container.
* **`-t`** (`docker exec`): alloca uno pseudo-terminale (`TTY`), offrendo una shell interattiva completa (`bash`).

### Generazione e installazione della chiave crittografica
```bash
ssh-keygen -t ed25519 -C "sysadmin@corp-workstation" -f ~/.ssh/id_ed25519 -N ""
ssh-copy-id -i ~/.ssh/id_ed25519.pub sysadmin@172.30.0.10
```

**Spiegazione dei flag:**
* **`-t ed25519`**: seleziona l'algoritmo crittografico a curva ellittica *Ed25519* (più moderno, rapido e sicuro rispetto al classico RSA).
* **`-C "..."`**: inserisce un commento identificativo alla fine della chiave pubblica per riconoscerne il proprietario.
* **`-f ~/.ssh/id_ed25519`**: specifica il percorso e il nome file della coppia di chiavi generata.
* **`-N ""`**: imposta la passphrase (vuota per automazione nel lab; in produzione si utilizza una passphrase robusta con `ssh-agent`).
* **`-i ~/.ssh/id_ed25519.pub`** (*identity file*): indica il file della chiave **pubblica** da installare in `~/.ssh/authorized_keys` sul server remoto.

![Generazione Chiave Ed25519](assets/01-ssh-keygen.png)

---

## 🔬 2. Analisi del Traffico SSH (`tcpdump` e `tshark`)

Cattura dei pacchetti sulla porta `22` durante una sessione remota e successiva analisi con Tshark:

```bash
# Cattura sul server
tcpdump -i eth0 -nn -w /captures/sessione_ssh.pcap -c 35 port 22

# Connessione ed esecuzione comandi dal client
ssh -i ~/.ssh/id_ed25519 sysadmin@172.30.0.10 "whoami && uname -a && cat /etc/hostname"

# Analisi con Tshark
tshark -r /lab/captures/sessione_ssh.pcap -Y "ssh"
```

**Spiegazione dei flag:**
* **`-i eth0`** (`tcpdump`): ascolta sull'interfaccia di rete principale del server.
* **`-nn`** (`tcpdump`): disabilita la risoluzione inversa DNS e dei nomi delle porte (mostra direttamente IP e numeri di porta).
* **`-w <file>`** (`tcpdump`): salva i pacchetti grezzi in formato `.pcap` per l'analisi successiva.
* **`-c 35`** (`tcpdump`): interrompe automaticamente la cattura dopo `35` pacchetti.
* **`-i <chiave>`** (`ssh`): specifica la chiave privata da usare per l'autenticazione senza password.
* **`-r <file>`** (`tshark`): legge i pacchetti dal file di cattura salvato.
* **`-Y "ssh"`** (`tshark`): applica un *display filter* per isolare i pacchetti del protocollo SSH, evidenziando il banner iniziale in chiaro (`SSH-2.0-...`), lo scambio chiavi (*Key Exchange*) e i successivi pacchetti applicativi completamente cifrati.

![Analisi Traffico SSH](assets/02-ssh-traffic-analysis.png)

---

## 🛡️ 3. Hardening del Server e Verifica dei Controlli

Dopo aver applicato le regole restrittive in `/etc/ssh/sshd_config.d/hardening.conf` (porta `2222`, blocco di `root`, disabilitazione delle password e whitelist `AllowUsers sysadmin`), ho verificato i controlli dalla workstation:

```bash
# 1. Verifica delle porte aperte con Nmap
nmap -p 22,2222 172.30.0.10

# 2. Simulazione attacco/accesso con sola password (bloccato)
ssh -p 2222 -o PubkeyAuthentication=no sysadmin@172.30.0.10

# 3. Accesso autorizzato tramite chiave Ed25519 sulla nuova porta
ssh -p 2222 -i ~/.ssh/id_ed25519 sysadmin@172.30.0.10 "echo 'Accesso sicuro verificato!' && whoami"
```

**Spiegazione dei flag:**
* **`-p 22,2222`** (`nmap`): limita la scansione alle sole porte `22` (vecchia, ora chiusa) e `2222` (nuova porta SSH attiva).
* **`-p 2222`** (`ssh`): indica al client la porta non standard su cui contattare il server SSH.
* **`-o PubkeyAuthentication=no`** (`ssh`): sovrascrive temporaneamente l'opzione di configurazione disabilitando l'uso delle chiavi, dimostrando che il server rifiuta qualsiasi tentativo via password (`Permission denied (publickey)`).

![Test Post-Hardening](assets/03-ssh-hardening-test.png)

---

## 🔒 4. Uso Avanzato in Azienda: SSH Tunneling (Local Port Forwarding)

Per accedere in sicurezza a una dashboard web interna in ascolto esclusivamente su `127.0.0.1:8080` del server (non raggiungibile direttamente dalla rete), ho aperto un tunnel cifrato SSH:

```bash
# Accesso diretto bloccato (Connection refused)
curl http://172.30.0.10:8080

# Apertura del tunnel SSH cifrato
ssh -f -N -L 9090:127.0.0.1:8080 -p 2222 -i ~/.ssh/id_ed25519 sysadmin@172.30.0.10

# Accesso al servizio interno tramite il tunnel locale
curl http://localhost:9090
```

**Spiegazione dei flag:**
* **`-f`** (`ssh`): sposta il processo SSH in background subito dopo l'autenticazione, lasciando libero il terminale.
* **`-N`** (`ssh`): non esegue alcuna shell o comando remoto (utilizzato quando il tunnel serve esclusivamente per l'inoltro del traffico).
* **`-L 9090:127.0.0.1:8080`** (*Local Port Forwarding*): inoltra tutto il traffico inviato alla porta locale `9090` della workstation attraverso il canale SSH cifrato fino all'indirizzo `127.0.0.1:8080` lato server.

![SSH Tunneling](assets/04-ssh-tunneling.png)

---

## 🧹 Pulizia dell'Ambiente

```bash
docker compose down
```
