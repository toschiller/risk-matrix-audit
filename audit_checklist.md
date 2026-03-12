# Audit-Checkliste – Informationssicherheit (ISO/IEC 27001)

Diese Checkliste dient als Vorlage für die Durchführung eines internen Informationssicherheits-Audits.
Sie orientiert sich an den Kernbereichen der ISO/IEC 27001 und des BSI IT-Grundschutzes.

> **Hinweis:** Alle Einträge sind Beispiele zu Demonstrations- und Lernzwecken.

---

## 1. Zugangs- und Berechtigungsmanagement (IAM)

- [ ] Sind Benutzerkonten und Zugriffsrechte dokumentiert?
- [ ] Werden nicht mehr benötigte Konten zeitnah deaktiviert?
- [ ] Ist das Prinzip der minimalen Rechtevergabe (Least Privilege) umgesetzt?
- [ ] Gibt es eine Regelung für Administratorzugänge (z. B. separate Admin-Accounts)?
- [ ] Ist eine Mehr-Faktor-Authentifizierung (MFA) für kritische Systeme aktiv?

---

## 2. Passwortsicherheit

- [ ] Gibt es eine dokumentierte Passwortrichtlinie?
- [ ] Werden Passwörter gehasht und sicher gespeichert (kein Klartext)?
- [ ] Ist ein Passwort-Manager im Einsatz oder empfohlen?
- [ ] Werden Standard-Passwörter bei Ersteinrichtung zwingend geändert?

---

## 3. Netzwerk- und Systemsicherheit

- [ ] Sind Firewall-Regeln dokumentiert und regelmäßig überprüft?
- [ ] Werden Software-Updates und Patches zeitnah eingespielt?
- [ ] Sind nicht benötigte Dienste und Ports deaktiviert?
- [ ] Ist eine Netzwerksegmentierung vorhanden (z. B. Trennung Produktion/Verwaltung)?
- [ ] Werden SSL/TLS-Zertifikate regelmäßig auf Gültigkeit geprüft?

---

## 4. Datensicherung und Wiederherstellung

- [ ] Existiert ein dokumentiertes Backup-Konzept?
- [ ] Werden Backups regelmäßig durchgeführt und überwacht?
- [ ] Sind Wiederherstellungstests dokumentiert und erfolgreich?
- [ ] Werden Backups getrennt vom Produktivsystem aufbewahrt?

---

## 5. Sicherheitsvorfälle und Notfallmanagement

- [ ] Gibt es einen dokumentierten Prozess für die Meldung von Sicherheitsvorfällen?
- [ ] Sind Verantwortlichkeiten im Notfall klar geregelt und kommuniziert?
- [ ] Werden Vorfälle protokolliert und nachverfolgt?
- [ ] Gibt es einen Notfallplan (Business Continuity / Disaster Recovery)?

---

## 6. Awareness und Schulung

- [ ] Werden Mitarbeiter regelmäßig zu Informationssicherheit geschult?
- [ ] Gibt es Richtlinien zur Nutzung von IT-Systemen (Acceptable Use Policy)?
- [ ] Sind Mitarbeiter über Phishing und Social Engineering informiert?

---

## 7. Datenschutz und rechtliche Anforderungen

- [ ] Ist ein Verzeichnis von Verarbeitungstätigkeiten (VVT) gemäß DSGVO vorhanden?
- [ ] Sind Datenschutzhinweise auf der Website aktuell und vollständig?
- [ ] Werden personenbezogene Daten nur so lange gespeichert wie nötig (Speicherbegrenzung)?
- [ ] Gibt es einen benannten Datenschutzbeauftragten (falls erforderlich)?

---

## 8. Physische Sicherheit

- [ ] Sind Serverräume und IT-Infrastruktur physisch gesichert (Zugang nur für Berechtigte)?
- [ ] Werden mobile Endgeräte (Laptops, Smartphones) verschlüsselt?
- [ ] Gibt es Regelungen für Clean Desk und den Umgang mit sensiblen Ausdrucken?

---

## Auswertung

| Status | Bedeutung |
|--------|------------------------------------------|
| [x] | Maßnahme umgesetzt |
| [ ] | Maßnahme offen / noch nicht umgesetzt |
| [~] | Maßnahme teilweise umgesetzt |
| [n/a] | Nicht zutreffend für diese Organisation |

---

## Hinweis

Diese Checkliste ist eine Vorlage zu Lern- und Demonstrationszwecken
und erhebt keinen Anspruch auf Vollständigkeit. Für einen offiziellen
ISO-27001-Audit sind zusätzliche Maßnahmen und ein zertifizierter Auditor erforderlich.
