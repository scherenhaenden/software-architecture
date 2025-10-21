---

# 🧱 Teil I – Grundlagen und universelle Prinzipien

---

## 1. Was ist Software-Architektur

### 1.1 Definition und Umfang
- Formale Definitionen (Bass, Clements, Kazman, IEEE 1471)  
- Unterschied zwischen Design, Implementierung und Architektur  
- Was Architektur nicht ist (Code, Frameworks, technische Details)

### 1.2 Ziele der Architektur
- Sicherstellung von Qualitätsattributen (Wartbarkeit, Skalierbarkeit, Resilienz, Sicherheit, Leistung)  
- Koordination der technischen und strategischen Vision  
- Dienen als gemeinsame Sprache zwischen Geschäft und Technologie

### 1.3 Architekturtypen
- **Logische Architektur** (Systemstrukturierung)  
- **Physische Architektur** (Infrastruktur, Deployment)  
- **Entwicklungsarchitektur** (Code-Organisation)  
- **Prozessarchitektur** (Interaktion und Nebenläufigkeit)  
- **Datenarchitektur** (Datenfluss und Speicherung)

### 1.4 Wert der Architektur
- Reduzierung technischer Schulden und Risiko  
- Ermöglichen von Evolution und Skalierbarkeit  
- Unterstützung strategischer Geschäftsentscheidungen

---

## 2. Die Rolle des Architekten und Soft Skills

### 2.1 Hauptverantwortlichkeiten
- Gestaltung der technischen Vision des Systems  
- Abstimmung der Architektur mit Geschäftsobjektiven  
- Auswahl von Technologien und Definition von Standards  
- Überwachung der Implementierung und Sicherstellung architektonischer Kohärenz

### 2.2 Architektentypen
- **Solution Architect** – ganzheitliche Systemvision  
- **Software Architect** – technisches Produktdesign  
- **Enterprise Architect** – Ausrichtung von Geschäft und IT  
- **Infrastructure/Cloud Architect** – Deployment und Skalierbarkeit

### 2.3 Soft Skills
- Effektive Kommunikation (mit Entwicklern, Führungskräften und Stakeholdern)  
- Verhandlungs- und Konfliktmanagement  
- Einfluss ohne Autorität und technisches Leadership  
- Mentoring und Teamarbeit  
- Kritisches und systemisches Denken

### 2.4 Berufsethik
- Transparenz bei technischen Entscheidungen  
- Verantwortung für Sicherheit, Datenschutz und Nachhaltigkeit  
- Qualität über Dringlichkeit stellen

---

## 3. Grundlegende Prinzipien

### 3.1 Klassische Prinzipien
- **DRY (Don’t Repeat Yourself)**  
- **KISS (Keep It Simple, Stupid)**  
- **YAGNI (You Aren’t Gonna Need It)**  
- **Separation of Concerns**  
- **High Cohesion / Low Coupling**

### 3.2 SOLID-Prinzipien
1. **Single Responsibility Principle**  
   Jedes Modul oder jede Klasse sollte nur einen Grund zur Änderung haben.  
2. **Open/Closed Principle**  
   Offen für Erweiterung, geschlossen für Modifikation.  
3. **Liskov Substitution Principle**  
   Untertypen sollten durch ihre Basistypen ersetzt werden können.  
4. **Interface Segregation Principle**  
   Kleine, spezifische Schnittstellen bevorzugen.  
5. **Dependency Inversion Principle**  
   Abhängigkeiten sollten von Abstraktionen, nicht von Implementierungen sein.

### 3.3 Weitere Designprinzipien
- **Inversion of Control (IoC)**  
- **Gesetz von Demeter (Prinzip des geringsten Wissens)**  
- **Komposition vor Vererbung**  
- **Kapselung und Abstraktion**

### 3.4 Praktische Anwendung
- Wie man Prinzipien in konkrete architektonische Entscheidungen übersetzt  
- Beispiele in OOP, FP und reaktiven/funktionalen Architekturen

---

## 4. Conways Gesetz und Team Topologies

### 4.1 Conways Gesetz
> "Organisationen, die Systeme entwerfen, sind gezwungen, Designs zu produzieren, die Kopien der Kommunikationsstrukturen dieser Organisationen sind."

- Praktische Auswirkungen auf Softwarestrukturen  
- Fallstudien: organisatorische Monolithen → technische Monolithen  
- Wie man Conways Gesetz zu seinen Gunsten nutzt (inverse Conway-Manöver)

### 4.2 Team Topologies (Skelton & Pais)
- Teamtypen:  
  - **Stream-aligned** (an Wertstrom ausgerichtet)  
  - **Platform** (gemeinsame unterstützende Dienste)  
  - **Enabling** (helfen Teams neue Technologien/Fähigkeiten anzunehmen)  
  - **Complicated-subsystem** (Experten für komplexe Bereiche)
- Interaktionsmodi der Teams: Zusammenarbeit, X-as-a-service, Facilitation

### 4.3 Sozio-technisches Design
- Architektur als Spiegel der Organisationskultur  
- Kommunikation, Ownership und Autonomie der Teams  
- Balance zwischen technischer und menschlicher Struktur

---

## 5. Architektonische Perspektiven und Sichten

### 5.1 Das 4+1 Modell (Kruchten)
1. **Logische Sicht** – Klassen, Objekte, Module  
2. **Prozesssicht** – Nebenläufigkeit, Synchronisation  
3. **Entwicklungssicht** – Organisation des Quellcodes  
4. **Physische Sicht** – Deployment und Topologie  
5. **Szenarien (+1)** – Anwendungsfälle, die die anderen Sichten validieren

### 5.2 C4 Model (Simon Brown)
- Kontext → Container → Komponenten → Code  
- Vorteile der inkrementellen visuellen Modellierung  
- Empfehlungen zur Dokumentation mit C4 und PlantUML

### 5.3 ArchiMate und formale Notationen
- The Open Group Standard  
- Beziehungen zwischen Schichten: Motivation, Strategie, Anwendung, Technologie  
- Integration mit Enterprise Architecture (TOGAF)

### 5.4 Dokumentation und Kommunikation
- Wie man das richtige Detailniveau für die Zielgruppe wählt  
- Diagramme vs erklärender Text  
- Tools für lebende Dokumentation (Structurizr, ADRs, Markdown + PlantUML)

---

## 6. Ökonomie der Architektur

### 6.1 Ökonomische Perspektive
- Architektur als Investitionsentscheidung  
- Total Cost of Ownership (TCO)  
- Return on Investment (ROI)

### 6.2 Entscheidungsstrategien
- **Build vs Buy vs Integrate**  
- Kosten-Nutzen-Analyse  
- Trade-offs zwischen kurz- und langfristig

### 6.3 Management von technischer Schuld
- Arten von Schuld: deliberat, inadvertent, obsolete  
- Quantifizierung y priorización del pago de deuda  
- Comunicación efectiva con stakeholders

### 6.4 Sostenibilidad y Longevidad
- Costes ocultos de la complejidad  
- Diseño para el cambio, no para la permanencia  
- Métricas de éxito a largo plazo

---

**Referencias cruzadas:** [Canon Principal](./00-software-architecture-canon_es.md) · [Parte II – El Proceso Arquitectónico](./02-part-ii-process_es.md)

