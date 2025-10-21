---

# 🧱 Part I – Fundamentals and Universal Principles

---

## 1. What is Software Architecture

### 1.1 Definition and Scope
- Formal definitions (Bass, Clements, Kazman, IEEE 1471)  
- Difference between design, implementation and architecture  
- What architecture is not (code, frameworks, low-level technical details)

### 1.2 Goals of Architecture
- Ensure quality attributes (maintainability, scalability, resilience, security, performance)  
- Coordinate technical and strategic vision  
- Serve as a common language between business and technology

### 1.3 Types of Architecture
- **Logical architecture** (system structuring)  
- **Physical architecture** (infrastructure, deployment)  
- **Development architecture** (code organization)  
- **Process architecture** (interaction and concurrency)  
- **Data architecture** (flow and storage)

### 1.4 Value of Architecture
- Reduce technical debt and risk  
- Enable evolution and scalability  
- Support strategic business decisions

---

## 2. The Architect Role and Soft Skills

### 2.1 Key Responsibilities
- Design the technical vision of the system  
- Align architecture with business objectives  
- Select technologies and define standards  
- Oversee implementation and maintain architectural coherence

### 2.2 Types of Architects
- **Solution Architect** – overall system vision  
- **Software Architect** – product technical design  
- **Enterprise Architect** – alignment between business and IT  
- **Infrastructure/Cloud Architect** – deployment and scalability

### 2.3 Soft Skills
- Effective communication (with developers, executives and stakeholders)  
- Negotiation and conflict management  
- Influence without authority and technical leadership  
- Mentoring and teamwork  
- Critical and systems thinking

### 2.4 Professional Ethics
- Transparency in technical decisions  
- Responsibility for security, privacy and sustainability  
- Promote quality over urgency

---

## 3. Fundamental Principles

### 3.1 Classic Principles
- **DRY (Don’t Repeat Yourself)**  
- **KISS (Keep It Simple, Stupid)**  
- **YAGNI (You Aren’t Gonna Need It)**  
- **Separation of Concerns**  
- **High Cohesion / Low Coupling**

### 3.2 SOLID Principles
1. **Single Responsibility Principle**  
   Each module or class should have a single reason to change.  
2. **Open/Closed Principle**  
   Open for extension, closed for modification.  
3. **Liskov Substitution Principle**  
   Subtypes should be substitutable for their base types.  
4. **Interface Segregation Principle**  
   Prefer small, specific interfaces.  
5. **Dependency Inversion Principle**  
   Depend upon abstractions, not concretions.

### 3.3 Other Design Principles
- **Inversion of Control (IoC)**  
- **Law of Demeter (Principle of Least Knowledge)**  
- **Composition over Inheritance**  
- **Encapsulation and Abstraction**

### 3.4 Practical Application
- How to translate principles into concrete architectural decisions  
- Examples in OOP, FP and reactive/functional architectures

---

## 4. Conway's Law and Team Topologies

### 4.1 Conway's Law
> “Organizations which design systems are constrained to produce designs which are copies of the communication structures of these organizations.”

- Practical implications on software structure  
- Case studies: organizational monoliths → technical monoliths  
- How to use Conway's Law to your advantage (inverse Conway maneuver)

### 4.2 Team Topologies (Skelton & Pais)
- Team types:  
  - **Stream-aligned** (aligned to a flow of value)  
  - **Platform** (common enabling services)  
  - **Enabling** (help teams adopt new tech/skills)  
  - **Complicated-subsystem** (experts in complex areas)
- Team interaction modes: collaboration, X-as-a-service, facilitation

### 4.3 Socio-technical Design
- Architecture as a reflection of organizational culture  
- Communication, ownership and team autonomy  
- Balancing technical and human structure

---

## 5. Architectural Perspectives and Views

### 5.1 The 4+1 Model (Kruchten)
1. **Logical view** – classes, objects, modules  
2. **Process view** – concurrency, synchronization  
3. **Development view** – source code organization  
4. **Physical view** – deployment and topology  
5. **Scenarios (+1)** – use cases that validate other views

### 5.2 C4 Model (Simon Brown)
- Context → Containers → Components → Code  
- Benefits of incremental visual modelling  
- Recommendations for documenting with C4 and PlantUML

### 5.3 ArchiMate and Formal Notations
- The Open Group standard  
- Relationships between layers: motivation, strategy, application, technology  
- Integration with Enterprise Architecture (TOGAF)

### 5.4 Documentation and Communication
- How to choose the right level of detail for the audience  
- Diagrams vs explanatory text  
- Tools for living documentation (Structurizr, ADRs, Markdown + PlantUML)

---

## 6. Economics of Architecture

### 6.1 Economic Perspective
- Architecture as an investment decision  
- Total Cost of Ownership (TCO)  
- Return on Investment (ROI)

### 6.2 Decision Strategies
- **Build vs Buy vs Integrate**  
- Cost-benefit analysis  
- Trade-offs between short- and long-term

### 6.3 Managing Technical Debt
- Types of debt: deliberate, inadvertent, obsolete  
- Quantification and prioritization of debt repayment  
- Effective communication with stakeholders

### 6.4 Sustainability and Longevity
- Hidden costs of complexity  
- Design for change, not for permanence  
- Long-term success metrics

---

**Cross references:** [Main Canon](./00-software-architecture-canon_en.md) · [Part II – The Architectural Process](./02-part-ii-process_en.md)

