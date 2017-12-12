# Details: linuxmuster-client-auth


### /etc/ldap.conf

Hier wird die bei der Paketkonfiguration angegebene LDAP BaseDN, die LDAP-URI sowie die ssl/tls optionen eingepatcht.

    base @@basedn@@
    uri  ldap://@@serverip@@/
    ssl start_tls
    tls_checkpeer no
    
### /etc/nsswitch.conf

In der Datei /etc/nsswitch.conf wird festgelegt, welche Dienste vom System genutzt werden, um Informationen wie Hostnamen, Passwort- und Gruppeninformationen zu erhalten.

Hier trägt die linuxmuster-client-Konfiguration zur Standardmäßigen Option "compat" jeweils die Methode "ldap" zusätzlich ein:

    passwd:         compat ldap
    group:          compat ldap
    
### /etc/security/group.conf 

Hier werden die Gruppenzugehörigkeiten für die Musterlösungsbenutzer festgelegt:
    

    *;*;*;Al0000-2400;dialout,cdrom,floppy,audio,dip,video,plugdev
    *;*;@@administrator@@;Al0000-2400;adm,admin,lpadmin
    *;*;@@pgmadmin@@;Al0000-2400;adm,admin,lpadmin

### /etc/lightdm/lightdm.conf

Hier werden Einstellungen für den Anmeldebildschirm vorgenommen, z.B. der Gastzugang deaktiviert und die Benutzerliste ausgeblendet.

### /etc/udev/rules.d/

Die beiden mit dem Paket ausgelieferten Dateien in ''/etc/udev/rules.d/'' verhindern, dass das udev-Subsystem des Kernels beim booten persistente Device-Namen für die Ethernet Schnittstellen anlegt. Wenn dieses standarmäßige Verhalten nicht abgeschaltet wird, zählen die geimagten Clients die eth-Devices hoch, weil jeder Client eine andere MAC-Adresse hat und darum eine neues eth(1|2|3...) Device bekommt.
