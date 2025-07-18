# Projektsteckbrief

## Motivation

Projektsponsor ist das Betreuungsbüro Rechtliche Betreuung Hauk, das Menschen unterstützt, die aufgrund von Krankheit oder Behinderung ihre Angelegenheiten nicht selbst regeln können.

Eine zentrale Herausforderung in diesem Berufsfeld ist der umfassende Bedarf an fachlichem Wissen.
Ehrenamtliche Betreuer bringen oft kein systematisches Grundwissen mit, während selbst erfahrene Berufsbetreuerinnen im Alltag mit komplexen rechtlichen Fragestellungen und unübersichtlichen Rechtslagen konfrontiert sind.
Um Handlungssicherheit zu stärken und eine verlässliche Betreuungsqualität zu gewährleisten, braucht es einen leicht zugänglichen, verständlich aufbereiteten Zugang zu aktuellem Fachwissen.
Aus diesem Bedarf heraus ist die Idee für einen Chatbot entstanden.

## Ziele und Vorgehen

HauKIchat verfolgt das Ziel, rechtlich Betreuenden — unabhängig von Ausbildung oder Vorerfahrung — jederzeit verständliche und kontextbezogene Handlungsempfehlungen bereitzustellen, insbesondere um im Bereich Widersprüche zu Leistungen nach dem Sozialgesetzbuch hilfreichere Antworten zu liefern als herkömmliche LLMs.
Statt ein eigenes Sprachmodell zu entwickeln, setzen wir auf die Strategie der Kontexterweiterung, bei der bestehende LLMs in HauKI durch relevante, domänenspezifische Informationen angereichert werden.
Diese Kontextpakete werden in Experimenten in HauKIlab erprobt.
Um deren Erfolg zu messen, werden Antworten regelmäßig auf der Plattform HauKIvaluation durch Fachexpertinnen bewertet.
So sollen durch einen empirischen Ansatz Erkenntnisse schrittweise durch praktische Erprobung und Analyse gewonnen werden.

Ziel unseres MVPs (Minimum Viable Product) ist es, im Themenbereich Widersprüche zu Leistungen nach dem Sozialgesetzbuch nachweislich präzisere und hilfreichere Antworten zu liefern als herkömmliche große Sprachmodelle (LLMs).

Unsere Lösung soll dabei mehrere zentrale Anforderungen erfüllen:
Sie bietet einen intuitiv bedienbaren Chatbot, der bestehende Arbeitsabläufe nicht ersetzt, sondern sinnvoll ergänzt.
Gleichzeitig ermöglicht sie den Zugriff auf geprüftes, verständlich aufbereitetes Fachwissen – auch für Personen ohne juristische Vorkenntnisse.
Darüber hinaus liefert HauKI fallbezogene, situationsspezifische Handlungsempfehlungen, die insbesondere bei unklaren Zuständigkeiten für mehr Handlungssicherheit sorgen.
Insgesamt soll die Anwendung den Betreuungsalltag spürbar erleichtern und so einen Beitrag zur Qualitätssteigerung in der rechtlichen Betreuung leisten.

### User Stories

- Als rechtlich Betreuende muss ich konkrete Handlungsempfehlungen bei Fragen zu Widersprüchen zu Leistungen nach SGB erhalten, damit ich schneller und sicherer entscheiden kann.
- Als ehrenamtlicher Betreuer muss ich einfache verständliche Erklärungen zu Widersprüchen zu Leistungen nach dem Sozialgesetzbuch bekommen, um Unsicherheiten in der Betreuung zu vermeiden.
- Als Fachperson muss ich durch Experimente erzeugte Antworten bewerten können, um die Antwortqualität des Chatbots systematisch zu verbessern.

### Ausblick

Um die Praxistauglichkeit und Qualität von HauKI weiter zu verbessern, sind für die nächste Projektphase folgende Schritte geplant:

- **Erweiterung des Fragenkatalogs:** Durch die kontinuierliche Sammlung und Analyse realer Nutzeranfragen soll der Chatbot künftig noch präzisere und kontextgerechtere Handlungsempfehlungen geben können.
- **Entwicklung von Qualitätsmetriken:** Basierend auf den Rückmeldungen in HauKIvaluation werden systematische Metriken zur Bewertung der Antwortqualität entwickelt – als Grundlage für gezielte Optimierungsschritte.
- **Zugänglichmachung für weitere Betreuende:** Die Anwendung soll schrittweise weiteren Berufs- und ehrenamtlichen Betreuerinnen zur Verfügung gestellt werden, um breiteres Feedback und neue Anwendungsfälle zu generieren.
- **Klientenspezifische Chatstruktur:** Eine geplante Funktion zur Gliederung von Chats nach einzelnen Klienten erleichtert die Nachverfolgbarkeit und unterstützt bei der Dokumentation von Fällen.
- **Dokumentenverarbeitung und -erstellung:** Perspektivisch soll HauKI in der Lage sein, Dokumente zu analysieren, Informationen daraus zu extrahieren und automatisch passende Vorlagen zu erstellen – etwa für Anträge oder Widersprüche.

## Umsetzung

Das Projekt wird als modulare Webanwendung umgesetzt und besteht aus mehreren Komponenten:

1. **HauKIchat:** Ein nutzungsfreundlicher Chatbot, der rechtlich Betreuende im konkreten Fallkontext unterstützt.
2. **HauKI:** Eine auf bestehenden Sprachmodellen basierende Komponente, die durch gezielte Kontextanreicherung domänenspezifisches Wissen einbindet.
3. **HauKIvaluation:** Eine Bewertungsplattform, auf der Fachpersonen die Qualität der Antworten einschätzen. Diese Rückmeldungen dienen der Entwicklung von Qualitätsmetriken und kontinuierlichen Verbesserungen.
4. **HauKIlab:** Eine Experimentierumgebung zur iterativen Weiterentwicklung. Hier werden unter anderem ein wachsender Fragenkatalog, Expertinnenfeedback und verschiedene Strategien zur Kontextanreicherung getestet.

### Datenbankschema

![Datenbankschema](Assets/Supabase-Schema.png)

### Architektur

![Architektur](Assets/Architektur-HauKI.png)

### Webanwendung HauKIvaluation und HauKIchat

![Webansicht](Assets/Mockup-HauKI.png)

### Tech Stack

Für die Umsetzung des Projekts kommen folgende Technologien zum Einsatz:

- **Open WebUI:** als Basis für den Chatbot zur einfachen Interaktion mit LLMs
- **Svelte(Kit):** für moderne und performante Web-Frontend-Entwicklung
- **Python:** als vielseitige Skriptsprache
- **FastAPI:** für die Entwicklung Services im Backend
- **Docker:** zur Containerisierung der Anwendungskomponenten
- **Supabase:** als Datenbanklösung und Authentifizierungs-Backend
- **Playwright:** für automatisierte End-to-End-Tests

## Projektsponsor und Team

- **Sponsor:** Rechtliche Betreuung Hauk
- **Master-Studierende:** Daniel Kretschmer, Mose Schmiedel, Florian Wolf
- **Bachelor-Studierende:** Ahmad Alkhatib, Matthes Böttcher, Jakob Glück, Parnian Hajian, Ramón Hinke, Julia Liese, Benjamin Klopf, Mohammed Ahmed Ali Omar, Yannick Poitzsch, Judith Schmiedchen, Moritz Schulz, Jonas Schwabe, Wanda Silberhorn, Máté Károly Váradi, Kevin Viehweger

![Team](Assets/Team.jpg)
