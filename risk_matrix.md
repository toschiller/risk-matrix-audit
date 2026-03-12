# Risikomatrix – Informationssicherheit

Diese Vorlage dient zur strukturierten Erfassung und Bewertung von Informationssicherheitsrisiken
nach den Grundprinzipien der ISO/IEC 27001 (Vertraulichkeit, Integrität, Verfügbarkeit).

## Bewertungsschema

### Eintrittswahrscheinlichkeit

| Wert | Bezeichnung | Beschreibung |
|------|-------------|----------------------------------------------------------|
| 1 | Selten | Tritt nur unter außergewöhnlichen Umständen ein |
| 2 | Unwahrscheinlich | Könnte eintreten, ist aber nicht zu erwarten |
| 3 | Möglich | Könnte gelegentlich eintreten |
| 4 | Wahrscheinlich | Wird in den meisten Fällen eintreten |
| 5 | Fast sicher | Tritt regelmäßig oder sehr häufig ein |

### Schadensauswirkung

| Wert | Bezeichnung | Beschreibung |
|------|-------------|----------------------------------------------------------|
| 1 | Vernachlässigbar | Kaum spürbare Auswirkungen |
| 2 | Gering | Geringe Auswirkungen, leicht behebbar |
| 3 | Mittel | Merkliche Auswirkungen, moderate Kosten/Aufwand |
| 4 | Hoch | Erhebliche Auswirkungen, hoher Aufwand zur Behebung |
| 5 | Kritisch | Existenzbedrohend oder schwerwiegender Reputationsschaden |

### Risikowert

Risikowert = Eintrittswahrscheinlichkeit × Schadensauswirkung

| Risikowert | Einstufung | Handlungsbedarf |
|------------|------------|--------------------------------------------------|
| 1 – 4 | Niedrig | Akzeptabel, beobachten |
| 5 – 9 | Mittel | Maßnahmen planen und umsetzen |
| 10 – 19 | Hoch | Dringende Maßnahmen erforderlich |
| 20 – 25 | Kritisch | Sofortiger Handlungsbedarf, Eskalation notwendig |

---

## Beispielhafte Risikoerfassung

| Nr. | Bedrohung | Betroffener Wert | W | A | Risikowert | Einstufung | Maßnahme |
|-----|-----------|-----------------|---|---|------------|------------|----------|
| 1 | Phishing-Angriff auf Mitarbeiter | E-Mail-System, Zugangsdaten | 4 | 4 | 16 | Hoch | Awareness-Schulung, MFA einführen |
| 2 | Ausfall des Webservers | Website, Kundenzugang | 3 | 3 | 9 | Mittel | Backup-System, Monitoring |
| 3 | Unberechtigter Zugriff auf Admin-Panel | CMS, Datenbank | 3 | 5 | 15 | Hoch | 2FA, IP-Whitelist, starke Passwörter |
| 4 | Veraltetes SSL-Zertifikat | HTTPS-Verbindung | 2 | 3 | 6 | Mittel | Automatisiertes Zertifikats-Monitoring |
| 5 | Datenverlust durch fehlende Backups | Alle Daten | 2 | 5 | 10 | Hoch | Regelm. Backups, Wiederherstellungstest |

> W = Eintrittswahrscheinlichkeit, A = Schadensauswirkung

---

## Hinweis

Diese Vorlage ist ein Beispiel zu Lern- und Demonstrationszwecken.
Alle aufgeführten Risiken, Werte und Maßnahmen sind fiktiv und dienen
ausschließlich der Veranschaulichung eines strukturierten Risikomanagement-Prozesses
im Sinne der ISO/IEC 27001.
