# Prerequisiti
Per poter proseguire nella guida è necessario aver definito una cartella per i download del client torrent ed aver montato le cartelle di rete del nas in cui spostare i file una volta scaricati.
Una mini guida è consultabile qui

## Sonarr
### 1. Aggiungere la directory di Sonarr
Questa parte è relativa ad un CT su base Debian10, per altre basi è possibile seguire le indicazioni su [questa pagina](https://www.mono-project.com/download/stable/#download-lin)

```
apt install apt-transport-https dirmngr gnupg ca-certificates
apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF

echo "deb https://download.mono-project.com/repo/debian stable-buster main" | tee /etc/apt/sources.list.d/mono-official-stable.list

apt update
```

### 2. Aggiornare il sistema e installare Sonarr**

```
apt update
apt install nzbdrone
```

### 3. Abilitare avvio automatico
Prima di avviare Sonarr creiamo un file .service per l’autostart

`nano /etc/systems/system/sonarr.service`

E incollare il seguente contenuto

```
[Unit]
Description=Sonarr Daemon
After=network.target

[Service]
# Change and/or create the required user and group.
User=root #Da notare che in Proxmox il CT è accessibile da root


# The UMask parameter controls the permissions of folders and files created.
#UMask=002

# The -data=/path argument can be used to force the config/db folder
ExecStart=/usr/bin/mono --debug /opt/NzbDrone/NzbDrone.exe -nobrowser

Type=simple
TimeoutStopSec=20
KillMode=process
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Bisogna poi abilitare il servizio con

`systemctl enable sonarr.service`

E avviarlo

`systemctl start sonarr.service`

**NB** Riavviando il CT, dovreste riuscire a raggiungere Sonarr ad uno dei sue indirizzi

```
http://ip_del_ct:8989
```

**Setup**
Per configurare le varie opzioni rimando alla [wiki ufficiale](https://github.com/Sonarr/Sonarr/wiki)

## Radarr
### 1. Download e installazione
Per installare Radarr è sufficiente posizionarsi nella directory root del container e digitare:

```
wget --content-disposition 'http://radarr.servarr.com/v1/update/master/updatefile?os=linux&runtime=netcore&arch=x64'
```

il comando scaricherà il pacchetto di installazione di Radarr che andrà poi estratto con questo comando:

`tar -xvzf Radarr*.linux-core-x64.tar.gz`

Una volta estratto bisogna poi spostarlo nella directory opportuna:

`mv Radarr/ /opt`

### 2. Abilitare avvio automatico
Come per Sonarr prima di avviare Radarr creiamo il file .conf per l’autostart

`nano /etc/systemd/system/radarr.service`

E incollare le seguenti righe di codice

```
[Unit]
Description=Radarr Daemon
After=syslog.target network.target

[Service]
# Change the user and group variables here.
User=root

Type=simple

# NetCore install:
ExecStart=/opt/Radarr/Radarr -nobrowser -data=/home/radarr/.config/Radarr/

TimeoutStopSec=20
KillMode=process
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Bisogna poi abilitare il servizio con

`systemctl enable radarr.service`

E avviarlo

`systemctl start radarr.service`

**NB** Riavviando il CT, dovreste riuscire a raggiungere Sonarr ad uno dei sue indirizzi

```
http://ip_del_ct:8989
```

Per le altre configurazioni rimando alla [wiki ufficiale](https://wiki.servarr.com/Main_Page)

## Jackett
### 1. Download e installazione
Per installare Jackett è sufficiente posizionarsi nella directory root del container e digitare:

```
wget https://github.com/Jackett/Jackett/releases/download/v0.17.242/Jackett.Binaries.LinuxAMDx64.tar.gz
```

il comando scaricherà il pacchetto di installazione di Radarr che andrà poi estratto con questo comando:

`tar -xvzf Jackett.*.LinuxAMDx64.tar.gz`

Per installare Jackett bisogna seguire questi passaggi

* Creare la seguente cartella

`mkdir /opt/Jackett`

* Spostare il contenuto della cartella estratta nella nuova cartella

`mv Jackett/* /opt/Jackett`

### 2. Permessi
Prima di avviare jackett creiamo un nuovo utente e cambiamo i permessi della cartella. Il servizio non può essere avviato usando l’utente root.

`useradd jackett` 
`chown -R jackett:jackett /opt/jackett`

### 3. Avvio automatico
Spostarsi nella cartella creata e lanciare il programma

```
cd /opt/Jackett
./install_service_systemd.sh
```

se tutto è andato bene dovremmo riuscire a raggiungere il servizio al seguente indirizzo:

`http://ip_del_container:9117`

Per ulteriori informazioni basta leggere la [pagina ufficiale](https://github.com/Jackett/Jackett)

## Transmission Daemon
### 1. Installare Transmission
L’installazione del pacchetto in Debian è estremamente semplice, basta semplicemente digitare:

`apt install transmission-daemon`

### 2. Configurazione e modifica del file settings
Prima di iniziare a configurare Transmission è necessario stoppare il demone, da tenere a mente che dovrà essere fatto ogni volta che bisogna apportare delle modifiche.

`systemctl stop transmission-daemon`

Per modificare il file di configurazione è sufficiente digitare:

`nano /etc/transmission-daemon/setting.json`

Per i dettagli su cosa andare a modificare [leggere qui](https://linuxconfig.org/how-to-set-up-transmission-daemon-on-a-raspberry-pi-and-control-it-via-web-interface)

Tra le diverse impostazioni è necessario definire le cartelle di download e la cartella temporanea. 

### 3. Permessi di scrittura
È importare fornire i permessi di scrittura alle cartelle in quanto il servizio è avviato con l’utente `debian-transmission`. Nel mio caso ho dovuto lanciare questo comando:

`chown debian-transmission:debian-transmission -R /media/download`

`-R` serve per estendere i privilegi anche alle sottocartelle, la struttura delle mie cartelle è la seguente `/media/download/_Temp`.

**NB** per poter listare tutti gli utenti del container è sufficiente lanciare questo comando

`cut -d: -f1 /etc/passwd`

Il comando è molto utile per verificare che user è stato creato per Transmission in modo da poter modificare correttamente i permessi. Ad esempio nel mio caso l’utente è `debian-transmission` ma in altri casi potrebbe essere semplicemente `transmission`.

### 4. Riavviare il servizio
Una volta compiuti questi passi è possibile riavviare il servizio.

`systemctl start transmission-daemon`

se tutto è andato bene dovreste riuscire a raggiungere transmission a questo indirizzo

`http://ip_del_container:9091`


## Flood
Flood è un semplice interfaccia che modifica il front end di Transmission. L’installazione che seguiremo è specifica per sistemi con base Debian 10, per gli altri sistemi indicherò dove recuperare le informazioni, in caso siano disponibili.

### 1. Installare NodeJs e Npm
Sono due dipendenze necessarie all’installazione di Flood. Per una base Debian su Proxmox, dove non si usa il comando sudo è sufficiente digitare questi comandi:

```
curl -sL https://deb.nodesource.com/setup_15.x | bash -
apt install -y nodejs
```

Per altre distribuzioni o sistemi operativi quadrare [quì](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions)

### 2. Creazione dell’utente e installazione di Flood
Per questioni di sicurezza è preferibile far avviare il servizio senza i privilegi di amministratore. Basta digitare:

`useradd --create-home --shell /bin/false flood`

Per installare Flood

`npm i -g flood`

### 3. Abilitare l’avvio automatico
Come per gli altri servizi è necessario creare un file .service anche per flood digitando

`nano /etc/systemd/system/flood.service`

Incollando queste righe di codice

```
[Unit]
Description=Flood Web UI
After=network.target

[Service]
WorkingDirectory=~
ExecStart=/usr/bin/flood —host ip_del_container
User=flood

[Install]
WantedBy=multi-user.target
```

Salviamo il file, abilitiamo e lanciamo il servizio con

```
systemctl enable flood.service
systemctl start flood.service
```

L’interfaccia di grafica è raggiungibile a questo indirizzo

`http://ip_del_container:3000`


Ringrazio @gmcinalli per il supporto nel superare alcuni ostacoli tecnici.