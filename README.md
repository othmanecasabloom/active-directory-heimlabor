# Active Directory im Hyper-V-Heimlabor

Deutschsprachige Dokumentation eines nachstellbaren Übungsaufbaus für Windows Server 2022, Active Directory, DNS, DHCP und Gruppenrichtlinien. Die Vorlage orientiert sich an den im Lebenslauf genannten Heimlabor-Themen. Namen, Netz, Kennungen und Prüfszenarien sind fiktiv. Die Prüferwartungen können in einer eigenen VM-Umgebung nachvollzogen werden.

## Aufbau

```mermaid
flowchart LR
  DC["DC01 · Windows Server 2022<br/>AD DS, DNS, DHCP · 10.77.10.10"] --- SW["Privater Hyper-V-Switch<br/>10.77.10.0/24"]
  SW --- PC["CL01 · Windows 11 Pro<br/>Domänenclient mit DHCP"]
```

| Einstellung | Wert |
| --- | --- |
| Domäne | `corp.example.test` |
| Server | `DC01`, statisch `10.77.10.10/24` |
| DHCP-Pool | `10.77.10.100–10.77.10.149` |
| DHCP 006 / 015 | `10.77.10.10` / `corp.example.test` |
| Standardgateway | Entfällt im isolierten Netz |
| Testkonto | `helpdesk01` in `OU=Benutzer` |
| Testgruppe | `GG_Lab_Support` |
| Client-OU | `OU=Clients` |

## Nachstellen

1. Einen privaten Hyper-V-Switch anlegen. Beide VMs mit diesem Switch verbinden. Eine Windows-11-Edition mit Unterstützung für den Domänenbeitritt verwenden.
2. `DC01` benennen und IPv4 statisch konfigurieren. AD DS installieren und eine neue Gesamtstruktur für `corp.example.test` mit DNS erstellen. Nach dem Neustart den DNS-Client von DC01 auf `10.77.10.10` prüfen.
3. Die DHCP-Serverrolle auf `DC01` installieren und den Server in Active Directory autorisieren. In einer administrativen PowerShell mit `Get-DhcpServerInDC` prüfen, ob `DC01` mit der Adresse `10.77.10.10` aufgeführt ist. In der DHCP-Konsole den IPv4-Bereich `10.77.10.0/24` mit dem Pool aus der Tabelle anlegen. Unter den Bereichsoptionen DNS-Server (006) und DNS-Domänenname (015) konfigurieren, die Routeroption (003) für das isolierte Netz leer lassen und den Bereich aktivieren.
4. Die OUs, das Testkonto sowie die globale Sicherheitsgruppe anlegen und das Testkonto der Gruppe hinzufügen. Ein eigenes Testkennwort vergeben.
5. Auf `CL01` IPv4 und DNS per DHCP beziehen, den Bezug der Adresse bestätigen und den Client zur Domäne hinzufügen. Nach dem Neustart das Computerobjekt aus dem Standardcontainer in die OU `Clients` verschieben.
6. Ein GPO namens `LAB-CL01-Sitzung` mit der OU `Clients` verknüpfen. Unter Computerkonfiguration → Windows-Einstellungen → Sicherheitseinstellungen → Lokale Richtlinien → Sicherheitsoptionen die Einstellung „Interaktive Anmeldung: Inaktivitätsgrenze des Computers“ auf 600 Sekunden setzen. Das GPO nur für den Laborclient verwenden.

## Abnahme am Client

| Prüfung | Befehl oder Aktion | Erwartetes Ergebnis |
| --- | --- | --- |
| DHCP | `ipconfig /all` | Client im Pool, DNS-Server `10.77.10.10` |
| AD-DNS | `Resolve-DnsName _ldap._tcp.dc._msdcs.corp.example.test -Type SRV` | SRV-Eintrag verweist auf DC01 |
| Domänenkanal | `Test-ComputerSecureChannel` in einer administrativen PowerShell | `True` |
| Gruppen | Als Testkonto anmelden und `whoami /groups` ausführen | `GG_Lab_Support` vorhanden |
| Richtlinie | `gpupdate /force`, dann `gpresult /r /scope computer` administrativ | GPO ist angewendet und Sitzung sperrt sich nach 600 Sekunden Leerlauf |

Die [Fehlerfälle](FEHLERFAELLE.md) dokumentieren Diagnose, Korrektur und Gegenprobe. KI-unterstützte Portfolio-Arbeitsprobe.
