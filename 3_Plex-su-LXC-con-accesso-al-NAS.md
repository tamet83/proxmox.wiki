[Plex](https://www.plex.tv/) è un mediacenter cross-platform che permette di organizzare tutte le nostre librerie multimediali in un unico ambiente.
Esiste sia in versione freeware che a pagamento con sottoscrizione mensile o mediante un piano lifetime.
Si presenta con due versioni distinte:
* Server - che ha il compito di analizzare fisicamente le nostre librerie multimediali;
* Player - tramite cui vengono fisicamente riprodotti i contenuti su computer, TV, smartphone e tablet.

Uno dei motivi che mi ha spinto a scegliere la soluzione NUC + Proxmox era quella di svincolare la versione server dal mio vecchio Synology, non più in grado di effettuare transcodifiche "on the fly" dei formati video non supportati dal dispositivo con cui si visualizzano i dati.

Gli obiettivi di questa guida sono:
1. Installare Plex in un container LXC;
2. Poter installare gli aggiornamenti mediante il comando "apt-get upgrade";
3. Abilitare passthrough della GPU a cui sarà demandata la transcodifica dei contenuti multimediali non supportati.

I primi due punti vanno eseguiti nella shell del container, mentre l’ultimo dalla shell del nodo PVE

**Creare un container LXC**

Non descriverò questa parte perché sul web è davvero pieno di guide. Inoltre, la procedura guidata di proxmox è molto semplice. L'unico consiglio è di impostare un indirizzo IP statico per evitare di assegnarlo dal modem/router (personalmente non amo assegnare gli IP da modem/router quando posso evitare).

Io ad esempio ho usato un container, **privilegiato**, basato su Ubuntu 16.
Come risorse ho assegnato 4GB di RAM e 4 Core.

Una volta creato è consigliabile prima di tutto aggiornare lanciando i seguenti comandi:
````
apt-get update
apt-get upgrade -y
````
**Bind Mount**

È una procedura necessaria a permettere l'accesso della versione Server di Plex nel volume del NAS in cui sono presenti i nostri contenuti multimediali.
Come prima cosa è necessario installare il pacchetto CIFS nel container appena creato con questo comando:

`apt-get install cifs-utils`

**NB.** Di norma l'accesso al container avviene tramite account root (ovvero con privilegi di amministratore) pertanto nei comandi lanciati da terminale non servirà il prefisso `sudo`.

Una volta installato il pacchetto dovremo creare una directory al cui interno verrà montato il volume del nostro NAS. Io ad esempio ho creato una cartella `media` al cui interno ho creato altre due cartelle `Film` e `SerieTV`.
Basta dunque lanciare il seguente comando:

````
mkdir /media/film
mkdir /media/serietv
````
**NB.** Per evitare errori meglio evitare di scegliere nomi con degli spazi, lo stesso vale per i nomi delle cartelle sul NAS

Il passo successivo prevede la modifica del file `fstab` aggiungendo queste linee tramite il comando `nano`:
````
//192.168.x.x/film  /media/film  cifs  username=nome_utente,password=password_scelta,iocharset=utf8,sec=ntlmssp 0  0

//192.168.x.x/serietv  /media/serietv  username=nome_utente,password=password_scelta,iocharset=utf8,sec=ntlmssp 0  0

````
Per maggiori dettagli potete approfondire su [questa pagina](https://wiki.ubuntu.com/MountWindowsSharesPermanently)

Prima di procedere, ricordo che sul Nas è necessario creare un utente con lo stesso nome e password indicate nella stringa sopra e sopratutto che abbia accesso al volume in cui abbiamo la nostra libreria di contenuti multimediali.

**Installare Plex**
Come prima cosa basta andare sulla pagina di [download](https://www.plex.tv/media-server-downloads/) della versione server di Plex, selezionare la piattaforma LINUX, scegliere la versione (nel mio caso ho scelto Ubuntu 64 bit per Intell/AMD) e copiare il link per il download.

Nella schell del container basterà digitare il seguente comando seguito dal link appena copiato:

````
wget https://downloads.plex.tv/plex-media-server-new/1.18.5.2309-f5213a238/debian/plexmediaserver_1.18.5.2309-f5213a238_amd64.deb
````

seguito da:

````
dpkg -i plexmediaserver*.deb
````

**Avvio automatico**

Per far avviare automaticamente Plex all'avvio del container digitare i seguenti comandi in successione:
````
systemctl enable plexmediaserver.service
systemctl start plexmediaserver.service
````

**Integrare l'aggiornamento automatico di Plex**

Digitando il comando `dpkg -L plexmediaserver` otterremo a schermo una lista molto lunga di file, scorrendo in basso dovremmo vedere la seguente voce `/etc/apt/sources.list.d/plexmediaserver.list`.
Questo è il file che dobbiamo modificare per far si che lanciando il comando `apt-get upgrade` vengano installate automaticamente le nuove versioni di Plex.

Digitando il comando:

````
nano /etc/apt/sources.list.d/plexmediaserver.list
````

Avremo a schermo le seguenti righe:
````
# When enabling this repo please remember to add the PlexPublic.Key into the apt setup.
# wget -q https://downloads.plex.tv/plex-keys/PlexSign.key -O - | sudo apt-key add -
# deb https://downloads.plex.tv/repo/deb/ public main
````
A questo punto è sufficiente togliere il commento `#` sull'ultima riga, salvare il file e lanciare i seguenti comandi:

````
apt-get install gnupg
wget -q https://downloads.plex.tv/plex-keys/PlexSign.key -O - | sudo apt-key add -
````
A questo punto possiamo lanciare il comando `apt-get update` e dovremmo vedere nella lista dei pacchetti aggiornabili anche Plex.

**Abilitare il Passthrough della GPU**

La prima parte di questo passaggio va eseguito nella **Shell del nodo PVE** di Proxmox.
Lanciare i seguenti comandi:

````
apt-get update
apt-get install i965-va-driver
````
Per controllare se i drivers siano stati installati correttamente e che funzionino basta installare il pacchetto vainfo con il comando `apt-get install vainfo` e successivamente digitare semplicemente `vainfo` ottenendo un output di questo tipo:

````
error: can't connect to X server!
libva info: VA-API version 1.4.0
libva info: va_getDriverName() returns 0
libva info: Trying to open /usr/lib/x86_64-linux-gnu/dri/i965_drv_video.so
libva info: Found init function __vaDriverInit_1_4
libva info: va_openDriver() returns 0
vainfo: VA-API version: 1.4 (libva 2.4.0)
vainfo: Driver version: Intel i965 driver for Intel(R) Coffee Lake - 2.3.0
vainfo: Supported profile and entrypoints
      VAProfileMPEG2Simple            : VAEntrypointVLD
      VAProfileMPEG2Simple            : VAEntrypointEncSlice
      VAProfileMPEG2Main              : VAEntrypointVLD
      VAProfileMPEG2Main              : VAEntrypointEncSlice
      VAProfileH264ConstrainedBaseline: VAEntrypointVLD
      VAProfileH264ConstrainedBaseline: VAEntrypointEncSlice
      VAProfileH264ConstrainedBaseline: VAEntrypointEncSliceLP
      VAProfileH264Main               : VAEntrypointVLD
      VAProfileH264Main               : VAEntrypointEncSlice
      VAProfileH264Main               : VAEntrypointEncSliceLP
      VAProfileH264High               : VAEntrypointVLD
      VAProfileH264High               : VAEntrypointEncSlice
      VAProfileH264High               : VAEntrypointEncSliceLP
      VAProfileH264MultiviewHigh      : VAEntrypointVLD
      VAProfileH264StereoHigh         : VAEntrypointVLD
      VAProfileVC1Simple              : VAEntrypointVLD
      VAProfileVC1Main                : VAEntrypointVLD
      VAProfileVC1Advanced            : VAEntrypointVLD
      VAProfileNone                   : VAEntrypointVideoProc
      VAProfileJPEGBaseline           : VAEntrypointVLD
      VAProfileJPEGBaseline           : VAEntrypointEncPicture
      VAProfileVP8Version0_3          : VAEntrypointVLD
      VAProfileHEVCMain               : VAEntrypointVLD
      VAProfileHEVCMain10             : VAEntrypointVLD
      VAProfileVP9Profile0            : VAEntrypointVLD
      VAProfileVP9Profile2            : VAEntrypointVLD
````

Ora possiamo passare alla configurazione del passthrough della GPU al container Plex.
Per prima cosa bisogna identificare i parametri della scheda video digitando:

````
ls -l /dev/dri
````
Ottenendo come output:

````
total 0
drwxr-xr-x 2 root root         80 Feb  4 20:35 by-path
crw-rw---- 1 root video  226,   0 Feb  4 20:35 card0
crw-rw---- 1 root render 226, 128 Feb  4 20:35 renderD128
````

Annotate i numeri associati alla scheda video:
* La card0 ha come ID 226, 0
* Il renderD128 ha come ID 226, 128

Per abilitare il passthrough bisogna editare il file xxx.conf, dove xxx rappresenta il container in cui abbiamo installato Plex.
Per editare il file basta digitare:

````
nano /etc/pve/lxc/100.conf
````

e aggiungere le seguenti righe:

````
lxc.cgroup.devices.allow = c 226:0 rwm
lxc.cgroup.devices.allow = c 226:128 rwm
lxc.cgroup.devices.allow = c 29:0 rwm
lxc.autodev: 1
lxc.hook.autodev:/var/lib/lxc/100/mount_hook.sh
````
Da notare che l'ultima linea richiama lo script che andremo a creare con i seguenti comandi:

````
nano /var/lib/lxc/xxx/mount_hook.sh
````
**NB.** sostituire le `xxx` con il numero del container Plex

aggiungiamo le seguenti righe e salviamo:

````
    mkdir -p ${LXC_ROOTFS_MOUNT}/dev/dri
    mknod -m 666 ${LXC_ROOTFS_MOUNT}/dev/dri/card0 c 226 0
    mknod -m 666 ${LXC_ROOTFS_MOUNT}/dev/dri/renderD128 c 226 128
    mknod -m 666 ${LXC_ROOTFS_MOUNT}/dev/fb0 c 29 0
````

Per rendere il file eseguibile basta digitare:

````
chmod 755 /var/lib/lxc/xxx/mount_hook.sh
````

A questo punto, per verificare che sia tutto funzionante basta avviare la riproduzione di un video da un dispositivo forzando la codifica. Nella bacheca di Plex dovremmo vedere le seguenti informazioni:

![](https://github.com/tamet83/proxmox/blob/master/Immagini/Transcodifica.JPG)