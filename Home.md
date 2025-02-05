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


<html>
<body>
<!--StartFragment--><html><head></head><body>
Categoria | Comando | Descrizione | Esempio di utilizzo | Output Esempio
-- | -- | -- | -- | --
File e Directory | ls | Elenca i file e le directory | ls -l | -rw-r--r-- 1 user user 1234 Jan 01 12:00 file.txt
  | cd | Cambia directory | cd /home/user | Nessun output
  | pwd | Mostra il percorso della directory corrente | pwd | /home/user
  | tree | Visualizza la struttura delle directory in forma ad albero | tree | .├── file1.txt└── dir1
  | stat | Mostra informazioni dettagliate su file e directory | stat file.txt | File: file.txtSize: 1234
  | cp | Copia file o directory | cp file.txt /tmp/ | Nessun output
  | mv | Sposta o rinomina file o directory | mv file.txt newfile.txt | Nessun output
  | rm | Rimuove file o directory | rm file.txt | Nessun output
  | mkdir | Crea una nuova directory | mkdir newdir | Nessun output
  | find | Cerca file e directory | find / -name file.txt | /home/user/file.txt
Permessi e Utenti | chmod | Cambia i permessi di file e directory | chmod 755 script.sh | Nessun output
  | chown | Cambia il proprietario di file e directory | chown user:user file.txt | Nessun output
  | id | Mostra l'ID dell'utente e del gruppo | id | uid=1000(user) gid=1000(user) groups=1000(user)
Processi | ps | Mostra i processi in esecuzione | ps aux | user 1234 0.0 0.1 12345 6789 ? S 12:00 0:00 bash
  | top | Visualizza i processi in esecuzione in tempo reale | top | Output dinamico
  | kill | Termina un processo | kill 1234 | Nessun output
Pacchetti | apt-get | Installa, aggiorna e rimuove pacchetti | apt-get install vim | Output dettagliato di installazione
Rete | ifconfig | Mostra la configurazione di rete | ifconfig | eth0: flags=4163 mtu 1500 inet 192.168.1.1
  | ping | Verifica la connettività di rete | ping google.com | 64 bytes from google.com: icmp_seq=1 ttl=57
  | traceroute | Mostra il percorso verso un host di rete | traceroute google.com | 1 192.168.1.12 10.0.0.1
Utilità | df | Mostra l'uso del disco | df -h | Filesystem Size Used Avail Use% Mounted on
  | du | Mostra l'uso dello spazio per directory | du -sh /home/user | 1.2G /home/user
  | free | Mostra l'uso della memoria | free -h | Mem: 8.0G 3.2G 4.8G
  | uptime | Mostra da quanto tempo il sistema è attivo | uptime | 12:34:56 up 3 days, 4:12, 2 users, load average: 0.01, 0.05, 0.10

</body></html><!--EndFragment-->
</body>
</html>    | Mostra i messaggi del kernel                                   | -