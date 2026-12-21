# Physio Radar – automatischer Feed

Gleicher Aufbau wie O&U Radar, Fach Physiotherapie. Derzeit Vorführ-Modus: Der Ablauf läuft nur manuell (`.github/workflows/update.yml`):

1. **PubMed:** Für alle 10 Bereiche werden neue RCTs, Meta-Analysen und Leitlinien gesucht.
2. **Leitlinien:** Die deutschen Leitlinien stehen fest in der App.
3. **Zusammenfassung:** Studien werden von Claude strikt anhand des Abstracts auf Deutsch zusammengefasst und Satz für Satz gegengeprüft.
4. **Ergebnis:** `feed.json`, öffentlich unter `https://lukasdoemling-ui.github.io/physioradar/feed.json`. Die App lädt diese Datei.

**API-Schlüssel:** Settings → Secrets and variables → Actions → Secret `ANTHROPIC_API_KEY`.
**Manuell starten:** Reiter Actions → „Feed aktualisieren“ → Run workflow.
**Eintrag sperren:** `id` in `blocked.json` unter `ids` eintragen und aus `feed.json` löschen.
