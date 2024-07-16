### ACPI Daemon (acpid) e la Gestione degli Eventi ACPI

In questo video parliamo di **acpid**, un demone essenziale per la gestione degli eventi ACPI (Advanced Configuration and Power Interface) su sistemi Linux. Gli eventi ACPI includono operazioni come la chiusura del coperchio del portatile, la pressione di tasti speciali come il tasto di accensione o sospensione, e altre interazioni hardware come il collegamento/disconnessione del caricatore o delle cuffie.

#### Funzionamento di acpid

**acpid** ascolta gli eventi ACPI inviati dal kernel e esegue azioni predefinite in risposta a tali eventi. Queste azioni sono configurabili attraverso file di script situati in `/etc/acpi`.

##### Esempi di Eventi Gestiti da acpid
- Chiusura del coperchio del portatile.
- Pressione del tasto di accensione/spegnimento.
- Pressione del tasto di sospensione.
- Collegamento/disconnessione dell'alimentatore.
- Collegamento/disconnessione delle cuffie.

#### Integrazione con Desktop Environment

È importante notare che alcuni ambienti desktop come **GNOME** o gestori di accesso come **systemd-logind** hanno le proprie gestioni degli eventi ACPI. Questi gestori interni possono entrare in conflitto con **acpid** se entrambi cercano di gestire lo stesso evento. Per evitare problemi, può essere necessario disabilitare **acpid** su sistemi dove il desktop environment gestisce già questi eventi.

##### Verifica dello Stato di acpid

Per verificare se **acpid** è abilitato e in esecuzione, possiamo utilizzare il comando:

```bash
systemctl status acpid
```

Se il demone è disabilitato, come spesso accade in alcune distribuzioni come Debian appena installata, il comando restituirà uno stato di inattività.

#### Configurazione di acpid

Le regole di configurazione per **acpid** si trovano in `/etc/acpi/` e possono essere definite nel file `acpi_handler.sh`. Se il file non esiste, può essere creato manualmente. Ecco un esempio di una regola di configurazione ispirata alla wiki di Arch Linux:

```bash
#!/bin/sh
case "$1" in
    button/sleep)
        case "$2" in
            SBTN)
                echo -n mem > /sys/power/state
                ;;
            *)
                logger "ACPI action undefined: $2" ;;
        esac
        ;;
    *)
        logger "ACPI group/action undefined: $1 / $2" ;;
esac
```

In questo esempio, quando viene premuto il tasto di sospensione (`button/sleep SBTN`), il sistema viene messo in modalità sospensione (`echo -n mem > /sys/power/state`). Per tutti gli altri casi, viene registrato un log.

#### Manuale di acpid

Per una configurazione più avanzata e una comprensione completa delle opzioni disponibili, è possibile consultare il manuale di **acpid** con il comando:

```bash
man acpid
```

### Conclusioni

**acpid** è uno strumento potente per la gestione degli eventi ACPI, particolarmente utile su sistemi dove il desktop environment non gestisce già questi eventi. Tuttavia, in ambienti desktop moderni, è spesso disabilitato per evitare conflitti. Conoscere **acpid** e la sua configurazione può essere essenziale per gestire correttamente l'hardware in contesti specifici.

### Glossario

- **ACPI (Advanced Configuration and Power Interface)**: Un'interfaccia standard per la gestione dell'alimentazione e della configurazione hardware.
- **acpid**: Demone che gestisce gli eventi ACPI su sistemi Linux.
- **Eventi ACPI**: Eventi legati all'interazione hardware, come la chiusura del coperchio del portatile o la pressione del tasto di accensione.
- **systemd-logind**: Componente di systemd che gestisce le sessioni utente e può gestire anche eventi ACPI.
- **Script di configurazione**: File utilizzati per definire le azioni da eseguire in risposta agli eventi ACPI, tipicamente situati in `/etc/acpi/`.

Nel prossimo video, esploreremo altre funzionalità avanzate e strumenti per la gestione dell'hardware su Linux.