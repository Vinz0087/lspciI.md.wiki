# Home

Benvenuto! Questo è l'indice dei contenuti disponibili:

## Indice

1. [Comandi per la Gestione dell'Hardware](https://github.com/Vinz0087/lspciI.md/wiki/01.-Comandi-per-la-Gestione-dell'Hardware-in-Linux)
2. [Bus di Messaggi in Linux](#02-bus-di-messaggi-in-linux)
3. [Sequenza di Boot in Linux](#03-sequenza-di-boot-in-linux)
4. [Sequenza di Boot in Linux: Esempio](#04-sequenza-di-boot-in-linux-esempio)
5. [Log di Sistema in Linux](#05-log-di-sistema-in-linux)
6. [I run levels standard](#06-i-run-levels-standard)
7. [Comandi shutdown e wall](#07-comandi-shutdown-e-wall)
8. [Upstart: Come Funziona l'Inizializzazione](#08-upstart-come-funziona-linizializzazione)
9. [systemd: Un Sistema di Inizializzazione](#09-systemd-un-sistema-di-inizializzazione)
10. [ACPI Daemon (acpid) e la Gestione dell'Energia](#10-acpi-daemon-acpid-e-la-gestione-dellenergia)
11. [Gestione delle Partizioni in Linux](#11-gestione-delle-partizioni-in-linux)
12. [Recupero di Partizioni e Tabelle delle Partizioni](#12-recupero-di-partizioni-e-tabelle-delle-partizioni)
13. [Elenco dei File System Montati e le Opzioni di Mount](#13-elenco-dei-file-system-montati-e-le-opzioni-di-mount)
14. [Wiki di LVM (Logical Volume Manager)](#14-wiki-di-lvm-logical-volume-manager)

--------

Certamente! Aggiungerò il comando `pwd` nella sezione appropriata dello schema.

```markdown
# Comandi Principali da Sistemista Linux

| Categoria             | Comando      | Descrizione                                                    | Opzioni Principali                                                                                      |
|-----------------------|--------------|----------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| **File e Directory**  | `ls`         | Elenca i file e le directory                                   | `-l` (dettagliato), `-a` (tutti, inclusi nascosti)                                                      |
|                       | `ll`         | Elenca i file e le directory in formato dettagliato            | -                                                                                                       |
|                       | `ls -lart`   | Elenca i file e le directory ordinati per data in formato dettagliato | -                                                                                                       |
|                       | `cd`         | Cambia directory                                               | -                                                                                                       |
|                       | `pwd`        | Mostra il percorso della directory corrente                    | -                                                                                                       |
|                       | `cp`         | Copia file o directory                                         | `-r` (ricorsivo), `-i` (interattivo)                                                                    |
|                       | `mv`         | Sposta o rinomina file o directory                             | `-i` (interattivo), `-v` (verbose)                                                                      |
|                       | `rm`         | Rimuove file o directory                                       | `-r` (ricorsivo), `-f` (forza)                                                                          |
|                       | `mkdir`      | Crea una nuova directory                                       | `-p` (crea directory annidate)                                                                          |
|                       | `rmdir`      | Rimuove una directory vuota                                    | -                                                                                                       |
|                       | `find`       | Cerca file e directory                                         | `-name` (per nome), `-type` (per tipo)                                                                  |
|                       | `touch`      | Crea un nuovo file vuoto                                       | -                                                                                                       |
|                       | `cat`        | Visualizza il contenuto di un file                             | -                                                                                                       |
|                       | `more`       | Visualizza il contenuto di un file una pagina alla volta       | -                                                                                                       |
|                       | `less`       | Come `more`, ma con funzionalità aggiuntive                    | -                                                                                                       |
|                       | `head`       | Mostra le prime righe di un file                               | `-n` (numero di righe)                                                                                  |
|                       | `tail`       | Mostra le ultime righe di un file                              | `-n` (numero di righe), `-f` (seguire aggiornamenti)                                                    |
| **Permessi e Utenti** | `chmod`      | Cambia i permessi di file e directory                          | `-R` (ricorsivo)                                                                                        |
|                       | `chown`      | Cambia il proprietario di file e directory                     | `-R` (ricorsivo)                                                                                        |
|                       | `chgrp`      | Cambia il gruppo di file e directory                           | `-R` (ricorsivo)                                                                                        |
|                       | `sudo`       | Esegue un comando con privilegi di superutente                 | -                                                                                                       |
|                       | `su`         | Cambia utente                                                 | `-` (imposta ambiente login)                                                                            |
|                       | `useradd`    | Aggiunge un nuovo utente                                       | `-m` (crea home), `-s` (shell)                                                                          |
|                       | `userdel`    | Rimuove un utente                                              | `-r` (rimuove home)                                                                                     |
|                       | `usermod`    | Modifica un utente                                             | `-aG` (aggiunge gruppo)                                                                                 |
|                       | `groupadd`   | Crea un nuovo gruppo                                           | -                                                                                                       |
|                       | `groupdel`   | Rimuove un gruppo                                              | -                                                                                                       |
|                       | `passwd`     | Cambia la password dell'utente                                 | -                                                                                                       |
| **Processi**          | `ps`         | Mostra i processi in esecuzione                                | `-e` (tutti), `-f` (completo)                                                                           |
|                       | `top`        | Visualizza i processi in esecuzione in tempo reale             | -                                                                                                       |
|                       | `htop`       | Come `top`, ma con interfaccia interattiva                     | -                                                                                                       |
|                       | `kill`       | Termina un processo                                            | `-9` (forza)                                                                                            |
|                       | `killall`    | Termina tutti i processi con un dato nome                      | -                                                                                                       |
|                       | `pkill`      | Termina processi per nome o altri attributi                    | -                                                                                                       |
|                       | `bg`         | Riprende un processo in background                             | -                                                                                                       |
|                       | `fg`         | Porta un processo in foreground                                | -                                                                                                       |
|                       | `nice`       | Esegue un comando con priorità modificata                      | `-n` (valore)                                                                                           |
|                       | `renice`     | Cambia la priorità di un processo in esecuzione                | -                                                                                                       |
| **Pacchetti**         | `apt-get`    | Gestisce i pacchetti (installazione, aggiornamento, rimozione) | `install`, `update`, `remove`                                                                           |
|                       | `apt-cache`  | Cerca pacchetti                                               | `search`, `show`                                                                                        |
|                       | `dpkg`       | Gestisce pacchetti Debian                                     | `-i` (installa), `-r` (rimuove)                                                                         |
| **Rete**              | `ifconfig`   | Configura le interfacce di rete                                | -                                                                                                       |
|                       | `ip`         | Mostra o configura le interfacce di rete                       | `addr`, `link`, `route`                                                                                 |
|                       | `ping`       | Verifica la connettività di rete                               | `-c` (conteggio)                                                                                        |
|                       | `netstat`    | Mostra le connessioni di rete                                  | `-t` (TCP), `-u` (UDP), `-p` (PID)                                                                      |
|                       | `ss`         | Mostra le statistiche delle socket                             | `-t` (TCP), `-u` (UDP)                                                                                  |
|                       | `traceroute` | Mostra il percorso verso un host di rete                       | -                                                                                                       |
|                       | `nslookup`   | Interroga il DNS per informazioni                              | -                                                                                                       |
|                       | `dig`        | Interroga il DNS                                               | -                                                                                                       |
|                       | `scp`        | Copia file tra host in rete in modo sicuro                     | `-r` (ricorsivo), `-P` (porta)                                                                          |
|                       | `sftp`       | Trasferisce file tramite FTP sicuro                            | -                                                                                                       |
|                       | `curl`       | Trasferisce dati da o verso un server                          | `-O` (salva file), `-L` (segue redirect)                                                                |
|                       | `wget`       | Scarica file da web                                            | `-O` (salva con nome), `-q` (quiet)                                                                     |
| **Utilità**           | `df`         | Mostra l'uso del disco                                         | `-h` (leggibile)                                                                                        |
|                       | `du`         | Mostra l'uso dello spazio per directory                        | `-h` (leggibile), `-s` (sommario)                                                                       |
|                       | `free`       | Mostra l'uso della memoria                                     | `-h` (leggibile)                                                                                        |
|                       | `uptime`     | Mostra da quanto tempo il sistema è attivo                     | -                                                                                                       |
|                       | `dmesg`      | Mostra i messaggi del kernel                                   | -                                                                                                       |
|                       | `journalctl` | Mostra i log del sistema                                       | `-xe` (dettagliato), `-f` (segui)                                                                       |
|                       | `systemctl`  | Gestisce i servizi e i target del sistema                      | `start`, `stop`, `restart`, `status`                                                                    |
|                       | `crontab`    | Modifica i compiti pianificati                                 | `-e` (modifica), `-l` (lista)                                                                           |
|                       | `tar`        | Archivia file                                                  | `-cvf` (crea), `-xvf` (estrae)                                                                          |
|                       | `gzip`       | Comprimi file                                                  | -                                                                                                       |
|                       | `unzip`      | Estrai file compressi                                          | -                                                                                                       |
| **Dischi**            | `fdisk`      | Gestisce le partizioni del disco                               | `-l` (elenca partizioni)                                                                                |
|                       | `mkfs`       | Crea un filesystem su una partizione                           | -                                                                                                       |
|                       | `mount`      | Monta un filesystem                                            | -                                                                                                       |
|                       | `umount`     | Smonta un filesystem                                           | -                                                                                                       |
|                       | `lsblk`      | Mostra le informazioni sui dispositivi a blocchi               | -                                                                                                       |
```

Ora il comando `pwd` è incluso nella sezione "File e

 Directory".

