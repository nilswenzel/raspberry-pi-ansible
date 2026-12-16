# raspberry-pi-ansible

Richtet den Raspberry Pi (`192.168.178.36`) per Ansible ein und hält die Dienste dort aktuell:

- **crypto_portfolio**: zwei Container des [crypto-portfolio-python](https://github.com/nilswenzel/crypto-portfolio-python)-Reports
  (`nils`, `papa`), die täglich ein PDF per Mail verschicken
- **pihole**: Pi-hole als DNS-Server im Heimnetz

## Aufbau

| Pfad | Inhalt |
| --- | --- |
| `playbook.yml` | Einstiegspunkt, führt die Rollen `crypto_portfolio` und `pihole` aus |
| `hosts.ini` | Inventar, Gruppe `raspberrypi` |
| `ansible.cfg` | Inventar und Pfad zur Vault-Passwortdatei (`./vault_pass.txt`) |
| `group_vars/raspberrypi/vars.yml` | Einstellungen: SSH-Benutzer, Repo, Dienste mit Mail-Adressen und CSV-Pfad |
| `group_vars/raspberrypi/vault.yml` | Geheimnisse, mit `ansible-vault` verschlüsselt |
| `roles/docker` | installiert Docker und das Compose-Plugin, nimmt den SSH-Benutzer in die Gruppe `docker` auf |
| `roles/crypto_portfolio` | klont das Repo nach `/opt/crypto_portfolio`, schreibt die `.env`-Dateien je Dienst, baut das Image und startet die Container |
| `roles/pihole` | schreibt `compose.yml` und `.env` nach `/opt/pihole` und startet Pi-hole |
| `roles/common` | Grundpakete (derzeit nicht im Playbook eingebunden) |
| `.devcontainer/` | Container mit Ansible und ansible-lint |

## Geheimnisse

`group_vars/raspberrypi/vault.yml` enthält:

| Variable | Wofür |
| --- | --- |
| `vault_ansible_password`, `vault_ansible_become_pass` | SSH- und sudo-Passwort des Benutzers `pi` |
| `vault_crypto_portfolio_github_token` | GitHub-Token mit Lesezugriff auf `crypto-portfolio-python` |
| `vault_crypto_portfolio_mail_google_key` | Gmail-App-Passwort für den Mailversand |
| `vault_pihole_webpassword` | Passwort der Pi-hole-Weboberfläche |

Das Vault-Passwort liegt in `vault_pass.txt` im Repo-Ordner. Die Datei steht in `.gitignore` und darf nie committet
werden:

```bash
read -s -p "Vault-Passwort: " p && printf '%s\n' "$p" > vault_pass.txt && chmod 600 vault_pass.txt && unset p
```

Geheimnisse ansehen oder ändern:

```bash
ansible-vault edit group_vars/raspberrypi/vault.yml
```

## Voraussetzungen

- Ansible (inkl. der Collection `community.docker`), z. B. `pip install ansible` oder im Devcontainer
- Der Pi ist im Heimnetz erreichbar (SSH auf Port 22)

## Ausführen

```bash
# Verbindung testen
ansible raspberrypi -m ping

# alles einrichten bzw. aktualisieren
ansible-playbook playbook.yml
```

Das Playbook ist idempotent und kann jederzeit erneut ausgeführt werden.

## Crypto-Portfolio aktualisieren

Der Code des Reports ist ins Docker-Image eingebaut, nur die CSV-Daten holt der Container bei jedem Lauf frisch
aus Git. Daraus folgt:

- **Neue oder geänderte CSV-Daten** (nach dem Push auf `main`): nichts zu tun, der nächste tägliche Lauf nutzt sie.
- **Neuer Code** (nach dem Push auf `main`): `ansible-playbook playbook.yml` ausführen. Die Rolle zieht den
  aktuellen Stand, baut das Image neu (`build: always`, unveränderte Schichten kommen aus dem Cache) und erstellt
  die Container nur neu, wenn sich das Image geändert hat. Der erste Build auf dem Pi dauert wegen TeX Live
  einige Minuten.

Dienste mit `DEBUG: true` (derzeit `nils`) rechnen direkt beim Start des Containers einmal und verschicken das PDF.
Ein Playbook-Lauf, der den Container neu erstellt, löst also eine Mail aus.

Einen neuen Empfänger fügst du als weiteren Eintrag in `crypto_portfolio_services` (`vars.yml`) hinzu. Der Dienst
muss außerdem in `docker/compose.yml` des Portfolio-Repos stehen.

## Auf dem Pi nachsehen

```bash
ssh pi@192.168.178.36
docker ps
docker logs -f cryptoportfolio-nils
```
