# n8n-ai-agents

Workflows, die ich in n8n gebaut habe. Die Dateien sind n8n-Exporte und lassen sich über „Import from File“ laden. Zugangsdaten sind nicht enthalten und müssen nach dem Import neu verbunden werden.

## Enthalten

**1. Agent with memory**
Chat-Agent mit OpenAI-Modell und Gesprächsgedächtnis (Buffer Window Memory), gestartet über den n8n-Chat.

**Retry worker**
Läuft zeitgesteuert, liest fehlgeschlagene Aufgaben und eine Konfiguration (maximale Versuche, Wartezeiten) aus Google Sheets und plant den nächsten Versuch mit steigendem Abstand (Backoff).

**Nunu & Bubu Stories**
Variante der [content-generation-pipeline](https://github.com/mogrillaz/content-generation-pipeline) für eine eigene Story-Reihe: Konzept mit Claude, Video mit Veo3, Veröffentlichung über Blotato.
