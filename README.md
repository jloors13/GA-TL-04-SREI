# GA-TL-04 — API REST del SREI

Taller de diseño y documentación con OpenAPI 3 del Proyecto Fin de Curso.
Microservicio elegido: **servicio-eventos**, responsable de los borradores,
propuestas y eventos interculturales.

## Contrato inicial

El archivo [`docs/api/openapi.yaml`](docs/api/openapi.yaml) describe el diseño
del API. La versión `0.1.0` es un avance documental; no representa un servidor
implementado ni una validación realizada en Swagger Editor.

| Método | Ruta | Propósito | Acceso |
| --- | --- | --- | --- |
| GET | `/api/v1/eventos` | Consultar el calendario de eventos aprobados con paginación y filtros por fecha. | Público |
| GET | `/api/v1/eventos/borradores/{id}` | Recuperar un borrador por su identificador. | JWT; propietario o coordinación autorizada |

La URL `http://localhost:8080` es una referencia para desarrollo, no un servicio
disponible. Los datos de ejemplo son ficticios. No se incluyen tokens reales.

## Decisiones de este avance

- Recursos con sustantivos en plural y versión explícita `/api/v1`.
- Consultas mediante GET, sin cuerpo de solicitud.
- Paginación con `pagina` y `limite`; un listado sin resultados devuelve 200
  con `datos: []`, no 404.
- 400 para parámetros inválidos, 404 para recursos inexistentes y 500 para
  errores internos. El 404 del listado corresponde a una ruta no disponible
  en el Gateway, no a la ausencia de eventos.
- En el borrador: 401 para autenticación ausente o inválida y 403 para falta
  de autorización. El JWT debe verificarse; declarar Bearer en OpenAPI no
  implementa esa verificación.
- Todos los errores comparten `codigo`, `mensaje`, `detalles` y `trazaId`.
  Los mensajes de 500 no deben revelar información interna.
- Las fechas usan RFC 3339 con zona horaria. El límite inferior es inclusivo
  y el superior exclusivo. El servidor deberá verificar el orden de fechas.

## Base de diseño

Se parte de la responsabilidad de `servicio-eventos` y de sus consultas
propuestas en el [taller de arquitectura del PFC](https://github.com/jloors13/PFC-SREI-ALM/blob/main/docs/taller/servicios-jordan.tex).
El versionado y la paginación se concretan para este taller. La matriz con los
identificadores de requisitos se completará contrastando sus textos originales.

Referencia técnica: [OpenAPI 3.0.3](https://spec.openapis.org/oas/v3.0.3.html).

## Trabajo restante para la entrega

Comprobación local de este avance: estructura OpenAPI 3.0.3 revisada con
`openapi-spec-validator` 0.9.0; 15 ejemplos de parámetros y respuestas,
calendario vacío y borrador parcial comprobados contra sus esquemas con
`openapi-schema-validator` 0.9.0, sin errores. Esta comprobación no reemplaza
la validación ni la captura requeridas en Swagger Editor.

- [ ] Ampliar el contrato a cinco operaciones como mínimo, incluyendo creación
      y modificación de borradores y las respuestas exigidas para cada caso.
- [ ] Revisar el contrato en Swagger Editor y guardar una captura real con
      fecha y hora del sistema visibles.
- [ ] Crear/exportar la colección Postman y el entorno con URL base y token;
      mantener sus ejemplos iguales a los del contrato.
- [ ] Redactar el documento LaTeX de 1–2 páginas con justificación, trazabilidad,
      aportes reales y declaración de IA, y compilar su PDF.
- [ ] Preparar el PDF de una página para SGA con los datos identificativos y
      la URL completa del repositorio en una sola línea.
- [ ] Publicar los commits y atender la retroalimentación real del docente.

## Uso de inteligencia artificial

Este primer borrador se preparó con asistencia de ChatGPT/Codex para estructurar
el contrato y redactar ejemplos y documentación. Requiere revisión del estudiante.
Esta nota se incorporará y precisará en la declaración del documento LaTeX.
