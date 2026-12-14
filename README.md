# Fichados — Sistema Inteligente de Detección Temprana de Riesgo Académico

**Asignatura:** Fundamentos de Ingeniería de Software (SCC-1007)  
**Estado:** Propuesta de software documentada (análisis y diseño); aplicación no implementada.  
**Última actualización:** 13 de diciembre de 2026.

## 1. Contexto del proyecto

- **Problema:** La detección tardía del bajo rendimiento académico, inasistencias y factores de riesgo en estudiantes universitarios dificulta que tutores y personal institucional intervengan oportunamente antes de la reprobación o deserción escolar.
- **Objetivo:** Diseñar una propuesta de sistema inteligente que centralice indicadores académicos y de asistencia para alertar tempranamente sobre estudiantes en riesgo y gestionar su canalización con tutorías.
- **Alcance:** Incluye el modelado de procesos institucionales (AS-IS/TO-BE), especificación de requisitos funcionales y no funcionales (RF-01 a RF-06, RNF-01, RNF-02), prototipo exploratorio de interfaz, arquitectura de análisis UML y plan de aseguramiento de calidad; queda fuera la codificación del software y su despliegue en producción.
- **Logros del proyecto (puntos fuertes):** Se consolidó la trazabilidad completa desde las reglas de negocio hasta el modelo de clases y secuencia en [`docs/U4/`](docs/U4/), así como un plan de pruebas y matriz de riesgos verificables documentados en el informe de cierre [`docs/U5/`](docs/U5/).

## 2. Integrantes y roles por unidad

| Nombre y apellido | U1 | U2 | U3 | U4 | U5 |
|---|---|---|---|---|---|
| Gilberto Juárez Hernández | Análisis (*TecConect Libros*) | Desarrollo | Documentación | Coordinación | Coordinación |
| Karime Ortiz Reyes | Desarrollo | Análisis | Coordinación | Documentación y QA | Documentación y QA |
| Fernanda Jocelyn Pérez Muñoz | Análisis | Documentación | Desarrollo | Análisis | Desarrollo |
| Frida Zamora Quezada | Coordinación, calidad y documentación | Coordinación | Análisis | Desarrollo | Análisis |

**Cambios de integrantes o proyecto:** Gilberto Juárez Hernández se incorporó al equipo en la Unidad 2 procedente del proyecto *TecConect Libros* (donde participó durante la Unidad 1); el resto de las integrantes (Karime Ortiz Reyes, Fernanda Jocelyn Pérez Muñoz y Frida Zamora Quezada) se mantuvo desde la Unidad 1 en *Fichados*.

## 3. Evidencias finales en `main`

| Unidad | Qué se trabajó y qué se logró | Enlace real |
|---|---|---|
| U1 | Definición del problema, acta constitutiva y metodología de trabajo del equipo | [Evidencias U1](docs/U1/) |
| U2 | Modelado de procesos actuales (AS-IS) y propuestos (TO-BE) de seguimiento académico | [Evidencias U2](docs/U2/) |
| U3 | Especificación de requisitos verificables y boceto exploratorio de pantallas | [Evidencias U3](docs/U3/) |
| U4 | Modelo de análisis UML integrado (casos de uso, dominio, clases y secuencia) | [Informe U4](docs/U4/U4-E01_Sistema%20Inteligente%20de%20Gesti%C3%B3n%20Estudiantil%20y%20Riesgo%20Acad%C3%A9mico_ModeloAnalisis.pdf) |
| U5 | Plan de calidad, revisión cruzada, análisis individual y plan de continuidad | [Informe U5](https://github.com/a241000191-collab/fis-2026-e03-Fichados/blob/main/docs/U5/U5-E01_Fichados_CalidadYCierre.pdf) |
## 4. Originales y editables

| Trabajo | Enlace al original o carpeta |
|---|---|
| U2: procesos AS-IS y TO-BE | No disponible |
| U3: prototipo o wireframes | [Abrir capturas de prototipo](docs/U3/prototipo/) |
| U4: casos de uso, dominio, clases y secuencia del proyecto | [Abrir editables](docs/U4/modelos/) |

**Pruebas:** diseñadas, no ejecutadas; consultar el apartado B del informe U5.

## 5. Seguimiento y colaboración

- **Trello:** [Tablero del proyecto Fichados](https://trello.com/b/6ab3e228bbd12e23368b7581/fichados).
- **Actividad principal de U5:** [ACT-133 [U5] E01 · Consolidación del informe final PDF (A–I), integración en main y armado de ZIP](https://trello.com/c/NCit84Xa). — Se consolidaron los apartados A–I en el informe final PDF, se integraron las evidencias en `main` y se preparó el paquete de entrega.
- **PR individuales U5:** [Gilberto Juárez](https://github.com/a241000191-collab/fis-2026-e03-Fichados/pull/16) · [Karime Ortiz](https://github.com/a241000191-collab/fis-2026-e03-Fichados/pull/15) · [Fernanda Pérez](https://github.com/a241000191-collab/fis-2026-e03-Fichados/pull/13) · [Frida Zamora](https://github.com/a241000191-collab/fis-2026-e03-Fichados/pull/14).
- **Rama de integración U5:** [docs/u5-integracion](https://github.com/a241000191-collab/fis-2026-e03-Fichados/tree/docs/u5-integracion).
- **PR general hacia main:** [Consultar PR del repositorio](https://github.com/a241000191-collab/fis-2026-e03-Fichados/pulls).

## 6. Revisión cruzada y continuidad

- **Proyecto que revisamos:** Riego sin regarla.
- **Proyecto que nos revisó:** RE: Biblioteca.
- **Observaciones y decisiones:** consultar el apartado E del [informe U5](docs/U5/U5-E01_Fichados_CalidadYCierre.pdf).
- **Pendientes de continuidad:** consultar el apartado F del mismo informe.
- **Siguiente paso prioritario:** Validar institucionalmente con el área de tutorías y control escolar las reglas operativas y umbrales de canalización académica (`RF-06`), ya que de estas definiciones dependen tanto la lógica de generación automática de alertas como el cierre de las brechas de trazabilidad detectadas entre U3 y U4 antes de iniciar la fase de desarrollo.
