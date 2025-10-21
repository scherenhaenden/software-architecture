---

# 🧱 Parte I – Fundamentos y Principios Universales

---

## 1. Qué es la Arquitectura de Software

### 1.1 Definición y Alcance
- Definiciones formales (Bass, Clements, Kazman, IEEE 1471)  
- Diferencia entre diseño, implementación y arquitectura  
- Qué no es arquitectura (código, frameworks, detalles técnicos)  

### 1.2 Objetivos de la Arquitectura
- Garantizar atributos de calidad (mantenibilidad, escalabilidad, resiliencia, seguridad, rendimiento)  
- Coordinar la visión técnica y estratégica  
- Servir como lenguaje común entre negocio y tecnología  

### 1.3 Tipos de Arquitectura
- **Arquitectura lógica** (estructuración del sistema)  
- **Arquitectura física** (infraestructura, despliegue)  
- **Arquitectura de desarrollo** (estructuración del código)  
- **Arquitectura de procesos** (interacción y concurrencia)  
- **Arquitectura de datos** (flujo y almacenamiento)  

### 1.4 Valor de la Arquitectura
- Reducir deuda técnica y riesgo  
- Facilitar evolución y escalabilidad  
- Soporte a decisiones estratégicas de negocio  

---

## 2. Rol del Arquitecto y Habilidades Blandas

### 2.1 Responsabilidades Clave
- Diseñar la visión técnica del sistema  
- Alinear la arquitectura con los objetivos del negocio  
- Seleccionar tecnologías y definir estándares  
- Supervisar la implementación y mantener la coherencia arquitectónica  

### 2.2 Tipos de Arquitectos
- **Solution Architect** – visión integral del sistema  
- **Software Architect** – diseño técnico del producto  
- **Enterprise Architect** – alineación entre negocio y TI  
- **Infrastructure/Cloud Architect** – despliegue y escalabilidad  

### 2.3 Habilidades Blandas
- Comunicación efectiva (con desarrolladores, directivos y stakeholders)  
- Negociación y gestión de conflictos  
- Influencia sin autoridad y liderazgo técnico  
- Mentorización y trabajo en equipo  
- Pensamiento crítico y sistémico  

### 2.4 Ética Profesional
- Transparencia en decisiones técnicas  
- Responsabilidad en seguridad, privacidad y sostenibilidad  
- Promover la calidad por encima de la urgencia  

---

## 3. Principios Fundamentales

### 3.1 Principios Clásicos
- **DRY (Don’t Repeat Yourself)**  
- **KISS (Keep It Simple, Stupid)**  
- **YAGNI (You Aren’t Gonna Need It)**  
- **Separation of Concerns**  
- **High Cohesion / Low Coupling**

### 3.2 Principios SOLID
1. **Single Responsibility Principle**  
   Cada módulo o clase debe tener una sola razón para cambiar.  
2. **Open/Closed Principle**  
   Abierto para extensión, cerrado para modificación.  
3. **Liskov Substitution Principle**  
   Las subclases deben poder sustituir a sus superclases.  
4. **Interface Segregation Principle**  
   Interfaces pequeñas y específicas.  
5. **Dependency Inversion Principle**  
   Las dependencias deben ser hacia abstracciones, no implementaciones.  

### 3.3 Otros Principios de Diseño
- **Inversión de Control (IoC)**  
- **Principio de Sustitución de Deméter (Law of Demeter)**  
- **Principio de Composición sobre Herencia**  
- **Principio de Encapsulación y Abstracción**  

### 3.4 Aplicación Práctica
- Cómo traducir principios a decisiones arquitectónicas concretas  
- Ejemplos en OOP, FP y arquitectura funcional reactiva  

---

## 4. Ley de Conway y Team Topologies

### 4.1 Ley de Conway
> “Las organizaciones que diseñan sistemas tienden a producir diseños que reflejan las estructuras de comunicación de esas organizaciones.”

- Implicaciones prácticas en la estructura de software  
- Casos de estudio: Monolitos organizacionales → monolitos técnicos  
- Cómo usar la Ley de Conway a tu favor (Conway inversa)  

### 4.2 Team Topologies (Skelton & Pais)
- Tipos de equipos:  
  - **Stream-aligned** (alineados a flujo de valor)  
  - **Platform** (soporte común)  
  - **Enabling** (facilitan conocimiento)  
  - **Complicated-subsystem** (expertos en áreas complejas)  
- Interacciones entre equipos: *collaboration, X-as-a-service, facilitation*  

### 4.3 Diseño Socio-técnico
- Arquitectura como reflejo de la cultura organizacional  
- Comunicación, ownership y autonomía de equipos  
- Equilibrio entre estructura técnica y humana  

---

## 5. Perspectivas y Vistas Arquitectónicas

### 5.1 El Modelo 4+1 (Kruchten)
1. **Vista Lógica** – clases, objetos, módulos  
2. **Vista de Procesos** – concurrencia, sincronización  
3. **Vista de Desarrollo** – estructura del código fuente  
4. **Vista Física** – despliegue y topología  
5. **Escenarios (+1)** – casos de uso que validan las demás vistas  

### 5.2 C4 Model (Simon Brown)
- Contexto → Contenedores → Componentes → Código  
- Ventajas del modelado visual incremental  
- Recomendaciones para documentar con C4 y PlantUML  

### 5.3 ArchiMate y Notaciones Formales
- Estándar de The Open Group  
- Relaciones entre capas: motivación, estrategia, aplicación, tecnología  
- Integración con Enterprise Architecture (TOGAF)  

### 5.4 Documentación y Comunicación
- Cómo elegir el nivel de detalle correcto según la audiencia  
- Diagramas vs. texto explicativo  
- Herramientas de documentación viva (Structurizr, ADRs, Markdown + PlantUML)  

---

## 6. Economía de la Arquitectura

### 6.1 Perspectiva Económica
- La arquitectura como decisión de inversión  
- Coste total de propiedad (TCO)  
- Retorno de inversión (ROI)  

### 6.2 Estrategias de Decisión
- **Build vs Buy vs Integrate**  
- Análisis de coste-beneficio  
- Trade-offs entre corto y largo plazo  

### 6.3 Gestión de la Deuda Técnica
- Tipos de deuda: deliberada, inadvertida, obsoleta  
- Cuantificación y priorización del “pago” de deuda  
- Comunicación efectiva con stakeholders  

### 6.4 Sostenibilidad y Longevidad
- Costes ocultos de la complejidad  
- Diseño para el cambio y no para la estabilidad  
- Métricas de éxito a largo plazo  

---

**Referencias cruzadas:** [Canon Principal](./00-software-architecture-canon_es.md) · [Parte II – El Proceso Arquitectónico](./02-part-ii-process_es.md)
