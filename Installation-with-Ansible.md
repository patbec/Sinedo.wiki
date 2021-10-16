Here is a sample file on how to install the application automatically on a server [using Ansible](https://en.wikipedia.org/wiki/Ansible_(software)).

Replace the value `patbec` with your username.

**playbook.yml**
```
- name: Einrichtung von Sinedo
  hosts: servers
  tasks:
    #
    # Sinedo installieren
    #

    # Sinedo X86
    - name: Anwendung Sinedo installieren
      apt:
        deb: https://github.com/patbec/Sinedo/releases/download/v0.2.0/sinedo.0.2.0.linux-x64.deb
      become: true
      when: ansible_architecture == "x86_64"

    # Sinedo ARMv7
    - name: Anwendung Sinedo installieren
      apt:
        deb: https://github.com/patbec/Sinedo/releases/download/v0.2.0/sinedo.0.2.0.linux-arm64.deb
      become: true
      when: ansible_architecture == "arm"

    - name: Ordner für Einstellungen erstellen
      file:
        path: /home/patbec/.config/sinedo
        state: directory
        group: patbec
        owner: patbec

    - name: Einstellungen für Sinedo verteilen
      copy:
        src: files/config.json
        dest: /home/patbec/.config/sinedo/config.json
        group: patbec
        owner: patbec
      become: true

    - name: Dienstdatei für Sinedo verteilen
      copy:
        src: files/sinedo.service
        dest: /etc/systemd/system/sinedo.service
      become: true
      
    - name: Autostart aktivieren und Dienst starten
      systemd:
        name: sinedo
        enabled: true
        state: started
        daemon_reload: yes
      become: true
```

**files/config.json** (Sample)

Use [this page to create a password](https://approsto.com/sha-generator/) or use an already created configuration from Sinedo. There must be 2 equal signs at the end of the `PasswordHash` field.
```
{
    "PasswordHash": "<YOUR SHA512 BASE64 HASH>==",
    "SharehosterUsername": "",
    "SharehosterPassword": "",
    "InternetConnectionInMbits": 1000,
    "ConcurrentDownloads": 2,
    "DownloadDirectory": "/home/patbec/Downloads",
    "IsExtractingEnabled": true,
    "ExtractingDirectory": "/home/patbec/Dateien"
}
```

**files/sinedo.service** (Sample)

Replace the `patbec` value with your username.
```
[Unit]
Description=Sinedo

[Service]
WorkingDirectory=/usr/share/sinedo
ExecStart=/usr/share/sinedo/sinedo
SyslogIdentifier=Sinedo
Restart=always
RestartSec=5
User=patbec

[Install]
WantedBy=multi-user.target
```