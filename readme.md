# Sistema Tunomático – Supermercado

## Descripción General

El presente trabajo consiste en el modelado arquitectónico completo de un **Sistema de Gestión de Turnos Digitales (Tunomático)** orientado a entornos de supermercados, siguiendo buenas prácticas de diseño orientado a objetos y aplicando patrones de diseño reconocidos.

El objetivo del sistema es optimizar el flujo de atención al cliente desde su ingreso al establecimiento hasta la finalización de su servicio en el área de cajas. El diseño propuesto demuestra la transición completa desde los requerimientos funcionales hasta la arquitectura física, reflejando tanto el diseño lógico mediante diagramas UML como la distribución de componentes físicos del sistema.

Cuando un cliente ingresa al supermercado y necesita ser atendido, se dirige al kiosko digital ubicado en el área de cajas. Desde una pantalla táctil selecciona el tipo de atención requerida: **caja rápida, caja normal o devoluciones**. Una vez realizada la selección, el sistema genera un turno y emite un comprobante físico o digital para el usuario.

Mientras el cliente espera, las pantallas distribuidas en el supermercado muestran el número del turno que está siendo atendido en cada caja. Cuando el cajero finaliza una atención, puede llamar al siguiente turno desde su estación de trabajo, provocando una actualización simultánea en pantallas y aplicación móvil. Paralelamente, un supervisor monitorea el estado de las colas en tiempo real, visualizando tiempos de espera, cantidad de clientes pendientes y rendimiento de atención.

---

## Diagrama de Casos de Uso UML

![Diagrama de Casos de Uso](imagenes/caso-de-uso.png)

### Actores del Sistema

| Actor | Rol |
|--------|-----|
| Cliente | Usuario que interactúa con el kiosko digital para solicitar un turno según el tipo de atención requerida. |
| Cajero | Empleado encargado de llamar y atender a los clientes en caja. |
| Supervisor | Responsable de monitorear el estado de las colas y generar reportes operacionales. |

### Casos de Uso Principales

- Sacar Turno  
- Atender Cliente  
- Llamar Próximo Turno  
- Monitoreo de Fila  
- Generar Reportes  

### Relaciones de Inclusión (`<<include>>`)

Las relaciones de inclusión representan procesos obligatorios que forman parte del flujo principal del sistema.

- **Sacar Turno `<<include>>` Seleccionar Tipo Atención:** para emitir un turno el sistema obliga al cliente a categorizar su atención (caja rápida, normal o devoluciones).

- **Sacar Turno `<<include>>` Emitir Comprobante:** una vez generado el turno, el sistema debe emitir obligatoriamente un comprobante físico o digital.

- **Atender Cliente `<<include>>` Llamar Próximo Turno:** para iniciar una nueva atención el cajero debe ejecutar obligatoriamente la llamada del turno correspondiente.

- **Llamar Próximo Turno `<<include>>` Actualizar Pantalla / Actualizar App Móvil:** al llamar un turno, el sistema actualiza automáticamente todos los medios de visualización del usuario.

### Relaciones de Extensión (`<<extend>>`)

Las relaciones de extensión representan funcionalidades opcionales o condicionadas.

- **Reimprimir Comprobante `<<extend>>` Emitir Comprobante:** si el usuario pierde el comprobante, el sistema permite generar una copia del turno.

- **Enviar Notificación Próximo Turno `<<extend>>` Llamar Próximo Turno:** el sistema puede enviar alertas anticipadas cuando el cliente esté próximo a ser llamado.

- **Abrir Caja Adicional `<<extend>>` Monitoreo Fila:** el supervisor puede habilitar una nueva caja cuando detecta congestión en las colas.

### Justificación del Diseño

La separación entre **Cliente, Cajero y Supervisor** permite mantener una correcta segregación de responsabilidades dentro del sistema. Cada actor posee permisos y funciones diferenciadas, reduciendo acoplamiento y mejorando la organización operativa.

Las relaciones `<<include>>` y `<<extend>>` fueron aplicadas siguiendo el estándar **UML 2.5**, garantizando coherencia técnica y legibilidad del diagrama.

---

## Diagrama de Clases UML con Patrones Aplicados

![Diagrama de Clases](imagenes/clase-drawio.png)

### Patrones Aplicados

#### Patrón Singleton — `ConfiguracionSistema`

**Problema que resuelve:** el sistema requiere acceder desde múltiples componentes a configuraciones globales como tiempo máximo de espera, cantidad máxima de turnos y parámetros operacionales.

**Solución aplicada:** `ConfiguracionSistema` implementa el patrón **Singleton**, permitiendo mantener una única instancia global accesible desde cualquier componente del sistema mediante `getInstancia()`.

**Impacto en el diseño:** se evita la inconsistencia de parámetros y la duplicación innecesaria de configuraciones entre módulos.

---

#### Patrón Prototype — `Turno` y `PlantillaTurno`

**Problema que resuelve:** cada vez que un cliente solicita un turno, el sistema necesita crear objetos con configuraciones predefinidas según el tipo de atención.

**Solución aplicada:** `PlantillaTurno` funciona como prototipo base y expone el método `clone()`, permitiendo generar nuevos turnos desacoplados de la lógica de construcción. La clase `Turno` también implementa clonación para reutilización de objetos cuando sea necesario.

**Impacto en el diseño:** el sistema reduce el acoplamiento y facilita la incorporación de nuevos tipos de atención sin modificar la lógica principal.

---

#### Patrón Bridge — `InterfazPantalla` y `Renderizador`

**Problema que resuelve:** el sistema debe funcionar sobre distintos dispositivos físicos de visualización, utilizando tecnologías diferentes como pantallas LED y LCD.

**Solución aplicada:** el patrón **Bridge** separa la abstracción (`InterfazPantalla`) de la implementación (`Renderizador`), permitiendo que ambas jerarquías evolucionen de manera independiente.

**Impacto en el diseño:** el sistema puede incorporar nuevos dispositivos o tecnologías de renderizado sin alterar la lógica de negocio existente.

### Estructura General de Clases

- **GestorTurnos:** clase principal encargada de administrar turnos, configuraciones y comunicación con pantallas.

- **PrototipoTurno:** interfaz del patrón Prototype que define el contrato de clonación.

- **Turno:** entidad principal del sistema encargada de representar una atención.

- **PlantillaTurno:** prototipo base utilizado para generar nuevos turnos.

- **ConfiguracionSistema:** clase global encargada de administrar parámetros del sistema.

- **InterfazPantalla:** abstracción principal del patrón Bridge.

- **PantallaKiosko / PantallaCaja:** implementaciones concretas de visualización.

- **Renderizador:** interfaz responsable del renderizado de información.

- **RenderizadorLED / RenderizadorLCD:** implementaciones concretas adaptadas a tecnologías físicas.

- **TipoAtencion / EstadoTurno:** enumeraciones utilizadas para categorizar turnos y estados del sistema.

---

## Diagrama de Implementación UML

![Diagrama de Implementación](imagenes/diagrama-implementacionn.png)

### Nodos y Componentes Desplegados

| Nodo | Tipo | Componentes |
|------|------|-------------|
| Kiosko de Turno | Device | Clonador de Turnos (Prototype), PantallaKiosko, RenderizadorLED |
| Servidor Central | Server | ConfiguracionSistema (Singleton), GestorTurnos, Base de Datos SQLite |
| Pantallas de Caja | Device | PantallaCaja, RenderizadorLCD |
| Monitor Supervisor | Device | Dashboard de Colas |
| App Móvil Cliente | Device | Turno Digital |

### Decisiones Técnicas y Arquitectónicas

**Singleton en el Servidor Central:** `ConfiguracionSistema` se encuentra desplegado exclusivamente en el servidor, garantizando una única fuente de configuración para todo el sistema.

**Prototype en Kiosko y App Móvil:** el kiosko utiliza plantillas de turnos para clonar configuraciones predefinidas y generar nuevos turnos de manera desacoplada.

**Bridge en dispositivos de visualización:** las pantallas del sistema utilizan renderizadores distintos según el hardware disponible, permitiendo escalabilidad sin modificar componentes existentes.

### Protocolos de Comunicación

- **TCP/IP** entre kiosko y servidor central para emisión de turnos.
- **WebSocket** entre servidor y pantallas para actualización en tiempo real.
- **HTTP REST** para consultas del monitor de supervisión.
- **HTTPS** entre servidor y aplicación móvil.

### Stack Tecnológico

- **Sistema Operativo:** Ubuntu 22 LTS  
- **Lenguaje / Plataforma:** Java 21  
- **Base de Datos:** SQLite  
- **Arquitectura:** Orientada a Objetos  
- **Modelado:** UML 2.5  

---

## Reflexiones Finales del Modelado

La aplicación de patrones de diseño permitió resolver problemas concretos dentro del dominio del sistema. El patrón **Singleton** evitó inconsistencias de configuración entre dispositivos, **Prototype** simplificó la creación de turnos desacoplando la construcción de objetos y **Bridge** permitió independizar la lógica visual de las tecnologías físicas de renderizado.

La transición desde los diagramas de casos de uso hasta la implementación física evidenció cómo un modelado orientado a objetos correctamente estructurado facilita la mantenibilidad, escalabilidad y evolución futura del sistema.

El diseño propuesto demuestra que el uso adecuado de patrones de diseño no solo mejora la calidad del software, sino que también permite construir arquitecturas más flexibles y preparadas para entornos reales de operación.

---

**Modelado desarrollado siguiendo estándar UML 2.5**