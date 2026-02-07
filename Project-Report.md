## Einleitung und Zielstellung
### Einleitung

Echtzeit-Videokonferenzen sind ein fester Bestandteil moderner Zusammenarbeit und digitaler Lehre. Ältere etablierte Lösungen basieren jedoch auf kostenpflichtigen Plattformen oder erfordern zusätzliche Softwareinstallationen. Seit der COVID-19-Pandemie rückte eine browserbasierte Lösung immer weiter in den Vordergrund.
Im Rahmen dieses Projekts wurde eine Browser-orientierte Webanwendung entwickelt, die grundlegende Funktionen einer Videokonferenz bereitstellt und vollständig auf offenen Webtechnologien basiert.

Die Anwendung orientiert sich funktionell an bekannten Systemen wie Microsoft Teams, Zoom oder Google Meet. Des Weiteren ermöglicht die Anwendung Audio- und Videoübertragung zwischen mehreren Nutzenden sowie Textchat und Bildschirmfreigabe. Der Fokus des Projekts liegt auf der technischen Umsetzung und dem Verständnis moderner Echtzeitkommunikation im Web.

## Zielstellung

Ziel des Projekts ist die prototypische Umsetzung einer Webanwendung für Echtzeit-Videokommunikation unter Verwendung von WebRTC, wobei MediaSoup zur Verwaltung der Medienströme eingesetzt wird. Dabei sollen zentrale Funktionen einer Videokonferenz wie das Beitreten zu Räumen, Audio- und Videoübertragung, Chat sowie Bildschirmfreigabe realisiert werden.

Ein weiterer Schwerpunkt liegt auf der Anwendung einer geeigneten Softwarearchitektur zur Verwaltung mehrerer Nutzender und Mediaströme. Durch den Einsatz moderner Frameworks und Technologien soll gezeigt werden, wie Echtzeitkommunikation performant und strukturiert im Browser umgesetzt werden kann.

## Anforderungen

In diesem Kapitel werden die funktionalen und nicht-funktionalen Anforderungen an die Anwendung beschrieben. Die Anwendung orientiert sich konzeptionell an bestehenden Videokonferenz-Anwendungen wie Zoom, Microsoft Teams, etc. und ermöglicht die browserbasierte Echtzeitkommunikation zwischen mehreren Teilnehmenden.

## Funktionale Anforderungen

Die funktionalen Anforderungen beschreiben Funktionalitäten, die das System aus der Sicht der Nutzerinnen und Nutzer anbieten muss.

### Kernfunktionen der Kommunikation

- Das System muss es Nutzenden ermöglichen, einen virtuellen Raum mit einem generierten Benutzernamen beizutreten
- Nutzende müssen ihren Videostream jederzeit anschalten und ausschalten können
- Nutzende müssen ihr Mikrofon freigeben und stummschalten können
- Das System muss die Bildschirmfreigabe eines Nutzenden unterstützen, sodass diese mit anderen Teilnehmerinnen und Teilnehmern geteilt werden kann
- Das System muss eine textbasierte Chatfunktion haben, über die Nachrichten in Echtzeit gesendet und empfangen werden können
- Alle Teilnehmende eines Raumes müssen gleichzeitig sichtbar sein
- Teilnehmende müssen jederzeit einen Raum verlassen können, ohne dass es zu fehlerhaften Zuständen bei den Verbleibenden führt

### Benutzeroberfläche

- Die Benutzeroberfläche muss mehrsprachig sein und mindestens Deutsch und Englisch unterstützen
- Das Video-Layout muss sich dynamisch an die Anzahl der Teilnehmenden anpassen, um eine optimale Nutzung des verfügbaren Bildschirmplatzes zu gewährleisten
- Bei aktiver Bildschirmfreigabe muss dieser prominent und hervorgehoben dargestellt werden

## Nicht-funktionale Anforderungen

Nicht-funktionale Anforderungen definieren qualitative Eigenschaften des Systems, wie Leistungsfähigkeit, Skalierbarkeit oder Wartbarkeit. Diese Anforderungen ergeben sich insbesondere aus den eingesetzten Technologien und Architekturentscheidungen.

- Die Medienübertragung muss effizient passieren
- Änderungen im Anwendungszustand müssen sich ohne spürbare Verzögerung in der Benutzeroberfläche widerspiegeln
- Das System muss dynamisch auf das Beitreten und auf das Verlassen eines Raumes reagieren können, ohne dass es zu Fehlern bei den bestehenden Verbindungen führt
- Die Anwendung muss in modernen Webbrowsern lauffähig sein und auf standardisierten WebRTC-Schnittstellen basieren

## Anwendungsfälle
### Anwendungsfall 1 – Raum betreten

Ein Nutzer betritt einen bestehenden Konferenzraum, bekommt einen generierten Benutzernamen und kann die anderen Nutzenden im Raum sehen.

Ablauf:

- Nutzer öffnet die Webanwendung
- Nutzer wird automatisch zu dem bereits offenen Raum hinzugefügt
- Aufbau der notwendigen Verbindungen zu den anderen Nutzenden im Raum
Ergebnis: Der Nutzer ist Teil des Raums und sieht, sowie hört alle aktive Nutzende.

### Anwendungsfall 2 – Audio und Videoübertragung steuern

Ein Nutzer steuert während einer laufenden Konferenz seine Audio- und Videoübertragung.

Ablauf:

- Nutzer befindet sich in einem aktiven Raum
- Aktivieren oder Deaktivieren von Mikrofon und Kamera
- Änderungen werden in Echtzeit an alle Teilnehmenden übertragen
Ergebnis: Der Medienstatus des Nutzers wird für alle Teilnehmenden korrekt aktualisiert.

### Anwendungsfall 3 – Bildschirm freigeben

Ein Nutzer teilt seinen Bildschirm mit den anderen Teilnehmenden im Raum.

Ablauf:

- Nutzer startet die Bildschirmfreigabe
- Auswahl des freizugebenden Bildschirms oder Fensters
- Übertragung des Bildschirmstreams über WebRTC
-Anzeige des geteilten Bildschirms bei allen Teilnehmenden
Ergebnis: Der freigegebene Bildschirm wird prominent in der Benutzeroberfläche angezeigt.

### Anwendungsfall 4 – Textnachrichten austauschen

Teilnehmende kommunizieren zusätzlich über einen integrierten Textchat.

Ablauf:

- Eingabe und Absenden einer Nachricht
- Nachricht wird an alle Teilnehmenden verteilt
Ergebnis: Alle Teilnehmenden sehen die Nachricht im Chatverlauf.

### Anwendungsfall 5 – Raum verlassen

Ein Nutzer verlässt einen Konferenzraum kontrolliert.

Ablauf:

- Nutzer schließt den Browser-Tab
- WebRTC-Verbindungen werden geschlossen
- Andere Teilnehmende werden über das Verlassen informiert und sehen den Nutzer nicht mehr
Ergebnis: Der Nutzer verlässt den Raum, ohne dass es in der Konferenz der verbleibenden Teilnehmenden zu Fehlern führt.

## Softwarearchitektur

Der nächste Abschnitt beschreibt die grundlegende Struktur der Webanwendung und legt dar, wie die einzelnen Komponenten zusammenwirken. Im Zentrum der Architektur steht eine Server-Client-Struktur, bei der das Frontend eine Single-Page Anwendung ist, die die Benutzeroberfläche bereitstellt und das Backend die Verwaltung der Medienströme und Signalisierung übernimmt. In der Abbildung 1 ist eine grobe Übersicht über die Gesamtarchitektur zu sehen.

<img width="1182" height="621" alt="Architecture Overview" src="https://github.com/user-attachments/assets/3bda4c9f-cef8-4d21-b209-d9bbafb8fb0a" />
Abbildung 1

### Zentrale Systemkomponenten

Das Projekt gliedert sich in drei zentrale Systemkomponenten und in ein Codequalitätssicherungsschicht, die als Monorepo organisiert und über gemeinsame TypeScript-Definitionen gekoppelt sind.

#### Frontend-Anwendung

Für das Frontend wurde Vue 3 in Kombination mit der Composition API und TypeScript verwendet. Dabei lässt sich das Frontend in drei Schichten aufteilen: Präsentations-Schicht, Anwendungslogik-Schicht und Infrastruktur-Schicht.

Auf der Infrastruktur-Schicht befinden sich die Implementierung der MediaSoup-Logik, die Kommunikation mit dem Server über WebSockets mittels Socket.IO sowie die Nutzung der Browser-Media-APIs. Diese Schicht wurde bewusst nach dem Adapter-Pattern umgesetzt, sodass die darüberliegenden Schichten keine Abhängigkeiten oder Detailinformationen über die verwendeten Technologien besitzen. Dadurch kann die Infrastruktur später bei Bedarf ausgetauscht werden, ohne dass Änderungen in der Anwendungslogik oder den UI-Komponenten erforderlich sind.

Die Anwendungslogik-Schicht enthält die Geschäftslogik des Clients. Sie wurde in Composables umgesetzt, sodass einzelne Funktionalitäten flexibel in beliebige Komponenten eingebunden werden können.

Die Präsentationsschicht besteht aus modular aufgebauten Vue 3-Komponenten. Diese Komponenten sind wiederverwendbar, übersichtlich strukturiert und reagieren dynamisch auf unterschiedliche Endgeräte und Anwendungszustände. Das Layout nutzt modernes CSS und passt sich automatisch an verschiedene Bildschirmgrößen und Kontexte an.

Zusätzlich wurde exemplarisch vue-i18n implementiert, um die Anwendung für mehrere Sprachen vorzubereiten und die Internationalisierung über eine zentrale, type-safe Struktur zu ermöglichen.

#### Backend-Anwendung

Das Backend wurde als Node.js-Anwendung mit Express.js und TypeScript implementiert und ist für die zentrale Koordination der WebRTC-Events sowie für die Signalisierung zwischen den Clients zuständig. Die Serverarchitektur folgt einem modularen Service-Pattern, das zu einer klaren Trennung der Verantwortlichkeiten führt. Dabei ist roomService.ts für die Verwaltung von Konferenzräumen zuständig, producerManager.ts für die Koordination der Medienströme und activeSpeakerManager.ts für die Erkennung aktiver Sprecher.

Jede neue Client-Verbindung wird über eine dedizierte Session verwaltet, die über das Factory-Pattern in clientSession.ts erstellt wird. Jede Session kapselt ein Transport-Objekt, einen Producer und einen Consumer, sowie deren Lifecycle-Management. Die genannten Objekte kommen von MediaSoup und stellen sicher, dass Ressourcen korrekt freigegeben werden und Memory-Leaks vermieden werden.

Für die Kommunikation über WebRTC wurde MediaSoup als „Selective Forwarding Unit“, kurz SFU, implementiert. MediaSoup bringt eine eigene Implementierung über das WebRTC-Protokoll mit und ermöglicht eine skalierbare Medienverteilung, indem es Streams selektiv an die entsprechenden Empfänger weiterleitet.

Für die Signalisierung und für die Chat-Funktionalität wird Socket.io verwendet, welches in socketManager.ts konfiguriert wird. Handler-Module wie roomHandlers.ts und webrtcHandlers.ts implementieren die verschiedenen Protokoll-Events für Room-Management, Transport-Erstellung und Mediensteuerung. Die Handler werden in dem socketManager.ts initialisiert, was zu einer sauberen Trennung der verschiedenen Funktionalitätsbereiche führt. Zusätzlich ist das Hinzufügen und Bearbeiten von Events sehr einfach.

Die gesamte Backend-Implementierung ist type-safe über TypeScript umgesetzt und nutzt moderne ES-Module-Syntax für eine konsistente Codebase-Struktur.

#### Shared-Type Package

Da sowohl Frontend als auch Backend vollständig in TypeScript implementiert wurden, ist es sinnvoll, gemeinsame Typen-Definitionen zwischen beiden Subsystemen wiederverwendbar zu gestalten. Das packages/types/-Paket stellt eine zentrale Sammlung aller geteilten Schnittstellen und Datenmodelle bereit.

### Kommunikation und Datenfluss

Für die Kommunikation zwischen Client und Server wird eine WebSocket-Verbindung mit Socket.io genutzt. Über das WebSocket werden verschiedene Events gesendet: Events für die Signalisierung und WebRTC für den direkten Medientransport.

#### Raum-Beitritt und Verbindungsaufbau

Der Verbindungsaufbau stellt den komplexesten Kommunikationsablauf dar, da hier viele Daten zwischen Server und Client ausgetauscht werden müssen, um eine erfolgreiche WebRTC-Verbindung aufzubauen.

Für die initiale Raum-Anmeldung sendet der Client einen join-room-Event mit Benutzername und Raumnamen an den Server. In der vorliegenden Implementierung wird der Benutzername automatisch generiert und der Raumname ist fest definiert. Der Server antwortet mit den MediaSoup Router-Capabilities sowie mit Informationen über bereits verbundene Teilnehmer.

Anschließend wird ein Producer-Transport erstellt, über das der Client eigene Audio- und Videstreams senden kann. Dazu wird ein request-transport-Event ausgelöst und der Transport anschließend serverseitig über connect-transport registriert.

Nach erfolgreichem Verbindungsaufbau werden alle bereits verbundenen Clients durch ein user-joined-Event über den neuen Teilnehmer informiert.

Für den Empfang bestehender Medienstreams wird für jeden bereits produzierenden Teilnehmer ein separater Consumer-Transport erstellt. Dieser Prozess umfasst die Transport-Erstellung und Transport-Verbindung, die Konsumierung der Audio- und Videostreams sowie die Aktivierung der Consumer mittels unpause-consumer.

<img width="1153" height="1499" alt="Signaling Server Verbindungsaufbau" src="https://github.com/user-attachments/assets/b4b1ce9a-f5ee-43d9-be13-6293b6381b82" />
Abbildung 2


#### Medienstream Producer und Consumer

Die Verteilung von Audio- und Videostreams zwischen den Teilnehmern erfolgt über das Producer- und Consumer-Konzept von MediaSoup. Der entsprechende Ablauf ist in Abbildung 3 dargestellt.

Nach erfolgreichem Verbindungsaufbau startet der Client die Produktion seiner lokalen Medienstreams durch ein start-producing-Event, wobei die notwendigen RTP-Parameter an den Server übermittelt werden. Der Server registriert den neuen Producer und ermittelt, welche weiteren Clients über die neuen verfügbaren Streams informiert werden müssen.

Die betroffenen Clients erhalten daraufhin ein new-producer-to-consume-Event und erstellen automatisch die notwendigen Consumer-Transporte, um die neuen Audio- oder Videostreams zu empfangen. Dieser Ablauf wird getrennt für Audio- und Videostreams durchgeführt, was eine feine Kontrolle über die Medienverfügbarkeit ermöglicht.

<img width="1619" height="1559" alt="Signaling Server - Produzieren" src="https://github.com/user-attachments/assets/ddcc2a3a-b4cd-4ca2-8f87-c936a35e0b16" />
Abbildung 3

#### Raum-Verlassen und Ressourcen-Cleanup

Beim Verlassen eines Raums ist ein geordneter Abbau aller WebRTC- und MediaSoup-Ressourcen erforderlich. Der entsprechende Ablauf ist in Abbildung 4 dargestellt.

Das Verlassen des Raums kann entweder explizit durch ein leave-room-Event oder implizit durch einen Verbindungsabbruch ausgelöst werden. In beiden Fällen wird der Client aus dem Raum-Kontext entfernt und alle zugehörigen Producer- und Consumer-Transports werden geschlossen.

Zusätzlich erfolgt ein Cleanup der zugehörigen MediaSoup-Ressourcen auf Serverseite. Verbleibende Teilnehmer werden durch ein user-left-Event über den Austritt informiert, sodass die Benutzeroberfläche entsprechend aktualisiert werden kann.

<img width="732" height="1264" alt="Signaling Server Raum verlassen" src="https://github.com/user-attachments/assets/8865f38a-f00f-4c5c-ad92-1cec079a3bfd" />
Abbildung 4

## Einschränkungen und Aussicht
### Aktuelle Einschränkungen

Die größte Einschränkung liegt im Bereich der Nutzer- und Raumverwaltung. Benutzernamen werden automatisch generiert und können nicht individuell angepasst werden. Zudem ist der Name des Raumes ebenfalls fest definiert, weshalb alle neuen Clients sich mit demselben Raum verbinden.

Diese Begrenzung ist frontendseitig implementiert. Das Backend unterstützt bereits mehrere parallele Räume. Für eine vollständige Implementierung dieses Features müsste das Frontend eine Raumauswahl anbieten, entweder über eine neue Benutzeroberfläche, ähnlich wie bei Discord oder Slack, oder über direkte Links wie bei Google Meet oder Microsoft Teams.

Ein weiteres Problem ist die Benutzeridentität. Da keine Authentifizierung implementiert wurde, führt ein Browser-Reload zu einem neuen Client, wodurch die Verbindung zur vorherigen Session verloren geht.

Die Performance und die Skalierbarkeit der Anwendung werden durch das Backend limitiert, da das Frontend eine Verbindung zu allen Clients im Raum aufbaut. Eine Lösung wäre die Implementierung einer aktiven Sprechererkennung, bei der das Backend eine priorisierte Liste führt und den aktuellen Sprechenden und die kürzlich aktiven Sprecher an das Frontend sendet. Dazu müsste das Backend auch eine Unterscheidung zwischen aktiven Nutzern und Nutzern im Allgemeinen haben, da das Frontend trotz aktiver Sprecher wissen muss, welche anderen Clients potenziell Media-Streams senden können.

Der integrierte Chat unterstützt derzeit ausschließlich Textnachrichten. Für Dateiübertragung wäre eine grundlegend andere Architektur erforderlich. Socket.io und WebRTC sind nicht für den Transfer größerer Dateien ausgelegt. Ein Lösungsansatz wäre, einen separaten Upload-Service anzufordern (beispielsweise Hetzner, AWS, Azure, etc.), wobei Absender Dateien hochladen und Empfänger Download-Links erhalten würden. Dies würde eine zusätzliche REST-API erfordern, die gut mit der bestehenden Express.js-Infrastruktur integriert werden könnte.

### Potenzielle Weiterentwicklung

Die Implementierung einer vollständigen Benutzerverwaltung mit Registrierung, Authentifizierung und persistenten Benutzerprofilen würde die Anwendung erheblich aufwerten. Benutzer könnten individuelle Einstellungen speichern und bei Verbindungsabbrüchen nahtlos reconnecten.

Die Erweiterung um dynamische Raumerstellung würde die Flexibilität erheblich steigern. Benutzer könnten eigene Räume erstellen, Einladungslinks generieren und Raumeinstellungen konfigurieren.

Eine Aufzeichnungsfunktionalität wäre besonders für Bildungsszenarien wertvoll. MediaSoup bietet bereits Grundlagen für die Aufzeichnung von Streams, die in eine vollständige Recording-Pipeline integriert werden könnten.

Neben Dateiübertragung könnten zusätzliche Chat-Features wie Reaktionen, Thread-Unterhaltungen oder @-Mentions die Kommunikation bereichern.

Für den produktiven Einsatz wären Load-Balancing-Mechanismen erforderlich.

## Schlussfolgerung

Im Rahmen dieses Projekts konnte gezeigt werden, wie eine funktionsfähige Videokonferenz-Anwendung mit modernen Webtechnologien umgesetzt werden kann. Die praktische Arbeit hat einen guten Einblick in die komplexen Abläufe und Herausforderungen von Echtzeitkommunikation im Browser vermittelt.

Die gewählte Softwarearchitektur hat sich dabei als sinnvoll erwiesen. Insbesondere die Entscheidung, die MediaSoup-Logik serverseitig umzusetzen und nicht im Browser laufen zu lassen. Gleichzeitig wurden die Grenzen von JavaScript und TypeScript im serverseitigen Einsatz deutlich.

Während der Entwicklung zeigte sich außerdem, wie dynamisch der Ablauf einer Videokonferenz ist und dass eine durchdachte Signalisierung und State-Management essenziell für die Anwendung sind.

Besonders positiv hervorzuheben ist die durchgängige Verwendung von TypeScript. Gemeinsame Typdefinitionen für Frontend und Backend reduzieren potenzielle Fehlerquellen und ermöglichen eine enge und saubere Zusammenarbeit beider Systeme.

Abschließend lässt sich festhalten, dass das Projekt einen realistischen Einblick in die Komplexität moderner browserbasierter Echtzeitkommunikation bietet. Die Arbeit mit WebRTC und MediaSoup hat ein vertieftes Verständnis für Echtzeitkommunikation im Web vermittelt und gezeigt, dass mit aktuellen Webstandards funktionale Alternativen zu kommerziellen Videokonferenzlösungen realisiert werden können.