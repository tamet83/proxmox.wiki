Apache è una delle diverse soluzioni che si possono utilizzare per poter accedere da remoto al NUC utilizzando un reverse proxy.
L'installazione non è particolarmente complicata, come prerequisito è importate avere un proprio dominio. Online esistono diverse piattaforme che permettono di acquistarne uno per pochi euro/anni.
I passi da seguire sono:
 
1. Creare un container LXC in proxmox;
2. Accedere al container tramite la consolle di Proxmox e installare i pacchetti necessari;
3. Impostare un record nelle impostazioni DDNS del dominio
4. Creare dei file .conf specifici per ogni servizio che a cui si vuole accedere dall'esterno. (Inserirò alcuni esempi per diverse tipologie di servici, Proxmox incluso)

**Creare un container LXC**

Non descriverò questa parte perché sul web è davvero pieno di guide. Inoltre, la procedura guidata di proxmox è molto semplice. L'unico consiglio è di impostare un indirizzo IP statico per evitare di assegnarlo dal modem/router (personalmente non amo assegnare gli IP da modem/router quando posso evitare).

Io ad esempio ho usato un container, non privilegiato, basato su Ubuntu 16

**Installare i pacchetti necessari**

Per accedere tramite consolle, i dati sono:

`username: root`

`password: quella_scelta_durante_la_creazione_del_container`

Dopo di che è sufficiente lanciare questi comandi:
`apt-get update`

`apt-get upgrade`

`apt-get install apache2 -y`

`a2enmod proxy proxy_http proxy_ajp rewrite deflate headers proxy_balancer proxy_connect proxy_wstunnel remoteip`

Una volta attivati tutti i pacchetti necessari è sufficiente riavviare il servizio Apache con il seguente comando:

`systemctl restart apache2`

Oltre Apche è necessario installare anche Certbot che si occuperà di creare un certificato SSL tramite Letsencrypt. Per installarlo basta digitare:

`apt install python-certbot-apache`

**Record CNAME**

Siccome nella stra grande maggioranza dei casi tutte le connessioni fornite dai nostri provider non forniscono un IP statico, ovvero ogni volta che si riavvia il modem l'IP assegnato cambia.
Esistono numerosi servizi che permettono di ovviare a queste problematiche, quello che utilizziamo noi nella community di saggiamente è [Duck DNS](https://www.duckdns.org/). Il funzionamento è molto semplice e per capire come impostarlo vi consiglio di leggere come [configurare DuckDNS](https://www.saggiamente.com/2018/06/guida-accedere-dallesterno-ad-home-assistant-via-https-con-un-certificato-ssl-valido/).

Una volta create il servizio DDNS si può poi impostare il record sulle impostazioni del nostro dominio. Non avendo un IP statico il tipo di record si chiama CNAME e deve puntare al sito nome_scelto.duckdns.org.

**NB** è importante creare uno script cron per inviare l'IP che il nostro provider ci assegna al servizio DuckDns. Basta seguire la guida [Linux Cron](https://www.duckdns.org/install.jsp).

Un altro dettaglio da inserire nel record è il nome del sottodimio che utilizzeremo per il file di configurazione di Apache. Un esempio potrebbe essere "proxmox" (senza virgolette) se volessimo accedere dall'esterno alle impostazioni di Proxmox digitando proxmox.miodominio.it

![](https://github.com/tamet83/proxmox/blob/master/Immagini/CNAME.png)

**Creare file .conf per i sottodomini**
Ipotizziamo di aver creato un record nel nostro dominio per proxmox, vediamo cosa bisogna fare per attivare il reverse proxy nel container che abbiamo creato.

I file di configurazione per i sottodomini si trovano in questa directory:

`/etc/apache2/sites-available/`

Quindi ipotizziamo di voler creare un file proxmox.conf, è sufficiente digitare:

`nano /etc/apache2/sites-available/proxmox.conf`

alternativamente è possibile spostarci nella directory digitando i comandi in squenza:

`cd /etc/apache2/sites-available/`

`nano proxmox.conf`

Si aprirà un file vuoto che dovremo compilare con le seguenti righe di codice:

````
<VirtualHost *:80>
    ServerName proxmox.dominio.it
    Redirect / https://proxmox.dominio.it/
</VirtualHost>

<IfModule mod_ssl.c>
    <VirtualHost *:443>
        ServerName proxmox.dominio.it
        SSLEngine on
        SSLProxyEngine on
        SSLProxyVerify none
        SSLProxyCheckPeerCN off
        SSLProxyCheckPeerName off
        ProxyRequests off
        ProxyPreserveHost on
        <Location />
            ProxyPass https://192.168.x.x:8006/
            ProxyPassReverse https://192.168.x.x:8006/
        </Location>
        <LocationMatch ^/(api2/json/nodes/[^\/]+/[^\/]+/[^\/]+/vncwebsocket.*)$>
            ProxyPass wss://192.168.x.x:8006/$1 retry=0
        </LocationMatch>
        <Location /websockify>
            ProxyPass ws://192.168.x.x:8006
            ProxyPassReverse ws://192.168.x.x:8006
        </Location>
        <LocationMatch ^/(api2/json/nodes/[^\/]+/vncwebsocket.*)$>
            ProxyPass wss://192.168.x.x:8006/$1 retry=0
        </LocationMatch>
    </VirtualHost>
</IfModule>
````
**NB** i valori `dominio.it` e `192.168.x.x` vanno cambiati rispettivamente con il nome del vostro dominio e l'indirizzo IP del container LXC che avete creato per Apache.

Controllate di aver adeguato il codice secondo le vostre necessità e salvate digitando: `CTRL+O`, `INVIO`, `CTRL+X`.

Se per creare il file proxmox.conf vi siete spostati nella cartella sites-available utilizzando il comando `cd` potete digitare il seguente comando:

`ls`

il terminale vi mostrerà il contenuto della cartella e tra i file elencati dovreste avere anche `proxmox.conf`

Il passo successivo è quello di attivare il "sito" digitando:

`a2ensite proxmox.conf`

`systemclt restart apache2`

se tutto è andato bene non dovreste avere nessun errore dal terminale. 

In caso contrario il primo passo è quello di controllare se ci sono errori di sintassi digitando:

`apachectl -t`

Il terminale ci dovrebbe indicare in che riga ci sono errori.

Alternativamente, possiamo disabilitare il sito (file .conf) digitando:

`a2dissite proxmox.conf`

`systemctl restart apache2`

e controllare con attenzione il codice nel file .conf per vedere se sono presenti errori. Successivamente va riattivato il sito e riavviato Apache.

Se tutto è andato per il verso giusto bisogna creare un certificato SSL con certbot. Se è la prima volta che viene fatto, nei vari passaggi ci verrà chiesto un indirizzo email valido su cui ci saranno inviati reminder per l'aggiornamento del certificato (di norma ha una validità di 90 giorni).

Per creare il certificato basta digitare:

`certbot`

e seguire le istruzioni a schermo, **facendo attenzione a non attivare l'opzione di redirect**

**Aggiungere altri siti**

Per aggiungere altri sottodomini bisogna:

1. Creare un record CNAME nelle impostazioni del nostro dominio
2. Creare il file .conf e abilitarlo
3. Riavviare Apache
4. Estendere il certificato SSL utilizzando sempre il comando `certbot` e seguendo le istruzioni. (Su questo ultimo punto non so perché ma io ho spesso problemi e alla fine mi ritrovo sempre a dover reinstallare tutto da zero ogni volta che devo aggiungere un nuovo sito)

**CONFIGURAZIONI SITI**

**Home Assistant**

Con questa configurazione è possibile accedere da remoto alla propria istanza di Home Assistant e a tutti gli addon installati (i.e. Deconz, Tautulli, Configurator, ecc.)

````
<VirtualHost *:80>
    ServerName nome_scelto.dominio.it
    Redirect / https://nome_scelto.dominio.it/
</VirtualHost>

<VirtualHost *:443>
  ServerName nome_scelto.dominio.it
  ProxyPreserveHost On
  ProxyRequests off
  ProxyPass /api/websocket ws://192.168.x.x:8123/api/websocket
  ProxyPassReverse /api/websocket ws://192.168.x.x:8123/api/websocket
  ProxyPass / http://192.168.x.x:8123/
  ProxyPassReverse / http://192.168.x.x:8123/
  RewriteEngine on
  RewriteCond %{HTTP:Upgrade} =websocket [NC]
  RewriteRule /(.*)  ws://192.168.x.x:8123/$1 [P,L]
  RewriteCond %{HTTP:Upgrade} !=websocket [NC]
  RewriteRule /(.*)  http://192.168.x.x:8123/$1 [P,L]
</VirtualHost>
````
Ricordarsi di cambiare sempre i valori `nome_scelto.dominio.it` e `192.168.x.x:8123`

Se invece si volesse aumentare la sicurezza e impedire l'accesso alle pagine degli addon è sufficiente aggiungere questa riga di codice nella configurazione sotto la riga contenente il `ServerName`

````
Header always set Strict-Transport-Security "max-age=31536000; includeSubdomains; preload"
Header always set X-Frame-Options DENY
````

**Bitwarden**

````
<VirtualHost *:80>
    ServerName nome_scelto.dominio.it
    Redirect / https://nome_scelto.dominio.it/
</VirtualHost>
<VirtualHost *:443>
       ServerName nome_scelto.dominio.it
       Header always set Strict-Transport-Security "max-age=31536000; includeSubdomains; preload"
       Header always set X-Frame-Options DENY
       ProxyPreserveHost On
       ProxyRequests off
       ProxyPass / http://192.168.x.x/
       ProxyPassReverse / https://192.168.x.x/
       RewriteEngine On
       RewriteCond %{HTTP:Upgrade} =websocket [NC]
       RewriteRule /notifications/hub(.*) ws://192.168.x.x:3012$
</VirtualHost>

````
