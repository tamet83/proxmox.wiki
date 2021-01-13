## 1. Creare file con le credenziali
Entrare nella root del nodo PVE e creare la seguente cartella

`mkdir /root/.credenziali/`

Creare il file con le credenziali per accedere alle cartelle di rete sul NAS

`nano /root/.credenziali/credenziali_nas`

All’interno andranno inserite le seguenti informazioni

```
username=username_per_accesso
password=la_password
workgroup=il_workgroup #opzionale, io non l’ho messo
```

Una volta salvato bisogna cambiare i permessi del file con

`chmod 600 /root/.credenziali/credenziali_nas`

**NB** il nome del file e della cartella nascosta possiamo inventarcelo noi, non è obbligatorio seguire i nomi che ho scelto io.

## 2. Creare la cartella di mount
Bisogna creare una cartella per montare il volume di rete all’interno del nodo PVE. Io ne ho create due, una per i film e una per le serie tv, in questo percorso

```
mkdir /mnt/pve/share/film
mkdir /mnt/pve/share/serietv
```

## 3. Montare la cartella di rete
Questo passaggio va fatto nel fastab del nodo, in questo modo ci evitiamo di fare troppi passaggi nei vari container. Il bind delle cartelle ai container è più agevola da fare rispetto al mount e lo si fa con una riga di codice nel file .conf del CT.

Modifichiamo il file fstab con

`nano /etc/fstab`

Inserendo una riga per ogni cartella da montare come nell’esempio:

```
//ip_server/cartella /mnt/pve/share/film cifs user,credentials=/root/.credenziali/credenziali_nas,iocharset=utf8,noperm 0 0
```

per montare il volume è sufficiente digitare

`mount -a`

## 4. Creare la cartella di bind nel container
Per rendere accessibile la cartella appena montata in un container è necessario creare un mount point direttamente nel container.
Per prima cosa bisogna entrare nel container e scegliere dove posizionare questa cartella, nel mio caso l’ho inserita nella cartella di sistema /media

```
mkdir /media/film
mkdir /media/serietv
```

## 5. Eseguire il bind delle cartelle
Per questo passaggio bisogna spostarsi nuovamente nel nodo PVE e aprire il file di configurazione del conainer.

`nano /etc/pve/lxc/xxx.conf`

dove xxx è il numero del container per cui dobbiamo fare il bind.
All’interno del file dobbiamo inserire una riga di codice per ciascun volume da montare indicando la posizione di mount della cartella di rete all’interno del nodo PVE e la posizione della cartella di bind (mp)

```
mp0: /mnt/pve/share/film,mp=/media/film
mp1: /mnt/pve/share/serietv,mp=/media/serietv
```