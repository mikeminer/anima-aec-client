# ANIMA AEC Client – Anima Elastic Compute

**ANIMA Industrie Cibernetiche S.r.l.s.**

ANIMA AEC è un sistema di controllo remoto sicuro per PC Windows (in particolare PC Intel vPro), costruito su **Tailscale** (rete privata cifrata, zero-trust) e **MeshCentral** (console di gestione open source). ANIMA AEC Client è l'app **portable** per Windows, macOS e Ubuntu che permette di entrare nel sistema da qualsiasi PC, anche senza Tailscale installato e senza diritti di amministratore: basta una chiavetta USB.

Download (ultima versione):

| Sistema | File |
|---|---|
| Windows 10/11 (x64) | [ANIMA-AEC-portable.exe](https://github.com/mikeminer/anima-aec-client/releases/latest/download/ANIMA-AEC-portable.exe) |
| macOS Apple Silicon (M1/M2/M3/M4) | [ANIMA-AEC-macOS-arm64.zip](https://github.com/mikeminer/anima-aec-client/releases/latest/download/ANIMA-AEC-macOS-arm64.zip) |
| macOS Intel | [ANIMA-AEC-macOS-x64.zip](https://github.com/mikeminer/anima-aec-client/releases/latest/download/ANIMA-AEC-macOS-x64.zip) |
| Ubuntu / Linux (x64) | [ANIMA-AEC-linux-x64.AppImage](https://github.com/mikeminer/anima-aec-client/releases/latest/download/ANIMA-AEC-linux-x64.AppImage) |

- Sito: [anima.industriecibernetiche.it](https://anima.industriecibernetiche.it/)

---

## Indice

1. [Perché è meglio di un normale controllo remoto Windows](#perché-è-meglio-di-un-normale-controllo-remoto-windows)
2. [Architettura](#architettura)
3. [Requisiti](#requisiti)
4. [Guida: costruire il sistema passo per passo](#guida-costruire-il-sistema-passo-per-passo)
5. [Usare ANIMA AEC Client dalla chiavetta](#usare-anima-aec-client-dalla-chiavetta)
6. [Intel AMT (gestione a PC spento) – opzionale](#intel-amt-gestione-a-pc-spento--opzionale)
7. [Checklist di sicurezza](#checklist-di-sicurezza)
8. [Domande frequenti](#domande-frequenti)
9. [Verifica del file (SHA-256)](#verifica-del-file-sha-256)

---

## Perché è meglio di un normale controllo remoto Windows

Il "normale" controllo remoto di Windows è il **Desktop remoto (RDP)**, oppure programmi come TeamViewer/AnyDesk. Ecco le differenze principali.

| | Desktop remoto Windows (RDP) esposto o con port forwarding | TeamViewer / AnyDesk | **ANIMA AEC (Tailscale + MeshCentral)** |
|---|---|---|---|
| Porte aperte su internet | Sì (3389), bersaglio costante di attacchi brute force e exploit (es. BlueKeep) | No | **No: nessuna porta in ingresso, né sul PC controllato né sul router** |
| Chi può anche solo "vedere" il servizio | Chiunque su internet | Il servizio del fornitore | **Solo i dispositivi autorizzati nella tua rete privata Tailscale** |
| Server intermedio | – | Server di terzi che gestiscono le sessioni | **La console è tua (self-hosted); il traffico è cifrato end-to-end con WireGuard** |
| Autenticazione | Password Windows | Account del fornitore + ID/password | **Doppio livello: login Tailscale (es. Google con 2FA) + login MeshCentral con verifica in due passaggi** |
| Funziona dietro NAT / Wi-Fi / 4G | Solo con port forwarding o VPN | Sì | **Sì, senza toccare il router** |
| Edizione di Windows | Il server RDP richiede Windows Pro/Enterprise | Qualsiasi | **Qualsiasi** |
| Utente collegato al PC | RDP blocca la sessione locale | Condivide lo schermo | **Condivide lo schermo, oppure sessione separata; vede anche la schermata di login e l'UAC** |
| Oltre al desktop | No | In parte | **Terminale, file manager, gestione processi/servizi, chat, riavvio, Wake-on-LAN, log eventi** |
| Registro delle azioni (audit) | Minimo | Sul cloud del fornitore | **Completo, sulla tua console** |
| Gestione a PC spento/bloccato (Intel AMT) | No | No | **Sì, opzionale, su PC Intel vPro (accensione, BIOS, KVM hardware)** |
| Costi / licenze | Incluso in Windows Pro | Licenza commerciale per uso aziendale | **Software open source; Tailscale gratuito per uso personale** |
| Accesso da un PC qualsiasi | Serve il client RDP + porta aperta o VPN | Serve installare il programma | **ANIMA AEC Client portable da chiavetta, senza installazione né admin** |

In breve: con RDP il tuo PC è **visibile a tutto internet** e la sicurezza dipende da una password. Con ANIMA AEC il PC **non è raggiungibile da nessuno** al di fuori della tua rete privata, ogni accesso richiede due identità distinte, e la console di controllo è tua.

---

## Architettura

```
 PC qualsiasi (chiavetta USB)          Rete privata Tailscale (WireGuard, cifrata)
 ┌───────────────────────────┐        ┌───────────────────────────────────────────┐
 │ ANIMA AEC Client          │        │                                           │
 │  Electron + nodo Tailscale├───────►│  PC controllato (es. Intel i9 vPro)       │
 │  integrato (tsnet,        │ HTTPS  │   ├─ MeshCentral (console "regia", 443)   │
 │  userspace, effimero)     │        │   │    raggiungibile SOLO da Tailscale    │
 └───────────────────────────┘        │   └─ ANIMA Remote Agent (servizio)        │
                                      │                                           │
 Portatile / telefono con Tailscale ─►│  Nessuna porta aperta su internet         │
                                      └───────────────────────────────────────────┘
```

- **Tailscale** crea una rete privata tra i tuoi dispositivi. Le connessioni sono sempre in uscita, quindi funziona dietro NAT, Wi-Fi e reti mobili senza aprire porte.
- **MeshCentral** è la "regia": interfaccia web per desktop remoto, terminale, file e gestione. Ascolta solo sugli indirizzi Tailscale.
- **ANIMA Remote Agent** è l'agente MeshCentral, installato come servizio sul PC da controllare.
- **ANIMA AEC Client** contiene un nodo Tailscale "userspace" (libreria ufficiale `tsnet`): non installa driver né servizi, non richiede admin, e alla chiusura cancella il nodo e tutti i dati temporanei.

La regia può stare sullo stesso PC controllato (configurazione più semplice) oppure su un altro PC/server sempre acceso (necessario se si vuole usare Intel AMT a PC spento).

---

## Requisiti

- PC da controllare con Windows 10/11 (meglio se Intel vPro per la parte AMT opzionale).
- Un account [Tailscale](https://tailscale.com) (gratuito per uso personale). Consigliato il login con un provider (es. Google) con verifica in due passaggi attiva.
- Accesso amministratore al PC da controllare, solo per l'installazione.
- Per il controllo da altri dispositivi: Tailscale installato **oppure** ANIMA AEC Client su chiavetta.

---

## Guida: costruire il sistema passo per passo

Gli esempi usano nomi fittizi: sostituiscili con i tuoi.

- Nome del PC controllato nella rete Tailscale (MagicDNS): `mio-pc.tailXXXXX.ts.net`
- Indirizzo della regia: `https://mio-pc.tailXXXXX.ts.net/`

### 1. Tailscale sul PC da controllare

1. Scarica e installa Tailscale per Windows da <https://tailscale.com/download/windows>, oppure in modo silenzioso da PowerShell come amministratore:

   ```powershell
   $msi = "$env:TEMP\tailscale.msi"
   Invoke-WebRequest https://pkgs.tailscale.com/stable/tailscale-setup-latest-amd64.msi -OutFile $msi
   msiexec /i $msi /qn TS_UNATTENDEDMODE=always TS_NOLAUNCH=1
   ```

2. Collega il PC alla tua rete: `tailscale up --unattended` e completa il login nel browser.
3. Nella [console di Tailscale](https://login.tailscale.com/admin/machines) annota il nome MagicDNS del PC e disattiva la scadenza della chiave (*Disable key expiry*), così non dovrai rifare il login dopo alcuni mesi.

### 2. MeshCentral (la regia)

1. Installa [Node.js LTS](https://nodejs.org/) (MeshCentral 1.3.x richiede Node 22.21.1 o superiore).
2. Da PowerShell come amministratore:

   ```powershell
   mkdir C:\MeshCentral; cd C:\MeshCentral
   npm install meshcentral
   ```

3. Crea `C:\MeshCentral\meshcentral-data\config.json` (esempio minimo e sicuro):

   ```json
   {
     "settings": {
       "cert": "mio-pc.tailXXXXX.ts.net",
       "port": 443,
       "redirPort": 0,
       "mpsPort": 0,
       "WANonly": true,
       "exactPorts": true,
       "selfUpdate": false,
       "autoBackup": { "backupIntervalHours": 24, "keepLastDaysBackup": 14 }
     },
     "domains": {
       "": {
         "title": "ANIMA Industrie Cibernetiche",
         "title2": "ANIMA AEC",
         "newAccounts": false
       }
     }
   }
   ```

   - `redirPort: 0` disattiva l'HTTP in chiaro; `mpsPort: 0` disattiva il server Intel AMT CIRA (vedi sezione AMT).
   - `newAccounts: false` impedisce a chiunque di registrarsi.

4. Crea l'amministratore e installa il servizio:

   ```powershell
   node node_modules\meshcentral --createaccount admin --pass "PASSWORD-LUNGA" --email tu@esempio.it
   node node_modules\meshcentral --adminaccount admin
   node node_modules\meshcentral --install
   ```

   Poi cambia subito la password dall'interfaccia web e attiva la **verifica in due passaggi** (scheda *Il mio account*).

### 3. Firewall: la regia visibile solo da Tailscale

Consenti la porta 443 **solo** dagli indirizzi Tailscale. Non aggiungere regole di blocco sulla stessa porta (in Windows Firewall il blocco prevale sul consenso): senza regola di consenso tutto il resto è già bloccato.

```powershell
New-NetFirewallRule -DisplayName "MeshCentral HTTPS (solo Tailscale)" -Direction Inbound -Action Allow `
  -Protocol TCP -LocalPort 443 -RemoteAddress 100.64.0.0/10,fd7a:115c:a1e0::/48 -Profile Any
```

Controlla anche che non esistano altre regole "node.exe" che consentono tutto in ingresso (vengono create quando Windows chiede "Consenti accesso" al primo avvio di Node).

### 4. L'agente sul PC da controllare

1. Apri `https://mio-pc.tailXXXXX.ts.net/` da un dispositivo collegato a Tailscale. Il certificato è emesso dalla CA privata di MeshCentral: il browser mostra un avviso, è normale. Puoi verificare l'impronta della CA (`meshcentral-data\root-cert-public.crt`).
2. Crea un gruppo dispositivi di tipo *Gestione tramite agente software*.
3. Clicca *Aggiungi agente*, scegli *Windows x86-64*, scarica l'eseguibile ed eseguilo come amministratore sul PC da controllare, poi *Installa*. In alternativa, in modo silenzioso: `meshagent.exe -fullinstall`.
4. Il PC compare online nel gruppo. Clicca sul PC, scheda **Desktop**, **Connetti**.

### 5. Proteggi il PC controllato

- Firewall di Windows attivo su tutti i profili.
- Desktop remoto (RDP) disattivato, oppure limitato agli indirizzi Tailscale.
- Porte Intel AMT/IPMI (16992-16995, 623, 664) mai esposte su internet.
- Aggiornamenti di Windows, BIOS e firmware Intel ME sempre installati.

### 6. (Consigliato) Regole di accesso Tailscale

Nella [policy di accesso](https://login.tailscale.com/admin/acls) puoi fare in modo che i dispositivi "ospite" (come ANIMA AEC Client) raggiungano **solo** la regia e nient'altro. Esempio:

```json
{
  "tagOwners": { "tag:anima-aec": ["autogroup:admin"] },
  "grants": [
    { "src": ["autogroup:member"], "dst": ["*"], "ip": ["*"] },
    { "src": ["tag:anima-aec"], "dst": ["mio-pc"], "ip": ["tcp:443"] }
  ]
}
```

(I tag si applicano ai nodi registrati con una chiave di autenticazione con tag; con il login interattivo il nodo ha i permessi del tuo utente.)

---

## Usare ANIMA AEC Client dalla chiavetta

1. Scarica il file per il tuo sistema (tabella in alto) e copialo su una chiavetta USB.
2. (Opzionale) Accanto all'eseguibile metti un `config.json` con l'indirizzo della tua regia e l'impronta SHA-1 della sua CA:

   ```json
   {
     "regiaUrl": "https://mio-pc.tailXXXXX.ts.net/",
     "caThumbprintSha1": "IMPRONTA-SHA1-DELLA-CA"
   }
   ```

   In alternativa metti accanto all'exe il file `regia-root.cer` esportato dalla regia.
3. Avvia l'app (i file non sono firmati: verifica sempre l'impronta SHA-256 in fondo):
   - **Windows:** avvia l'exe. Se SmartScreen mostra *Windows ha protetto il PC*, clicca *Ulteriori informazioni* → *Esegui comunque*. Log: `%TEMP%\anima-aec.log`.
   - **macOS:** estrai lo zip (Apple Silicon: `arm64`, Intel: `x64`) e tieni `ANIMA AEC.app`, `config.json` ed eventualmente `regia-root.cer` nella stessa cartella. L'app non è notarizzata: al primo avvio clic destro sull'app → *Apri*, oppure dal Terminale nella cartella: `xattr -dr com.apple.quarantine "ANIMA AEC.app"`. Log: `$TMPDIR/anima-aec.log`.
   - **Ubuntu:** `chmod +x ANIMA-AEC-linux-x64.AppImage` e avvialo. Su Ubuntu 22.04/24.04 spesso manca `libfuse2`: senza permessi di amministratore usa `APPIMAGE_EXTRACT_AND_RUN=1 ./ANIMA-AEC-linux-x64.AppImage`, oppure installa `libfuse2`. Log: `/tmp/anima-aec.log`.
4. Premi **Connetti**, accedi a Tailscale nel browser con il tuo account.
5. Si apre la regia: entra con il tuo utente MeshCentral e la verifica in due passaggi.
6. Alla chiusura il nodo Tailscale "effimero" viene rimosso e i dati temporanei cancellati: sul PC e sulla chiavetta non resta alcuna chiave. Se perdi la chiavetta, nessuno può entrare senza le tue credenziali.

Caratteristiche di sicurezza dell'app:

- Nodo Tailscale **effimero**, senza stato persistente (opzione *Ricorda questo dispositivo* disattivata di default).
- Proxy interno in ascolto solo su `127.0.0.1` e verso la sola regia.
- Certificato della regia verificato contro la CA attesa (pinning).
- Navigazione bloccata verso qualsiasi sito diverso dalla regia e dal login di Tailscale; Electron in modalità isolata (contextIsolation, sandbox, niente Node nei contenuti remoti).
- Non richiede diritti di amministratore, non installa driver o servizi.
- Pulsante **Diagnostica** (stato del nodo, IP, DNS, prova TCP, impronte del certificato, ultimo errore, *Copia diagnostica*) e log in `%TEMP%\anima-aec.log`, senza segreti.
- Se `regia-root.cer` non è presente, dopo la connessione l'app scarica la CA dalla regia (`/MeshServerRootCert.cer`) e la accetta solo se l'impronta coincide con `caThumbprintSha1`.

---

## Intel AMT (gestione a PC spento) – opzionale

Sui PC **Intel vPro** il firmware Intel AMT permette accensione/spegnimento, accesso al BIOS e KVM hardware anche con Windows bloccato o spento. MeshCentral lo supporta nativamente.

1. Al boot premi **Ctrl+P** per entrare in MEBx, imposta una password AMT forte e unica, abilita AMT e l'accesso di rete (i nomi dei menu variano col firmware).
2. Nella regia, nel gruppo dispositivi, imposta la policy Intel AMT su **Simple Client Control Mode (CCM)**; conferma sul PC se richiesto.

Limite importante: il firmware AMT **non può usare Tailscale**. Per la gestione a PC spento via Wi-Fi (CIRA) la regia deve essere raggiungibile da internet sulla porta 4433 (con TLS reciproco) ed essere su una macchina diversa dal PC gestito, sempre accesa (es. un piccolo server o VPS). Desktop, file e terminale a PC acceso funzionano invece completamente via Tailscale.

---

## Checklist di sicurezza

- [ ] Login Tailscale con provider protetto da verifica in due passaggi
- [ ] Verifica in due passaggi attiva anche su MeshCentral
- [ ] Porta 443 della regia consentita solo da `100.64.0.0/10` e `fd7a:115c:a1e0::/48`
- [ ] `newAccounts: false`, `redirPort: 0`, `mpsPort: 0` (salvo uso di CIRA)
- [ ] RDP disattivato o limitato a Tailscale; nessuna porta inoltrata sul router
- [ ] Nessuna regola firewall generica "node.exe" che consente tutto
- [ ] Backup automatici di `meshcentral-data` (contiene CA e chiavi: tienili al sicuro)
- [ ] Scadenza chiave Tailscale disattivata solo per i PC fissi, non per i dispositivi ospite
- [ ] Verifica SHA-256 di ANIMA AEC Client prima di eseguirlo

---

## Domande frequenti

**Il PC controllato deve avere porte aperte?** No. Tutte le connessioni Tailscale partono in uscita.

**Funziona se il PC è su Wi-Fi o dietro il router di casa?** Sì, senza configurare il router.

**Serve Windows Pro?** No: MeshCentral funziona con qualsiasi edizione di Windows, a differenza del server RDP.

**Cosa succede se perdo la chiavetta?** Niente: l'app non conserva chiavi. Per entrare servono comunque il tuo login Tailscale e le credenziali MeshCentral.

**Posso usarlo dal telefono?** Sì: installa l'app ufficiale Tailscale e apri l'indirizzo della regia nel browser.

---

## Verifica del file (SHA-256)

v1.1.0:

```
ef7cda7999223b8da9844ba66bc0ed98eca6343e9c1c89c3e4732f83e9036b2d  ANIMA-AEC-portable.exe
e7b43283fb56397b3b02ef896c81eb3290b8713632ef1ea9085b1e1be0a5efd0  ANIMA-AEC-macOS-arm64.zip
84d00daca8402e9094edc3aacea39e28a1dccbda24aa681cc835329e21d46e46  ANIMA-AEC-macOS-x64.zip
8879b81d0ecc126c6eccc06fba3cfaa40631fc9e3ffb4da5d844fe3d24f7cd5a  ANIMA-AEC-linux-x64.AppImage
```

- Windows (PowerShell): `Get-FileHash .\ANIMA-AEC-portable.exe -Algorithm SHA256`
- macOS: `shasum -a 256 ANIMA-AEC-macOS-arm64.zip`
- Ubuntu: `sha256sum ANIMA-AEC-linux-x64.AppImage`

---

© ANIMA Industrie Cibernetiche S.r.l.s. – MeshCentral e Tailscale sono marchi dei rispettivi proprietari.
