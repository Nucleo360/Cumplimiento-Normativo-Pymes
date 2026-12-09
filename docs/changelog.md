# Changelog

Historial de cambios de la documentación pública de **Nucleo360** (<https://nucleo360.com>).
Formato basado en [Keep a Changelog](https://keepachangelog.com/es/1.0.0/); fechas en ISO 8601.

## [Unreleased]

- Runbooks por rol (responsable de RRHH, administrador, empleado).
- Fichas individuales del glosario (un archivo por término).
- Guías de registro horario en obra y en comercio con varios centros.
- Guías de horas extraordinarias, absentismo y KPIs de RRHH.
- Calendario laboral 2027 (en Markdown y en `.ics`), en cuanto se publique en el BOE la resolución de fiestas laborales.

## [1.4.1] — 2026-12-09

### Fixed

- **Reducción de jornada por cuidado (art. 37.6 ET):** la guía recogía la redacción de la Ley 4/2026, que el Real Decreto-ley 31/2026 sustituyó con efectos del mismo 23 de octubre. Vuelven el cónyuge y la pareja de hecho, y los límites de 18, 23 y 26 años en la reducción por cáncer u otra enfermedad grave; desde el 26 de noviembre se añaden los cuidados paliativos (Real Decreto-ley 42/2026).
- **Permisos:** permiso por duelo de 10 días laborables (o 3 + 2), día de la prestación de ayuda para morir (art. 37.3.i), la donación pasa a la letra h y la suspensión por nacimiento a 20 semanas (Real Decreto-ley 42/2026, en vigor desde el 26 de noviembre de 2026 y pendiente de convalidación).
- **Calendario de obligaciones:** declaran las retenciones del IRPF cada mes las empresas con más de 6.010.121,04 euros de volumen de operaciones (art. 71.3 del Reglamento del IVA), no las del registro de devolución mensual.

## [1.4.0] — 2026-12-09

### Added

- **Doce documentos nuevos de cumplimiento normativo**, publicados antes en nucleo360.com/recursos: protocolo frente al acoso; políticas de uso de dispositivos digitales y de inteligencia artificial; oferta de empleo sin sesgos; qué exponer en el tablón del centro de trabajo; IA en la selección de personal (Reglamento (UE) 2024/1689 y Ómnibus 2026/1744); RGPD y biometría en el fichaje; preguntas prohibidas en una entrevista; formación obligatoria por ley; calendario de obligaciones laborales; reducción de jornada por cuidado tras la Ley 4/2026; y qué obliga hoy en el registro horario mientras no exista el real decreto del registro digital.
- **Índice por materia** en el README y en Read the Docs, con las materias del mapa de cumplimiento normativo de Nucleo360.

### Changed

- El repositorio se llama ahora **Cumplimiento-Normativo-Pymes** y vive en la organización Nucleo360 (https://github.com/Nucleo360/Cumplimiento-Normativo-Pymes). Las direcciones anteriores redirigen a la nueva.
- Read the Docs publica todas las guías, no solo cuatro: se copian a `docs/` en cada build.
- «Registro inmutable» pasa a «registro con trazabilidad e historial de modificaciones» en todos los documentos, y «RD 8/2019» a «RD-ley 8/2019».

### Fixed (9-12-2026, ya publicados en main)

- Ley 2/2023: las empresas de 250 o más trabajadores quedaron obligadas el **13 de junio de 2023** (no el 17), y el nombre oficial es Autoridad Independiente de Protección **del** Informante.
- Acoso: el deber de arbitrar procedimientos está en el **art. 12.1 de la LO 10/2022**; el art. 48 de la LO 3/2007 obliga a promover condiciones de trabajo.
- Descanso entre jornadas: 12 horas como regla general, con la reducción a 7 horas el día del cambio de turno (**art. 19.2 del RD 1561/1995**).
- Reducción por cuidado de hijo o hija con cáncer u otra enfermedad grave, según la redacción del art. 37.6 ET de la **Ley 4/2026**.

## [1.3.0] — 2026-10-09

### Added

- **Playbook:** qué entregar y en qué plazo cuando una persona trabajadora pide su registro horario (art. 34.9 ET, arts. 12 y 15 del RGPD y art. 13 de la LOPDGDD).
- **Checklist:** medidas LGTBI en las empresas de más de 50 personas trabajadoras (art. 15.1 de la Ley 4/2023 y Real Decreto 1026/2024): cómputo de la plantilla, plazos, contenido mínimo y protocolo.
- **Plantilla:** cuadrante de turnos mensual, en Markdown y en CSV, con diez comprobaciones legales antes de publicarlo.
- **Guías:** cuánto tiempo hay que conservar cada documento laboral, y permisos, reducciones de jornada y suspensiones por cuidado, con las diecinueve semanas de la suspensión por nacimiento y cuidado del menor.

### Changed

- Cada documento nuevo lleva en la cabecera su fecha de última actualización.
- El índice del README incluye los cinco documentos nuevos y enlaza a los datos abiertos en Hugging Face.
- Sustituidas en el README dos expresiones absolutas («sin dejar huecos legales» y «sin huecos») por descripciones precisas de lo que cubre cada documento.

### Fixed

- Corregida una errata en la lista de idiomas del README.

## [1.2.0] — 2026-09-02

### Added

- **Playbook:** qué hacer cuando llega un requerimiento de la Inspección de Trabajo.
- **Checklists:** alta de un nuevo empleado y baja y finiquito.
- **Plantillas:** acuerdo de trabajo a distancia con los doce contenidos mínimos de la Ley 10/2021, política de desconexión digital (art. 88 LOPDGDD) y calendario laboral anual (art. 34.6 ET).
- **Guías:** jornada, descansos y pausas; distribución irregular de la jornada y bolsa de horas; contratos a tiempo parcial, registro y horas complementarias; registro retributivo y plan de igualdad.

### Changed

- Cada documento incluye ahora el enlace a su versión en línea, siempre actualizada, en `nucleo360.com/recursos`.
- Las referencias normativas enlazan al **texto consolidado del BOE** en lugar de citarse solo por su nombre.

### Fixed

- Corregida la fecha del plazo general de implantación del canal de denuncias de la Ley 2/2023: es el **13 de junio de 2023**, no el 17. Verificado sobre la disposición transitoria segunda publicada en el BOE.
- Sustituida la expresión «registro inmutable» por «registro con trazabilidad e historial de modificaciones», que describe con precisión el comportamiento del sistema: las correcciones quedan registradas con su motivo y su responsable sin borrar el dato original.

## [1.1.0] — 2026-08-13

### Added

- **Guías:** obligaciones laborales por tamaño de empresa (con tabla-resumen de las 12 obligaciones, sus normas, fechas y sanciones) · cómo digitalizar los RRHH de una pyme en 6 pasos · cómo calcular las vacaciones proporcionales en altas y bajas a mitad de año.

### Changed

- Índice del README ampliado con la nueva sección de guías.
- Terminología unificada: se emplea «registro con trazabilidad e historial de modificaciones» en lugar de «registro inmutable».

## [1.0.0] — 2026-07-13

### Added

- **Playbooks:** implementación del registro horario en 3 semanas · migración desde papel/Excel en 2 semanas · asesoría laboral multicliente · registro horario con turnos · implantación del canal de denuncias (Ley 2/2023).
- **Checklists:** evidencias para Inspección de Trabajo · cumplimiento del registro horario (RD-ley 8/2019) · QA de implementación · cumplimiento laboral integral de una pyme.
- **Plantillas:** brief/RFP para elegir software de RRHH · matriz de decisión con scoring (+ CSV) · política interna de registro horario · comunicación a empleados del nuevo fichaje.
- **Referencia:** glosario de RRHH y registro horario (25 términos) · README con índice del repositorio.

[Unreleased]: https://nucleo360.com
[1.0.0]: https://nucleo360.com
