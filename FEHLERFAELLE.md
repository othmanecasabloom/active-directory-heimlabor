# Fehlerfälle im isolierten Labor

Die folgenden Szenarien sind Übungen mit erwarteten Ergebnissen. Für jede Übung Ausgangswert, Befund und Ergebnis der Gegenprobe festhalten.

## AD-01 · Domänenbeitritt findet keinen Domänencontroller

- **Symptom** · Der Client hat eine IP im Laborbereich, doch die Domänensuche schlägt fehl.
- **Kontrollierte Abweichung** · Am Client manuell einen im Labornetz unbenutzten DNS-Server eintragen. Auf DC01 keine Änderung vornehmen.
- **Diagnose** · Mit `ipconfig /all` den DNS-Server feststellen. Den AD-SRV-Eintrag zuerst über den Standardresolver und dann mit `Resolve-DnsName _ldap._tcp.dc._msdcs.corp.example.test -Type SRV -Server 10.77.10.10` prüfen. Ein direkter Erfolg grenzt die Ursache auf den DNS-Pfad des Clients ein.
- **Korrektur** · DNS-Bezug per DHCP wieder aktivieren und mit `ipconfig /flushdns` den Clientcache leeren.
- **Gegenprobe** · SRV-Abfrage ohne `-Server` wiederholen. Domänenbeitritt wiederholen oder bei einem bereits eingebundenen Client den sicheren Kanal prüfen.

## AD-02 · Gruppenrichtlinie fehlt

- **Symptom** · Der DHCP- und Domänentest gelingt, aber die erwartete Sperre greift am Client nicht.
- **Kontrollierte Abweichung** · Das Computerobjekt aus der OU `Clients` in eine unverknüpfte Test-OU verschieben.
- **Diagnose** · `gpresult /r /scope computer` in einer administrativen Shell ausführen. Standort des Computerobjekts, GPO-Verknüpfung und Filterung auf DC01 überprüfen.
- **Korrektur** · Computerobjekt zurück nach `Clients` verschieben und `gpupdate /force` ausführen.
- **Gegenprobe** · Richtlinienergebnis und Sperre in der VM prüfen. Ausgangskonfiguration für den nächsten Durchlauf dokumentieren.
