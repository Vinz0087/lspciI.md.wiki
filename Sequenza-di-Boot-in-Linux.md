# Wiki: Sequenza di Boot in Linux

## Introduzione
Questa lezione teorica copre la sequenza di boot di un computer, distinguendo tra sistemi BIOS e UEFI, e spiegando i vari componenti coinvolti nel processo di avvio.

## Indice
1. **Sequenza di Boot nei Sistemi BIOS**
2. **Boot Loader e Stages**
3. **Che cos'è un Demone?**
4. **Sistemi UEFI e Differenze**
5. **Tipi di Boot Loader**
6. **Il Processo `init`**
7. **Run Levels**
8. **Comandi Utili**
9. **Conclusioni**

---

### 1. Sequenza di Boot nei Sistemi BIOS
Il processo di boot inizia con il **BIOS** (Basic Input Output System), che gestisce il test di avvio del sistema (POST - Power On Self Test). Questo controlla lo stato della memoria e dei componenti hardware.

### 2. Boot Loader e Stages
- **Stage 1**: Il BIOS carica il boot loader dallo **MBR** (Master Boot Record), i primi 512 byte del disco di avvio.
- **Stage 2**: Il boot loader, come **GRUB**, carica il sistema operativo e, se necessario, un **initrd** (Initial RAM Disk).

### 3. Che cos'è un Demone?
Un **demone** è un processo in background che esegue compiti specifici senza interazione diretta con l'utente. Esempi includono server di stampa e gestori di rete.

### 4. Sistemi UEFI e Differenze
**UEFI** (Unified Extensible Firmware Interface) è una tecnologia più moderna rispetto al BIOS, offrendo una interfaccia più complessa e supportando sia sistemi UEFI che legacy. Richiede una partizione UEFI per il boot.

### 5. Tipi di Boot Loader
- **LILO** (Linux Loader): Un boot loader più vecchio per BIOS.
- **GRUB** (Grand Unified Bootloader): Supporta sia BIOS che UEFI, con la versione 2.0 che è ora la più comune.
- **Chain Loading**: Tecnica in cui un boot loader carica un altro boot loader, come quando GRUB carica il boot loader di Windows.

### 6. Il Processo `init`
Dopo il caricamento del kernel, viene avviato il processo `init`, che ha PID 1 e gestisce l'avvio degli altri processi e demoni. Nelle distribuzioni moderne, `init` è spesso sostituito da **systemd**.

### 7. Run Levels
I **run levels** definiscono lo stato del sistema durante l'avvio. Ecco i livelli principali:

| **Run Level** | **Descrizione**                   |
|---------------|------------------------------------|
| 0             | Shutdown                           |
| 1             | Single User Mode                   |
| 2             | Multi-User (senza rete)          |
| 3             | Multi-User con supporto rete      |
| 4             | Non utilizzato                     |
| 5             | Multi-User con supporto grafico    |
| 6             | Reboot                             |

### 8. Comandi Utili
- **ls**: Visualizza contenuti delle directory.
- **cat**: Mostra il contenuto dei file.
- **init**: Imposta il run level del sistema.
- **systemctl**: Gestisce i servizi e gli stati di systemd.

#### Esempi di comandi:
- Per visualizzare i contenuti dell'initrd:
  ```bash
  ls /boot/initrd*
  ```

- Per passare a un run level specifico:
  ```bash
  init 3  # Avvia in modalità multi-user
  ```

- Per controllare lo stato dei servizi con systemd:
  ```bash
  systemctl status
  ```

### 9. Conclusioni
La sequenza di boot è un processo complesso che coinvolge vari componenti e tecnologie. Comprendere come funziona è essenziale per la gestione e la risoluzione dei problemi nei sistemi Linux.

---

## Glossario

- **BIOS**: Sistema di input/output di base, firmware per l'avvio del computer.
- **UEFI**: Interfaccia di firmware estensibile e unificata, evoluzione del BIOS.
- **Boot Loader**: Programma che carica il sistema operativo all'avvio.
- **Demone**: Processo in background che esegue funzioni di sistema.
- **Init**: Processo di inizializzazione principale in Linux, avvia altri processi.
- **Run Level**: Stato del sistema durante l'avvio.

--- 

Questa wiki fornisce una panoramica dettagliata della sequenza di boot in Linux, utile per comprendere il funzionamento interno dei sistemi operativi e per la preparazione alla certificazione.