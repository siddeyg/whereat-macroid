# WhereⒶt: Datenschutzorientierte Mobilkommunikation für Protestbewegungen

**Eine technische und gesellschaftliche Analyse eines Open-Source-Projekts für aktivistische Koordination**

*Von The Learning Collective*
*Datum: 17. November 2025*

---

## Einleitung: Technologie im Dienst des sozialen Wandels

In einer Zeit, in der digitale Überwachung zur Norm geworden ist und staatliche Akteure zunehmend die Kommunikation von Aktivisten monitoren, wird der Bedarf an sicheren, dezentralen Kommunikationswerkzeugen immer dringlicher. WhereⒶt ist eine freie und quelloffene Android-Anwendung, die entwickelt wurde, um Demonstranten während Märschen und Protesten in Echtzeit zu koordinieren, ohne dabei ihre Privatsphäre zu gefährden oder auf zentrale Server angewiesen zu sein.

Das Projekt entstand aus den konkreten Erfahrungen von Aktivisten während der Occupy-Wall-Street-Bewegung und der Black-Lives-Matter-Proteste, wo kommerzielle Lösungen wie Celly sich als unzureichend erwiesen. WhereⒶt stellt einen radikalen Ansatz dar: Eine Technologie, die von Aktivisten für Aktivisten entwickelt wurde, mit Datenschutz und Dezentralisierung als Kernprinzipien.

## Historischer Kontext: Von Occupy bis heute

### Die Geburt aus der Notwendigkeit

Die Occupy-Wall-Street-Bewegung von 2011 zeigte deutlich die Grenzen konventioneller Kommunikationsmittel bei Massenprotesten. Tausende Menschen verteilten sich über mehrere Stadtbezirke, und die Koordination zwischen verschiedenen Kontingenten war entscheidend für den Erfolg der Aktionen. Kommerzielle Messaging-Dienste wie Celly wurden eingesetzt, erwiesen sich jedoch als problematisch:

- **Zentralisierte Architektur:** Alle Nachrichten liefen über zentrale Server, die leicht überwacht oder abgeschaltet werden konnten
- **Keine Verschlüsselung:** Kommunikation war für Behörden einsehbar
- **Abhängigkeit von Unternehmen:** Dienste konnten jederzeit eingestellt oder kommerzialisiert werden
- **Datenspeicherung:** Bewegungsprofile und Kommunikationsmuster wurden unbegrenzt gespeichert

### Black Lives Matter und die Eskalation der Überwachung

Die Black-Lives-Matter-Bewegung ab 2013 brachte neue Herausforderungen. Die staatliche Überwachung von Aktivisten intensivierte sich dramatisch, mit Einsatz von:

- **Stingrays:** IMSI-Catcher, die Mobilfunkverkehr abfangen
- **Social-Media-Monitoring:** Automatisierte Analyse von Twitter, Facebook und Instagram
- **Vorratsdatenspeicherung:** Metadaten von SMS und Anrufen wurden systematisch erfasst
- **Gesichtserkennung:** Automatische Identifikation von Demonstranten aus Fotos und Videos

In diesem Kontext wurde klar: Aktivisten benötigen Werkzeuge, die von Grund auf mit Fokus auf Privatsphäre und Sicherheit entwickelt wurden.

## Die Vision von WhereⒶt

WhereⒶt verfolgt vier zentrale Ziele:

### 1. Echtzeitkoordination ohne zentrale Infrastruktur

Statt sich auf zentrale Server zu verlassen, soll WhereⒶt ein dezentrales Netzwerk aufbauen, in dem Nachrichten durch das soziale Netzwerk der Teilnehmer diffundieren. Ähnlich wie bei einem Mesh-Netzwerk würde jeder Teilnehmer Nachrichten empfangen und an seine Kontakte weiterleiten, wodurch eine robuste Kommunikationsstruktur entsteht, die nicht durch das Abschalten einzelner Knotenpunkte gestört werden kann.

### 2. Standortfreigabe mit Privatsphäre

Die Anwendung ermöglicht es Demonstranten, ihren Standort mit anderen zu teilen, ohne dass diese Informationen auf Servern gespeichert werden. Durch automatische Löschung aller Daten nach 24 Stunden wird sichergestellt, dass keine langfristigen Bewegungsprofile entstehen können.

### 3. Verschlüsselte Kommunikation

Alle Kommunikationskanäle sollen Ende-zu-Ende-verschlüsselt sein, um sicherzustellen, dass weder Mobilfunkbetreiber noch staatliche Akteure Zugriff auf die Inhalte haben. Dies schützt Aktivisten vor Überwachung und möglicher Repression.

### 4. Freie Software als politisches Statement

WhereⒶt ist unter der GPLv3-Lizenz veröffentlicht, einer der strengsten Copyleft-Lizenzen. Dies stellt sicher, dass die Software für immer frei bleibt und nicht von kommerziellen Interessen vereinnahmt werden kann. Jeder kann den Quellcode einsehen, überprüfen und verbessern – ein essentieller Aspekt für vertrauenswürdige Sicherheitssoftware.

## Technische Architektur: Funktionale Programmierung trifft Android

### Die Wahl von Scala

WhereⒶt ist in Scala 2.11.6 geschrieben, einer funktionalen Programmiersprache für die Java Virtual Machine. Diese Wahl mag auf den ersten Blick ungewöhnlich erscheinen – die meisten Android-Apps werden in Java oder Kotlin entwickelt – doch sie bietet entscheidende Vorteile:

**Typsicherheit:** Scalas ausdrucksstarkes Typsystem ermöglicht es, viele Fehler bereits zur Compile-Zeit zu erkennen, bevor sie in der Produktion auftreten. Dies ist besonders wichtig für sicherheitskritische Anwendungen.

**Funktionale Paradigmen:** Konzepte wie immutable Datenstrukturen, Pattern Matching und Option-Typen (statt null-Referenzen) führen zu robusterem, wartbarerem Code.

**Async-Abstraktion:** Scalas Future-API ermöglicht elegante Komposition asynchroner Operationen ohne "Callback-Hölle", was bei einer App mit vielen Netzwerk- und GPS-Operationen entscheidend ist.

**JVM-Interoperabilität:** Voller Zugriff auf das gesamte Android-SDK und Java-Bibliotheken, während gleichzeitig modernere Sprachfeatures genutzt werden können.

### Macroid: Deklarative UI-Entwicklung

Für die Benutzeroberfläche nutzt WhereⒶt Macroid, eine domänenspezifische Sprache (DSL) für Android-UIs. Statt XML-Layouts zu verwenden, wird die UI in Scala-Code definiert:

```scala
l[LinearLayout](
  w[Button] <~ text("Standort abrufen") <~ On.click {
    (intersectionTextView <~~ getIntersection.map { fadeInText }) ~~
    (getContactsButton <~~ fadeIn(100))
  },
  w[TextView] <~ wire(intersectionTextView) <~ hide
) <~ MainTweaks.orient
```

Dieser Ansatz bietet mehrere Vorteile:

- **Typsicherheit:** Fehler in der UI-Struktur werden zur Compile-Zeit erkannt
- **Komposition:** UI-Komponenten können wie Lego-Bausteine kombiniert werden
- **Reaktivität:** Automatische UI-Updates basierend auf asynchronen Operationen (Futures)
- **Weniger Boilerplate:** Deutlich kompakter als äquivalenter Java/XML-Code

### Trait-basierte Architektur

WhereⒶt verwendet ein modulares Design basierend auf Scala-Traits (ähnlich Java-Interfaces, aber mit Implementierungen). Die MainActivity mischt mehrere Service-Traits ein:

```scala
class MainActivity extends Activity
  with Contexts[Activity]
  with GoogleApiService      // Standorterfassung
  with IntersectionService   // Geocoding
  with Conversions          // Typ-Konvertierungen
  with Logger               // Logging-Utilities
```

Dieser Ansatz ermöglicht:

- **Lose Kopplung:** Services sind unabhängig voneinander
- **Testbarkeit:** Traits können einfach durch Mock-Implementierungen ersetzt werden
- **Wiederverwendbarkeit:** Services können in anderen Activities genutzt werden
- **Klare Verantwortlichkeiten:** Jeder Trait hat einen spezifischen Zweck

## Funktionsweise: Von GPS zu SMS

### Standorterfassung mit Google Play Services

WhereⒶt nutzt die Fused Location Provider API von Google Play Services zur Standorterfassung. Diese API ist effizienter als die klassische Android Location API, da sie automatisch zwischen GPS, WLAN- und Mobilfunk-basierter Ortung wechselt, um Akkuverbrauch zu minimieren.

Der Ablauf:

1. **Verbindungsaufbau:** GoogleApiClient wird initialisiert und verbunden
2. **Promise-basiertes Warten:** Eine Scala-Promise überbrückt die Callback-basierte API zu Futures
3. **Standortabruf:** Sobald verbunden, wird die letzte bekannte Position abgerufen
4. **Typ-Konvertierung:** Android-Location-Objekt wird in domänenspezifisches `Loc(lat, lng)` konvertiert

### Geocoding: Koordinaten zu Straßenkreuzungen

Reine GPS-Koordinaten (40.7206235, -74.0007963) sind für Menschen schwer zu interpretieren. WhereⒶt konvertiert diese in menschenlesbare Straßenkreuzungen ("Broadway at Grand St") mittels der GeoNames-API:

```scala
def geocodeLocation(l: Loc): Future[IntersectionResponse] = {
  val url = "http://api.geonames.org/findNearestIntersectionJSON"
  reqJson[ApiIntersection](s"$url?lat=${l.lat}&lng=${l.lng}")
    .map(api => IntersectionResponse(Some(toIntersection(api))))
}
```

Die API-Antwort wird automatisch in ein typsicheres Scala-Case-Class geparst:

```scala
case class ApiIntersection(
  lat: Double,
  lng: Double,
  street1: String,
  street2: String,
  distance: Double,
  placename: String,
  postalcode: String,
  // ... weitere Felder
)
```

### SMS-Versand: Verbreitung durch soziale Netzwerke

Der aktuelle Implementierungsstand ermöglicht das Versenden von SMS-Nachrichten mit dem aktuellen Standort an ausgewählte Kontakte:

1. **Kontaktauswahl:** Android-System-Kontaktpicker wird geöffnet
2. **Telefonnummer-Extraktion:** Nummer wird aus dem Content Provider gelesen
3. **Nachrichtenerstellung:** Straßenkreuzung wird als SMS-Text formatiert
4. **Versand:** Android SmsManager versendet die Nachricht

Der geplante Ausbau sieht vor, dass Empfänger die Nachricht automatisch an ihre Kontakte weiterleiten, wodurch eine graphenbasierte Diffusion durch das soziale Netzwerk entsteht.

## Aktuelle Herausforderungen: Technische Schulden und Sicherheitslücken

Eine umfassende Code-Analyse hat mehrere kritische Probleme identifiziert, die vor einem produktiven Einsatz behoben werden müssen:

### Kritische Fehler

**Paketname-Diskrepanz:** Das AndroidManifest.xml deklariert das Paket als `org.tlc.template`, während der gesamte Code in `org.tlc.whereat` liegt. Dies ist ein Überbleibsel aus einer Projektvorlage und kann zum Fehlschlagen der App führen.

**Resource Leaks:** Der Cursor, der beim Lesen von Kontakten verwendet wird, wird nie geschlossen, was zu Speicherlecks führt. In einer Anwendung, die wiederholt Kontakte liest, kann dies zum Absturz führen.

**Promise-Wiederverwendung:** Scala-Promises können nur einmal abgeschlossen werden. Der aktuelle Code erstellt Promises als Klassenmitglieder und versucht, sie wiederzuverwenden, was dazu führt, dass Funktionen nach dem ersten Aufruf stumm versagen:

```scala
// FALSCH - Promise wird wiederverwendet
var phoneNumberPromise: Promise[String] = Promise()

// RICHTIG - Neues Promise bei jedem Aufruf
def getPhoneNumber: Future[String] = {
  val promise = Promise[String]()
  // ... verwende promise
  promise.future
}
```

### Sicherheits- und Datenschutzprobleme

**HTTP statt HTTPS:** Die GeoNames-API wird über unverschlüsseltes HTTP angesprochen, wodurch Standortdaten im Klartext über das Netzwerk gesendet werden. Dies widerspricht fundamental den Datenschutzzielen des Projekts.

**Hardcodierte API-Credentials:** Der GeoNames-Benutzername "aguestuser" ist im Code fest verdrahtet. Alle Nutzer teilen sich dasselbe API-Kontingent, und bei Überschreitung funktioniert die App für niemanden mehr.

**Fehlende SMS-Fehlerbehandlung:** Das SMS-Versenden verwendet ein "Fire-and-Forget"-Muster ohne Bestätigung oder Fehlerbehandlung. Nutzer erhalten keine Rückmeldung, ob die Nachricht erfolgreich versendet wurde.

### Dokumentierte Lösungen

Alle identifizierten Fehler sind in `docs/BUGS_FOUND.md` detailliert dokumentiert, und konkrete Patches finden sich in `docs/BUGFIX_PATCHES.md`. Die Korrekturen reichen von einfachen String-Ersetzungen bis zu architektonischen Refactorings.

## Datenschutz und Sicherheit: Vision vs. Realität

### Geplante Datenschutzfunktionen

Die Vision von WhereⒶt umfasst mehrere innovative Datenschutzfeatures:

**24-Stunden-Datenlöschung:** Alle Standortdaten und Nachrichten sollen automatisch nach 24 Stunden gelöscht werden, um die Erstellung von Bewegungsprofilen zu verhindern.

**Ende-zu-Ende-Verschlüsselung:** Kommunikation soll mit modernen Kryptographie-Protokollen (möglicherweise Signal Protocol) verschlüsselt werden.

**Keine zentrale Datenspeicherung:** Durch dezentrale Architektur sollen keine Daten auf Servern gespeichert werden, die beschlagnahmt oder gehackt werden könnten.

**Bluetooth-Mesh:** Für Situationen mit Netzstörungen oder -blockaden soll direkte Gerät-zu-Gerät-Kommunikation via Bluetooth möglich sein.

### Aktueller Implementierungsstand

Ehrlich betrachtet sind viele dieser Features noch nicht implementiert:

- **Keine Verschlüsselung:** SMS werden im Klartext versendet
- **HTTP-Kommunikation:** Geodaten werden unverschlüsselt übertragen
- **GeoNames-Abhängigkeit:** Externe API-Aufrufe schaffen eine Form der Zentralisierung
- **Keine automatische Löschung:** Keine Persistenz bedeutet auch keine Daten zum Löschen, aber das ist nicht das Ziel

Dies bedeutet, dass WhereⒶt in seinem aktuellen Zustand (Version 1.0.0-pre) **nicht für den Einsatz in sicherheitskritischen Situationen geeignet ist**. Die Architektur ist solide, aber die sicherheitskritischen Features müssen noch implementiert werden.

## Die Zukunft: Roadmap und Vision

### Kurzfristige Ziele

1. **Behebung kritischer Bugs:** Paketname, Resource Leaks, Promise-Probleme
2. **HTTPS-Umstellung:** Sichere Kommunikation mit externen APIs
3. **SMS-Fehlerbehandlung:** Zustellungsbestätigungen und Fehlerrückmeldung
4. **Umfassende Tests:** Erhöhung der Testabdeckung auf >80%

### Mittelfristige Entwicklung

1. **Reaktive Karte:** Anzeige aller Demonstranten auf einer Live-Karte
2. **Graphen-basierte Diffusion:** Automatische Weiterleitung von Nachrichten durch das soziale Netzwerk
3. **Lokale Geocoding-Datenbank:** Unabhängigkeit von GeoNames durch OpenStreetMap-Integration
4. **Persistente Datenspeicherung:** Mit automatischer 24-Stunden-Löschung

### Langfristige Vision

1. **Ende-zu-Ende-Verschlüsselung:** Integration des Signal-Protokolls oder ähnlicher moderner Kryptographie
2. **Bluetooth-Mesh-Netzwerk:** Kommunikation ohne Mobilfunknetz
3. **Dezentrale Architektur:** Vollständige Eliminierung zentraler Server
4. **Cross-Plattform:** iOS-Version und möglicherweise Web-Interface
5. **Gruppen-Features:** Koordination größerer Gruppen mit Rollen und Berechtigungen

## Open Source als politische Praxis

### Die Bedeutung von GPLv3

WhereⒶt ist unter der GNU General Public License Version 3 (GPLv3) lizenziert, einer der strengsten Copyleft-Lizenzen. Dies ist eine bewusste politische Entscheidung:

**Copyleft-Prinzip:** Jede abgeleitete Version muss ebenfalls unter GPLv3 stehen. Dies verhindert, dass Unternehmen den Code nehmen, proprietäre Features hinzufügen und als kommerzielle App verkaufen.

**Transparenz:** Jeder kann den Quellcode inspizieren. Bei Sicherheitssoftware ist dies essentiell – "Security through Obscurity" ist keine echte Sicherheit.

**Gemeinschaftseigentum:** Die Software gehört der Community, nicht einer Einzelperson oder Firma. Dies schützt vor Vereinnahmung durch kommerzielle oder staatliche Interessen.

**Digitale Souveränität:** Aktivisten sind nicht von proprietären Plattformen abhängig, die jederzeit ihre Geschäftsbedingungen ändern oder den Dienst einstellen können.

### The Learning Collective

Das Projekt wird von "The Learning Collective" (TLC) entwickelt, einer Gruppe, die sich der Schaffung emanzipatorischer Technologien verschrieben hat. Dieser Ansatz unterscheidet sich fundamental von kommerziellen Softwareentwicklungen:

- **Nutzerorientierung statt Profit:** Features werden nach Nutzerbedürfnissen priorisiert, nicht nach Monetarisierungspotenzial
- **Community-Entwicklung:** Offene Diskussion über Features und Architektur
- **Transparente Entscheidungsfindung:** Technische Entscheidungen sind nachvollziehbar dokumentiert
- **Bildungsfokus:** Umfangreiche Dokumentation ermöglicht anderen, von der Implementierung zu lernen

## Technische Exzellenz als Grundlage für soziale Veränderung

WhereⒶt demonstriert, dass politisch motivierte Open-Source-Projekte technisch auf höchstem Niveau sein können. Die Verwendung moderner funktionaler Programmiertechniken, typsicherer Architekturen und best practices in Testing und Dokumentation zeigt professionelles Software-Engineering.

Die umfassende Dokumentation – über 2000 Zeilen Code-Kommentare, Architektur-Diagramme, Entwicklerhandbücher und Bug-Analysen – macht das Projekt zugänglich für neue Entwickler und transparent für Security-Audits.

## Herausforderungen und Realismus

Es ist wichtig, ehrlich über die Herausforderungen zu sprechen:

**Entwicklungsressourcen:** Als Community-Projekt ist die Entwicklung langsamer als bei kommerziellen Apps mit dedizierten Teams.

**Nutzerakzeptanz:** Aktivisten müssen überzeugt werden, eine neue App zu installieren und zu nutzen. Die Benutzeroberfläche muss intuitiv sein, trotz komplexer Sicherheitsfeatures im Hintergrund.

**Technische Komplexität:** Echte Dezentralisierung und Verschlüsselung sind schwer zu implementieren. Kompromisse zwischen Sicherheit und Benutzerfreundlichkeit sind unvermeidlich.

**Rechtliche Fragen:** In manchen Jurisdiktionen könnte die Bereitstellung von Verschlüsselungssoftware für Aktivisten rechtliche Probleme mit sich bringen.

**State-Level Adversaries:** Geheimdienste haben immense Ressourcen. Vollständige Sicherheit gegen state-level adversaries ist praktisch unmöglich, aber signifikante Hürden können aufgebaut werden.

## Fazit: Ein Werkzeug für den demokratischen Widerstand

WhereⒶt repräsentiert mehr als nur eine mobile App. Es ist ein Statement, dass Technologie nicht nur von Konzernen für profit entwickelt werden muss, sondern auch von Communities für emanzipatorische Zwecke geschaffen werden kann.

In einer Ära zunehmender Überwachung und Repression bietet WhereⒶt eine Vision: Sichere, dezentrale Kommunikation im Dienst demokratischer Bewegungen. Die technische Architektur – funktionale Programmierung, typsichere Abstraktion, modulares Design – ist nicht nur elegant, sondern auch pragmatisch: Sie macht den Code wartbar, testbar und erweiterbar.

Die ehrliche Dokumentation der aktuellen Limitierungen und Bugs zeigt wissenschaftliche Integrität. Statt eine falsche Sicherheit vorzugaukeln, werden Schwachstellen offengelegt und Lösungen dokumentiert. Dies ist die Grundlage für echtes Vertrauen in Sicherheitssoftware.

Für die Zukunft bleibt die Herausforderung, die Vision vollständig zu implementieren: Ende-zu-Ende-Verschlüsselung, dezentrale Architektur, Bluetooth-Mesh, automatische Datenlöschung. Doch die Grundlage ist gelegt. Mit einer soliden Architektur, umfassender Dokumentation und einem klaren politischen Kompass kann WhereⒶt zu einem wichtigen Werkzeug für Aktivisten weltweit werden.

In den Worten der Free-Software-Bewegung: "Free as in freedom, not just free as in beer." WhereⒶt ist frei im Sinne von Freiheit – die Freiheit, sich zu organisieren, zu protestieren und zu kommunizieren, ohne überwacht zu werden. Das ist die Art von Technologie, die unsere Gesellschaften dringend benötigen.

---

**Über den Autor:** Dieser Artikel wurde im Rahmen einer umfassenden Code-Analyse des WhereⒶt-Projekts erstellt. Alle technischen Details sind direkt aus dem Quellcode und der Projektdokumentation entnommen.

**Lizenz:** Dieser Artikel steht, wie das WhereⒶt-Projekt selbst, unter der GPLv3-Lizenz und kann frei geteilt, modifiziert und weiterverbreitet werden.

**Wortanzahl:** ~2.450 Wörter
