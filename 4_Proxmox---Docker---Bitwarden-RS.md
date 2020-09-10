Bitwarden è un gestore di password opensource che può essere hostato in locale senza doversi appoggiare a cloud esterni.
In questi appunti verrà trattato come poter installare bitwarden in un container Docker che a sua volta è all'interno di un container LXC di Proxmox.
I passaggi da svolgere sono i seguenti:

1. Creazione di un container LXC **privilegiato**;
2. Installazione di Docker e Docker compose;
3. Installazione dell'immagine di [Bitwarden RS](https://github.com/dani-garcia/bitwarden_rs) (una versione alleggerita di bitwarden originale)

**Creazione di un container LXC**

Il container che andremo a creare deve essere **privilegiato** e dobbiamo assicurarci che non venga lanciato una volta terminata l'operazione.

Prima di avviare il container dobbiamo accedere alla Shell del nodo PVE per editare due file:
* modules.conf
* xxx.conf (che è il file di configurazione del container, al posto di xxx andrà sostituito il numero del container)

I comandi da digitare nella Shell sono:

`nano /etc/modules-load.d/modules.conf`

inserendo alla fine queste due righe:
```
aufs
overlay
```

Per la modifica del file di configurazione del container basta digitare:

`nano /etc/pve/lxc/xxx.conf` (cambiare le xxx con il numero del container)

al cui interno andranno inserite le seguenti righe di codice:

```
lxc.apparmor.profile: unconfined
lxc.cgroup.devices.allow: a
lxc.cap.drop:
```

**NB** do per scontato come editare i file con l'editor NANO.

Per sicurezza riavviare Proxmox una volta salvate le modifiche.

**Docker e Docker Compose**

Per l'installazione di Docker bisogna spostarsi nella Console del container appena creato e si può seguire la [guida ufficiale](https://docs.docker.com/install/linux/docker-ce/ubuntu/) per una distribuzione UBUNTU, che verrà riportata di seguito. Sul sito si trovano le guide per altre [distribuzioni LINUX](https://docs.docker.com/engine/install/).

**NB** Di base sia nella Shell che nella Console siamo loggati come amministratori, pertanto i comandi vanno dati senza il prefisso `sudo`. Pertanto, seguendo la guida sul sito ufficiale bisogna ricordarsi di escluderlo dai comandi dati.

Di seguito i passaggi da svolgere:

Aggiornamento della repository
```
apt-get update && apt-get upgrade -y
```
Installazione dei pacchetti necessari
```
apt-get install  apt-transport-https 
apt-get install  ca-certificates 
apt-get install  curl 
apt-get install  gnupg-agent 
apt-get install  software-properties-common
```
Aggiunta della GPG key ufficiale
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add -
```
Verifica del fingerprint 9DC8 5822 9FC7 DD38
```
apt-key fingerprint 0EBFCD88
```
dovremmo ottenere un risultato del genere
```
pub   rsa4096 2017-02-22 [SCEA]
      9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88
uid           [ unknown] Docker Release (CE deb) <docker@docker.com>
sub   rsa4096 2017-02-22 [S]
```
Per installare una repository stabile digitare il seguente comando (quello indicato è per processori x86_64/amd64, per altri processori fare riferimento alla guida ufficiale)
```
dd-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
```
Installiamo il Docker Engine
```
apt-get update
apt-get install docker-ce docker-ce-cli containerd.io
```
Per verificare se docker è stato installato correttamente si può provare a lanciare l'immagine hello-world (a me ogni tanto non ha funzionato, ma l'installazione era andata a buon fine)
```
docker run hello-world
```

A questo punto è possibile scegliere se installare Docker compose e poi installare bitwarden oppure installare direttamente docker compose.

**Docker Compose**

Si può sempre far riferimento alla [guida ufficiale](https://docs.docker.com/compose/install/), riportata di seguito per sistemi Linux.
```
curl -L "https://github.com/docker/compose/releases/download/1.27.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
```
Per verificare l'installazione digitare:
```
docker-compose --version
```

**Bitwarden RS**
Basta digitare:
```
docker pull bitwardenrs/server:latest
```
**NB** Prima di avviare il container creeremo un file di configurazione per far si che Docker avvii in automatico bitwarden e per abilitare l'accesso amministratore.

Creiamo un file di configurazione digitando:

```
nano /docker-compose.yaml
```
e copiamo queste righe al suo interno:

```
version: "3"

services:
  bitwarden:
    image: bitwardenrs/server
    restart: always # Fa ripartire il container ogni volta, ad es. crash o all'avvio del demone di sistema docker.
    volumes:
      - ./bw-data:/data
    ports:
      - "80:80"
      - "3012:3012"
    environment:
      WEBSOCKET_ENABLED: "true" # Required to use websockets
      SIGNUPS_ALLOWED: "true" # set to false to disable signups
	ADMIN_TOKEN=CWA1tDUvDo4SFAExjxxHcYebtkZBSXFPdnC7ICUt1YagqQGQ/n7TThx7mtloH1LE #Codice arbitrario
```

**NB** Per generare un codice casuale è sufficiente lanciare questo comando:
```
openssl rand -base64 48
```
Una volta salvato il file yaml digitare il seguente comando per avviare il container con docker compose:
```
docker-compose up -d bitwarden 
```

Per aggiornare in futuro Bitwarden digitare i seguenti comandi:
```
docker-compose down bitwarden
docker-compose pull bitwarden
docker-compose up -d bitwarden
```