# ANIMA AEC Client

Applicazione portable per Windows di ANIMA Industrie Cibernetiche. Permette di accedere ad ANIMA AEC (Anima Elastic Compute) tramite il nodo Tailscale integrato, senza installazione e senza diritti di amministratore. Al primo avvio è necessario accedere a Tailscale.

## Download

[Scarica ANIMA-AEC-portable.exe](https://github.com/mikeminer/anima-aec-client/releases/latest/download/ANIMA-AEC-portable.exe)

## Windows SmartScreen

Il file eseguibile non è firmato digitalmente, quindi Windows SmartScreen potrebbe mostrare l'avviso «Windows ha protetto il PC». Scaricare il file solo da questa pagina o da https://anima.industriecibernetiche.it/ e verificare l'impronta SHA-256 prima di eseguirlo.

## SHA-256 (v1.0.0)

```
af7e94ea169cd0f84f7b69a10c493882d1068345f3a5e34c98bf20e134f56d52  ANIMA-AEC-portable.exe
```

Per verificarlo in PowerShell:

```powershell
Get-FileHash .\ANIMA-AEC-portable.exe -Algorithm SHA256
```
