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
6. [Tailscale senza toccare l'IP pubblico: PC con IP statico e split tunnel](#tailscale-senza-toccare-lip-pubblico-pc-con-ip-statico-e-split-tunnel)
7. [Intel AMT (gestione a PC spento) – opzionale](#intel-amt-gestione-a-pc-spento--opzionale)
8. [Checklist di sicurezza](#checklist-di-sicurezza)
9. [Domande frequenti](#domande-frequenti)
10. [Verifica del file (SHA-256)](#verifica-del-file-sha-256)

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

## Tailscale senza toccare l'IP pubblico: PC con IP statico e split tunnel

### Il problema

Immagina un PC che esce su internet sempre con lo stesso **indirizzo IP pubblico statico**, per esempio `203.0.113.10`. Alcuni servizi esterni (banche, gestionali, firewall di clienti, API) accettano connessioni **solo** da indirizzi inseriti in un elenco autorizzato (*whitelist* o *allowlist*). Se il PC si presenta con un IP diverso, il servizio rifiuta la connessione.

Molte VPN tradizionali fanno passare tutto il traffico internet nel loro tunnel e quindi cambiano l'IP pubblico. Tailscale, per impostazione predefinita, **non funziona così**: quando lo avvii aggiunge soltanto i percorsi verso i dispositivi della tua rete privata. Il traffico verso tutti gli altri siti e servizi continua a uscire dalla connessione normale, con lo stesso IP statico.

Due indirizzi da non confondere:

- **IP pubblico** (es. `203.0.113.10`): è quello che vedono i servizi su internet. Di solito il provider lo assegna al router, oppure direttamente al PC.
- **IP Tailscale** (es. `100.x.y.z`): esiste solo all'interno della tua rete privata Tailscale, chiamata *tailnet*. I servizi esterni che raggiungi direttamente non lo vedono.

### Come Tailscale instrada il traffico di default

Tailscale usa di default il cosiddetto **split tunnel**: solo una parte del traffico passa nella VPN. Il sistema operativo sceglie il percorso in base alla destinazione.

- Passa nel tunnel cifrato **WireGuard** solo il traffico verso la tailnet:
  - indirizzi IPv4 Tailscale: `100.64.0.0/10`, cioè da `100.64.0.0` a `100.127.255.255`;
  - indirizzi IPv6 Tailscale: `fd7a:115c:a1e0::/48`;
  - nomi **MagicDNS** dei tuoi dispositivi, come `mio-pc.tailXXXXX.ts.net`, che vengono tradotti in questi indirizzi.
- Tutto il resto usa la connessione normale e conserva l'IP statico: siti web, servizi esterni, stampanti e altri dispositivi della rete locale.

```mermaid
flowchart LR
    PC["PC con IP pubblico statico<br/>203.0.113.10"] --> D{"Qual è la destinazione?"}
    D -->|"100.64.0.0/10, fd7a:115c:a1e0::/48<br/>oppure *.ts.net"| TS["Tunnel WireGuard"]
    TS --> TN["Rete privata Tailscale<br/>es. mio-pc.tailXXXXX.ts.net"]
    D -->|"Qualsiasi altro sito o servizio"| NET["Connessione normale"]
    NET --> EXT["Servizi esterni:<br/>vedono 203.0.113.10"]
```

Questo vale finché non selezioni un **exit node**. Un exit node è un dispositivo della tailnet usato come uscita verso internet: quando lo attivi, tutto il traffico internet passa da lì e i servizi esterni vedono l'IP pubblico dell'exit node. Senza exit node, l'IP pubblico non cambia. Anche i pacchetti cifrati di Tailscale, del resto, viaggiano sulla tua connessione internet normale.

### Checklist: Tailscale installato sul PC con IP statico

Su Windows il menu si apre dall'icona di Tailscale nell'area di notifica, in basso a destra vicino all'orologio (a volte è nascosta sotto la freccia delle icone nascoste). Le diciture possono cambiare leggermente tra una versione e l'altra. I comandi alternativi si possono eseguire da Prompt dei comandi o da PowerShell; su Linux anteponi `sudo` ai comandi `tailscale set`.

1. **Nessun exit node (il controllo più importante).**
   - **Windows, interfaccia grafica:** apri il menu Tailscale → *Exit node* (o *Use exit node*) → **None**. Se nel menu non compare la voce, probabilmente nella tua rete non ci sono exit node disponibili.
   - **macOS:** menu Tailscale nella barra in alto → *Exit Nodes* → **None**.
   - **Riga di comando:**

     ```shell
     tailscale set --exit-node=
     ```

   - Disattiva anche *Run exit node*, se è attivo su questo PC. Questa voce è diversa: permette ad **altri** dispositivi di uscire su internet attraverso il tuo PC. Non cambia l'IP visto dai servizi quando è questo PC a contattarli, ma su un PC con IP autorizzato è meglio non permetterlo senza un motivo preciso.
   - L'opzione **"Allow LAN access"** (*Allow local network access* su Windows) riguarda **solo** chi usa un exit node. Con un exit node attivo, per impostazione predefinita anche la rete locale (stampante, NAS) diventa irraggiungibile; questa opzione crea un'eccezione soltanto per la rete locale, mentre il resto di internet continua a passare dall'exit node. **Non** ripristina quindi l'IP statico verso i servizi esterni. Senza exit node non ha effetto: la rete locale funziona già normalmente.

2. **Non accettare le subnet pubblicate da altri dispositivi.** Un dispositivo Tailscale può fare da *subnet router*, cioè annunciare agli altri una rete raggiungibile attraverso di lui, per esempio `192.168.1.0/24` o `10.0.0.0/8`. Se il tuo PC accetta queste rotte e la subnet coincide con una rete che usi tu, parte del traffico locale o diretto a un'altra VPN può finire nel tunnel Tailscale. I client grafici di **Windows e macOS accettano queste rotte per impostazione predefinita**, mentre **Linux no**.
   - **Windows e macOS, interfaccia grafica:** nelle preferenze/impostazioni del menu Tailscale togli la spunta a **Use Tailscale subnets**.
   - **Riga di comando:**

     ```shell
     tailscale set --accept-routes=false
     ```

   - Conseguenza: non raggiungerai più i dispositivi accessibili solo tramite un subnet router. I dispositivi su cui è installato Tailscale, compresa la regia, restano raggiungibili.

3. **DNS (facoltativo).** Il DNS traduce i nomi in indirizzi IP. Con MagicDNS attivo, Tailscale gestisce i nomi della tua rete privata e, di norma, lascia ai DNS abituali gli altri nomi. Cambiare DNS non cambia di per sé l'IP pubblico. Se però vuoi che Tailscale non modifichi affatto il DNS del sistema, oppure hai conflitti con i DNS aziendali:
   - **Windows e macOS, interfaccia grafica:** nelle preferenze/impostazioni del menu Tailscale togli la spunta a **Use Tailscale DNS settings**.
   - **Riga di comando:**

     ```shell
     tailscale set --accept-dns=false
     ```

   - Compromesso: i nomi MagicDNS smettono di funzionare nei programmi del PC. Devi usare l'indirizzo IP Tailscale del dispositivo, che puoi leggere con `tailscale status` o `tailscale ip -4 mio-pc`. Nota che la regia ANIMA AEC viene normalmente aperta con il suo nome `https://mio-pc.tailXXXXX.ts.net/`. Per riattivare MagicDNS: `tailscale set --accept-dns=true`.

Le due impostazioni principali, in un solo comando:

```shell
tailscale set --exit-node= --accept-routes=false
```

Per controllare le impostazioni attuali usa `tailscale get` (aggiungi `sudo` su Linux se serve). Preferisci `tailscale set`, che modifica solo le opzioni indicate.

### Cosa controllare nella console di amministrazione Tailscale

Nella [console di Tailscale](https://login.tailscale.com/admin/machines):

- **Non imporre un exit node con una policy.** Le policy di sistema distribuite con MDM o criteri di gruppo possono forzare un exit node sempre attivo (impostazione `ExitNodeID`). Non applicarle al PC con IP statico. Su quel PC, `tailscale syspolicy list` mostra le policy di sistema attive.
- **Approva solo ciò che serve.** Un dispositivo può diventare exit node o subnet router solo dopo l'approvazione di un amministratore (o tramite una regola automatica `autoApprovers`). Non approvare exit node o subnet inutili, e non configurare questo PC come exit node. Controlla anche gli eventuali *app connector*, che possono instradare attraverso Tailscale il traffico verso specifici domini.
- **Usa ACL o grants** nella [policy di accesso](https://login.tailscale.com/admin/acls) per limitare chi può raggiungere cosa. Per esempio, concedi al PC con IP statico l'accesso alla sola regia sulla porta TCP 443 e concedi l'uso degli exit node (destinazione `autogroup:internet`) solo agli utenti che ne hanno bisogno. Le ACL regolano l'accesso dentro Tailscale: non modificano l'IP pubblico con cui il PC raggiunge direttamente internet.
- **DNS:** nella pagina **DNS**, lascia disattivato *Override DNS servers* se vuoi che gli altri nomi continuino a usare i DNS abituali del PC. Se ti serve un DNS particolare solo per un dominio, usa un DNS limitato a quel dominio (*split DNS*).

### Verificare che l'IP pubblico non cambi

**1. Confronta l'IP pubblico con Tailscale acceso e spento.**

```shell
curl ifconfig.me
```

In Windows PowerShell 5.1 `curl` è un altro nome per `Invoke-WebRequest`. Usa quindi:

```powershell
(Invoke-WebRequest -UseBasicParsing ifconfig.me).Content
```

Oppure usa `curl.exe ifconfig.me`. Se il servizio esterno autorizza un indirizzo IPv4, prova in particolare con `curl -4 ifconfig.me` (`curl.exe -4 ifconfig.me` in PowerShell): se il PC usa IPv6, un sito può mostrare l'indirizzo IPv6 della tua connessione, che è normale e non dipende da Tailscale.

Procedura:

1. Con Tailscale acceso, esegui il comando e annota l'indirizzo.
2. Disconnetti Tailscale dal menu con **Disconnect**, oppure con `tailscale down`, e ripeti il comando. I due risultati devono coincidere con il tuo IP statico.
3. Riconnetti Tailscale dal menu con **Connect**, oppure con `tailscale up`.

Se stai usando proprio Tailscale per controllare quel PC da remoto, disconnettendolo perdi il collegamento: fai questa prova davanti al PC. Se usi solo ANIMA AEC Client, confronta il risultato con l'app chiusa e con l'app connessa.

**2. Controlla lo stato di Tailscale.**

```shell
tailscale status
tailscale netcheck
```

- `tailscale status` elenca i dispositivi della tailnet con i loro indirizzi `100.x` e il tipo di connessione (diretta o tramite relay), ed eventuali exit node.
- `tailscale netcheck` mostra le condizioni della rete fisica: se UDP funziona, gli IP pubblici rilevati e il server relay più vicino. L'indirizzo IPv4 riportato dovrebbe corrispondere all'IP della tua connessione normale. La prova decisiva resta comunque il confronto con `ifconfig.me`.

**3. Controlla la tabella di routing.**

Windows:

```cmd
route print
```

Oppure, in PowerShell, per vedere solo le rotte dell'interfaccia Tailscale:

```powershell
Get-NetRoute -InterfaceAlias Tailscale | Format-Table DestinationPrefix, NextHop, InterfaceAlias
```

Linux:

```shell
ip route
ip route show table 52
ip -6 route show table 52
```

Su Linux `ip route` mostra la tabella principale, dove la riga `default` deve continuare a passare dalla normale scheda Ethernet o Wi-Fi. Tailscale mette le proprie rotte in una tabella separata, la **52**: è normale che non compaiano nel semplice `ip route`.

macOS (con l'app grafica, l'interfaccia di solito si chiama `utun` seguito da un numero):

```shell
netstat -rn
```

Cosa ti aspetti di vedere: sull'interfaccia Tailscale solo indirizzi del tuo stesso PC e degli altri dispositivi Tailscale (`100.64.0.0/10` e `fd7a:115c:a1e0::/48`, spesso come rotte separate per ciascun dispositivo). La rotta predefinita verso internet (`0.0.0.0` con maschera `0.0.0.0`, oppure `default`) deve restare sulla scheda di rete normale. Una rotta generica verso internet sull'interfaccia Tailscale indica di solito un exit node attivo; altre reti private, come `192.168.x.x` o `10.x.x.x`, indicano subnet accettate.

### VPN limitata a una sola applicazione: ANIMA AEC Client

Su un PC con IP statico la soluzione più semplice è **usare solo ANIMA AEC Client portable, senza installare Tailscale**.

L'app integra un proprio nodo Tailscale tramite la libreria `tsnet`:

- Il nodo è **effimero**: di default viene creato all'avvio e rimosso alla chiusura.
- Funziona in **userspace**, cioè interamente dentro un processo dell'app. Non crea una scheda di rete e non installa driver o servizi.
- Apre un **proxy SOCKS** interno in ascolto solo sull'indirizzo di loopback `127.0.0.1`, che non è raggiungibile dalla rete. Lo usa soltanto la sessione dedicata della finestra Electron dell'app, e solo per raggiungere la regia.
- **Non modifica le rotte di sistema, le impostazioni proxy del sistema né il DNS**, e non richiede diritti di amministratore.
- **Non usa mai un exit node.**

```mermaid
flowchart LR
    W["Finestra di ANIMA AEC Client"] --> P["Proxy SOCKS interno<br/>127.0.0.1"]
    P --> T["Nodo tsnet effimero<br/>(userspace)"]
    T -->|"WireGuard"| R["Regia ANIMA AEC<br/>mio-pc.tailXXXXX.ts.net"]
    B["Browser e altre app del PC"] --> N["Connessione normale"]
    N --> E["Servizi esterni:<br/>vedono l'IP statico"]
```

In pratica solo la finestra di ANIMA AEC Client raggiunge la regia. Se apri lo stesso indirizzo in Chrome, Edge o Firefox non la raggiungerai. Il browser usato per il login a Tailscale, gli altri programmi e i servizi esterni continuano a usare la connessione normale e l'IP statico. Questo garantisce il massimo isolamento solo se sul PC non è attivo anche un altro client VPN a livello di sistema: ANIMA AEC Client non disattiva eventuali altre VPN già presenti.

### Alternativa per altre applicazioni: Tailscale userspace come proxy (Linux e macOS)

Se vuoi far usare la tailnet a un altro singolo programma, su Linux o macOS puoi avviare la versione open source di `tailscaled` in modalità userspace. Non crea interfacce di rete: offre un proxy **SOCKS5** e un proxy **HTTP**, che nello stesso esempio condividono la porta `1055`. Su macOS questa modalità richiede il `tailscaled` open source (per esempio quello installato con `brew install tailscale`), non l'app grafica del Mac App Store o la versione autonoma.

```shell
sudo tailscaled --tun=userspace-networking --socks5-server=localhost:1055 --outbound-http-proxy-listen=localhost:1055 &
sudo tailscale up
sudo tailscale set --exit-node= --accept-routes=false
```

Il simbolo `&` avvia `tailscaled` lasciando disponibile il terminale. Attendi un momento prima di eseguire `tailscale up` e completa il login.

Se sul computer è già in esecuzione il servizio Tailscale normale, fermalo prima oppure avvia un'istanza separata, senza diritti di amministratore, con stato e socket propri:

```shell
mkdir -p "$HOME/.tailscale-userspace"
tailscaled --tun=userspace-networking --state="$HOME/.tailscale-userspace/tailscaled.state" --socket="$HOME/.tailscale-userspace/tailscaled.sock" --socks5-server=localhost:1055 --outbound-http-proxy-listen=localhost:1055
```

Lascia aperto quel terminale e, in un secondo terminale, indica sempre lo stesso socket ai comandi del client:

```shell
tailscale --socket="$HOME/.tailscale-userspace/tailscaled.sock" up
tailscale --socket="$HOME/.tailscale-userspace/tailscaled.sock" set --exit-node= --accept-routes=false
tailscale --socket="$HOME/.tailscale-userspace/tailscaled.sock" status
```

Il file di stato conserva il login anche dopo la chiusura. Prima di fermare il processo, usa `tailscale logout` (con `sudo` o `--socket=...`, come sopra) per uscire dall'account.

**Firefox con un profilo dedicato.** Avvia Firefox con `firefox -P` e crea un nuovo profilo. Poi, nel profilo dedicato:

1. Apri *Impostazioni* → *Generale* → *Impostazioni di rete* → *Impostazioni*.
2. Scegli **Configurazione manuale dei proxy**.
3. In *Host SOCKS* inserisci `127.0.0.1` e in *Porta* `1055`; seleziona **SOCKS v5**.
4. Spunta **Proxy DNS quando si usa SOCKS v5** (*Proxy DNS when using SOCKS v5*), così anche i nomi `*.ts.net` vengono risolti attraverso il proxy.
5. Lascia vuoti gli altri campi proxy e conferma.

**Chromium con un profilo dedicato.** La cartella separata è necessaria: se apri Chromium mentre è già in esecuzione con il profilo abituale, la nuova finestra può ignorare le opzioni del proxy.

```shell
chromium --proxy-server=socks5://localhost:1055 --user-data-dir="$HOME/.config/chromium-tailscale"
```

Su Ubuntu il comando può chiamarsi `chromium-browser` o `google-chrome`; su macOS puoi usare `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"` con le stesse opzioni.

**Programmi da terminale.** Per esempio:

```shell
curl --socks5-hostname localhost:1055 https://mio-pc.tailXXXXX.ts.net/
```

Dedica questo profilo **solo alle risorse della tailnet** e usa il browser normale per i servizi esterni che controllano l'IP. Non impostare il proxy nelle impostazioni generali del sistema, altrimenti lo useranno anche altre applicazioni. Con la modalità userspace il normale comando `ping` verso la tailnet non funziona: usa `tailscale ping`.

**Windows:** il client ufficiale Tailscale crea una scheda di rete virtuale (TUN) e agisce su tutto il sistema. Su Windows, per limitare la VPN a una sola applicazione, usa **ANIMA AEC Client portable**.

### Confronto tra le opzioni

| Opzione | Cambia l'IP pubblico? | Diritti di amministratore | Quali app vedono la tailnet |
|---|---|---|---|
| Client Tailscale completo **senza** exit node | **No** | Sì, per l'installazione | Tutte le app del PC |
| Client Tailscale completo **con** exit node | **Sì**: i servizi esterni vedono l'IP dell'exit node | Sì, per l'installazione | Tutte le app del PC; anche il traffico internet passa dall'exit node |
| **ANIMA AEC Client** portable | **No** | **No** | Solo la finestra dell'app, e solo verso la regia |
| Tailscale userspace con proxy SOCKS5 (Linux, macOS) | **No**, senza exit node | Non necessari se avviato con stato e socket propri; possono servire per installare i pacchetti | Solo le app o i profili browser configurati per usare il proxy |

### Domande frequenti su IP statico e routing

**Il servizio esterno vede un IP diverso quando uso Tailscale?** No, se non usi un exit node. Il servizio continua a vedere il tuo IP pubblico statico. Se invece il servizio rifiuta comunque la connessione, controlla exit node, subnet e altre VPN, e verifica che il PC usi lo stesso tipo di indirizzo autorizzato (IPv4 o IPv6).

**MagicDNS può entrare in conflitto con i DNS aziendali o locali?** Sì, in alcuni casi. Un nome breve come `server` può esistere sia nella rete locale sia nella tailnet, e alcuni servizi DNS di Linux possono sovrapporsi nella gestione di `/etc/resolv.conf`. Prova prima a usare il nome completo, per esempio `mio-pc.tailXXXXX.ts.net`, e controlla nella console Tailscale le opzioni DNS e *Override DNS servers*. Se il problema resta, usa `tailscale set --accept-dns=false` oppure ANIMA AEC Client, che non tocca il DNS di sistema.

**Tailscale può convivere con una VPN aziendale?** A volte sì, ma non è garantito. Tailscale instrada solo una piccola parte del traffico, ma molte VPN aziendali bloccano altro traffico, impongono i propri DNS o consentono una sola VPN alla volta. I conflitti sono più probabili se anche l'altra VPN usa indirizzi `100.64.0.0/10`, oppure se attivi un exit node. ANIMA AEC Client e la modalità userspace evitano di creare un'altra interfaccia VPN e spesso aggirano il conflitto, ma non possono superare un blocco imposto dal firewall aziendale. Segui le regole dell'amministratore IT.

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
