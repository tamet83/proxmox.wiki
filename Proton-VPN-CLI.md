Sebbene sia stata rilasciata una versione beta dell’app ufficiale per Linux, al momento non è ancora compatibile con i sistemi headless (senza interfaccia grafica). Per questo motivo dovremo installare la vecchia versione del client.

[Link alla repo ufficiale GitHub](https://github.com/ProtonVPN/linux-cli-community)  
[Guida ufficiale](https://github.com/ProtonVPN/protonvpn-cli-ng/blob/master/USAGE.md).

Per poter installare la versione command-line di proton bisogna installare le seguenti dipendenze:

* openvpn
* python3.5+
* dialog (opzionale, viene utilizzato per la selezione interattiva)
* pip for python3 (pip3)


## Prerequisiti per la connessione OpenVPN
Su di un container LXC liscio, OpenVPN da qualche problema, in particolare in fase di connessione presenta il seguente errore `Cannot open TUN/TAP dev /dev/net/tun`.
Per ovviare è sufficiente seguire i seguenti passaggi. 

1. Nel nodo PVE creare il seguente file di configurazione:

`nano /usr/share/lxc/config/common.conf.d/02-openvpn-auto-tun.conf`

Al cui interno va inserita questa stringa

`lxc.hook.autodev = /usr/share/lxc/hooks/openvpn-auto-tun`


2. Creare il seguente script:

`nano /usr/share/lxc/hooks/openvpn-auto-tun`

```
#!/bin/bash
cd ${LXC_ROOTFS_MOUNT}/dev
mkdir net
mknod net/tun c 10 200
chmod 0666 net/tun
```

3. Impostare i permessi corretti: 

`chmod 755 /usr/share/lxc/hooks/openvpn-auto-tun`

4. Spegnere e riaccendere il container (non riavviarlo altrimenti non funzionerà)

## Installazione per Debian/Ubuntu

`apt install -y openvpn dialog python3-pip python3-setuptools`

`pip3 install protonvpn-cli`

## Initializzazione
Una volta installati i pacchetti è sufficiente lanciare il comando `protonvpn init`.
Ci verranno richiesti lo **Username** e **Password** di **OpenVPN**,  non quelle del nostro account ProtonVPN.

[Come trovare le credenziali OpenVPN](https://protonvpn.com/support/vpn-login/)


## Lista di comandi utili


- `protonvpn init`  - Initialize ProtonVPN profile. 
- `protonvpn connect, c`  - Select a ProtonVPN server and connect to it. 
- `protonvpn c [servername]` - Connect to a specified server. 
- `protonvpn c -r`  - Connect to a random server.
- `protonvpn c -f`  - Connect to the fastest server.
- `protonvpn c --p2p` -  Connect to the fastest P2P server.
- `protonvpn c --cc [countrycode]` - Connect to the fastest server in a specified country.
- `protonvpn c --sc`  - Connect to the fastest Secure Core server.
- `protonvpn reconnect, r`  - Reconnect or connect to the last server used.
- `protonvpn disconnect, d`  - Disconnect the current session.
- `protonvpn status, s`  - Print connection status.
- `protonvpn configure`  - Change CLI configuration.
- `protonvpn refresh`  - Refresh OpenVPN configuration and server data.
- `protonvpn examples` Print example commands
- `protonvpn --version`  - Display version.
- `protonvpn --help`  - Show help message.    

## Kill Switch

ProtonVPN-CLI ha inclusa una funziona Kill Switch per proteggere i dati in caso dovesse cadere la connessione all VPN.

**Abilitare Kill Switch**
Per abilitare la funzione è sufficiente digitare `protonvpn configure`, selezionare l’opzione `5` per il Kill Switch e confermare l’attivazione scegliendo l’opzione `1` o `2`, a seconda delle nostre necessità:

`1` bloccherà l’accesso dal network a cui si è connessi ed è raccomandato per i computer collegati a reti non protette. (Sconsigliato in caso di macchine headless in quanto blocca tutte le connessioni in entrata e in uscita)

`2` consigliato per le macchine che non lasciano mai le reti sicure.

Dopo aver abilitato la funzione sarà effettiva alla successiva riconnessione.

## Aggiornare protonvpn CLI
Per effettuare l’aggiornamento è sufficiente lanciare il seguente comando:


 `sudo pip3 install protonvpn-cli --upgrade`.

## Disinstallare protonvpn

Per distinstallare ProtonVPN-CLI basta entrare nella configurazione e fare il purge `7`.
Dopo di che è possibile disinstallare il programma con il seguente comando:

`pip3 uninstall protonvpn-cli`

### Auto-connect al boot

1. Come prima cosa bisogna identificare la posizione dell’eseguibile con il seguente comando: 

`which protonvpn`

2. Successivamente basta creare il file service in `/etc/systemd/system`

`nano /etc/systemd/system/protonvpn-autoconnect.service`

3. Add the following contents to this file

   ```
   [Unit]
   Description=ProtonVPN-CLI auto-connect
   Wants=network-online.target

   [Service]
   Type=forking
   ExecStart=/usr/local/bin/protonvpn connect --p2p
   Environment=PVPN_WAIT=300
   Environment=PVPN_DEBUG=1
   Environment=root=user

   [Install]
   WantedBy=multi-user.target
   ```


`PVPN_WAIT=300`  significa che ProtonVPN-CLI aspetterà 300 secondi affinché la connessione si attivi prima di andare in timeout.

Sostituire il percorso dell’eseguibile `protonvpn` nella linea `ExecStart=`  con il percorso ottenuto nello Step 1.

`connect —p2p` è il comando per la connessione al server p2p più veloce. È possibile cambiare l’opzione in base alle esigenze.

4. Ricaricare la configurazione systemd

`systemctl daemon-reload`.

5. Abilitare e avviare il servizio

`systemctl enable protonvpn-autoconnect`

`systemctl enable protonvpn-autoconnect`

