# GA-TL-04 — SUM — API REST del SREI

Taller de diseño y documentación con OpenAPI 3 del Proyecto Fin de Curso.
Microservicio: **servicio-eventos**, responsable de borradores, propuestas y
eventos interculturales. Este contrato cubre la consulta pública de eventos
aprobados y la preparación privada de borradores; no implementa un servidor.

## Relación con el Proyecto Fin de Curso

El repositorio del PFC SREI es [TA-PFC-E1-Proyecto-Fin-de-Curso](https://github.com/SteffannyLoorSuarez1/TA-PFC-E1-Proyecto-Fin-de-Curso).
Este repositorio individual conserva la preparación del taller GA-TL-04
de Jordan Josue Loor Suárez y el historial de los commits publicados aquí.

Los entregables se preparan para su integración en `docs/api/` y `docs/`
del repositorio del PFC, conforme a la consigna. La integración está
pendiente; esta referencia permite seguir la procedencia del trabajo
entre ambos repositorios.

## Archivos

- [Contrato OpenAPI 3.0.3, versión 0.2.0](docs/api/openapi.yaml).
- [Colección Postman 2.1](docs/api/SREI.postman_collection.json).
- [Entorno Postman](docs/api/SREI.postman_environment.json).
- [Resultado de la validación local](docs/api/validacion-local.json).
- [Captura de Swagger Editor con fecha y hora](docs/api/validacion-swagger.png).
- [Documento técnico de dos páginas](docs/ga-tl-04.pdf) y su
  [fuente LaTeX](docs/ga-tl-04.tex).
- [Carátula SGA de una página](docs/caratula-ga-tl-04.pdf) y su
  [fuente LaTeX](docs/caratula-ga-tl-04.tex).

Los JSON se generaron desde el contrato y luego se importaron, revisaron y
exportaron desde Postman. La exportación conserva las seis peticiones y las
34 respuestas de ejemplo. Los ejemplos son documentales, no respuestas
capturadas de un servidor en ejecución.

## Operaciones documentadas

| Método | Ruta | Propósito | Acceso |
| --- | --- | --- | --- |
| GET | `/api/v1/eventos` | Consultar el calendario paginado y filtrar por fechas. | Público |
| GET | `/api/v1/eventos/{id}` | Consultar el detalle de un evento aprobado. | Público |
| POST | `/api/v1/eventos/borradores` | Crear un borrador sin enviarlo a revisión. | JWT y permiso para proponer eventos |
| GET | `/api/v1/eventos/borradores/{id}` | Recuperar un borrador. | Propietario o coordinación autorizada |
| PUT | `/api/v1/eventos/borradores/{id}` | Reemplazar el contenido editable de un borrador. | Propietario con permiso de edición |
| DELETE | `/api/v1/eventos/borradores/{id}` | Eliminar un borrador no enviado. | Propietario con permiso de eliminación |

Son seis operaciones identificadas por método y ruta. GET y DELETE no llevan
cuerpo; POST y PUT incluyen cuerpos JSON y ejemplos. Las cuatro operaciones
sobre borradores requieren Bearer JWT válido. La autorización debe verificarse
en el servidor en cada solicitud.

## Decisiones de diseño

Los recursos usan sustantivos en plural y la versión aparece en `/api/v1`.
El calendario tiene `pagina` (desde 1) y `limite` (1–100, predeterminado 10).
Se ordena por `fechaInicio` e `id` ascendente. Un listado sin coincidencias
devuelve 200 con `datos: []` y `totalPaginas: 0`.

Las fechas usan RFC 3339 con zona horaria. El filtro `desde` es inclusivo y
`hasta` exclusivo. El servidor debe comparar el orden de las fechas; el formato
OpenAPI por sí solo no comprueba esa regla de negocio.

POST devuelve **201** y `Location` al crear un borrador. Se exige un UUID en
`Idempotency-Key`, conservado durante 24 horas por usuario y ruta. Repetir la
misma clave y contenido devuelve **200** sin crear otro recurso; reutilizarla
con contenido distinto devuelve **409**. Si el recurso asociado fue eliminado,
el reintento devuelve **404**. Después de vencer la clave puede producirse otra
creación. La comprobación de permisos precede a la respuesta guardada y la
reserva de la clave debe ser atómica. Esta es una decisión de diseño del taller.

PUT reemplaza todo el contenido editable: elimina los campos opcionales
omitidos y no crea un borrador inexistente. El título es obligatorio, incluso
en un borrador; el resto del contenido puede completarse durante su preparación.
`id`, `propietarioId`, `estado` y `actualizadoEn` los controla el servidor.
DELETE devuelve **200** con confirmación; repetirlo devuelve 404 y conserva el
estado eliminado. Crear un borrador no publica un evento ni envía una propuesta.

Todas las operaciones contemplan 200, 400, 404 y 500; POST incluye además 201
y 409, y las protegidas incluyen 401 y 403. En el listado, el 404 representa una
ruta no disponible en el Gateway, no un calendario vacío. El Gateway también
debe respetar el formato común de errores:

```json
{
  "codigo": "SOLICITUD_INVALIDA",
  "mensaje": "Revise los parámetros de la solicitud.",
  "detalles": [{"campo": "pagina", "mensaje": "Debe ser un entero mayor o igual que 1."}],
  "trazaId": "73ef918a-4ba2-4403-9d44-e3afc281c001"
}
```

400 indica datos inválidos; 401, autenticación ausente o inválida; 403, falta
de permisos; 404, recurso inexistente según cada operación; y 500, fallo interno
sin revelar información sensible.

## Importar en Postman

1. En **Import**, seleccionar los dos JSON de `docs/api/`: colección y entorno.
2. Seleccionar el entorno **SREI - Desarrollo local**.
3. Ajustar `base_url` a la dirección de un servidor implementado. El valor
   inicial `http://localhost:8080` es solo una referencia de desarrollo.
4. Completar `token` localmente con un JWT válido. Se entrega vacío; no publicar
   tokens reales al exportar el entorno ni guardarlos en Git.
5. Consultar los ejemplos guardados de cada petición. `borradorId=25` y
   `eventoId=101` son variables de colección con datos ficticios.
6. Para una creación nueva, cambiar `Idempotency-Key`; reutilizarla únicamente
   al reintentar la misma solicitud. Las consultas de eventos públicos usan
   **No Auth**.
7. Revisar la colección y exportarla desde Postman como **Collection v2.1**.
   Exportar también el entorno con `token` vacío y reemplazar los JSON del
   repositorio después de comprobar que conservan sus ejemplos.

Los ejemplos 403 requieren un usuario autenticado sin el permiso correspondiente.
Los 500 representan fallos controlados de un futuro servidor o mock; enviar una
petición válida no garantiza producir ese error. Las condiciones de 404 y 409
de creación están descritas en el contrato. No se han ejecutado estas peticiones.

## Trazabilidad preliminar

| Operación | Requisito o historia del PFC | Relación |
| --- | --- | --- |
| GET eventos | SyRS-002 | Calendario de eventos realizados y próximos. |
| GET evento por ID | SyRS-002; StRS-006 | Detalle como apoyo a la consulta del calendario. |
| POST borrador | HU-06; SyRS-012 | Preparación de la información de una propuesta. |
| GET borrador por ID | HU-06; SyRS-012 | Recuperación de la propuesta en preparación. |
| PUT borrador por ID | HU-06; SyRS-012 | Corrección del contenido antes del envío. |
| DELETE borrador por ID | HU-06, como apoyo | Decisión de diseño para descartar una preparación; no se afirma que exista un RF original específico de eliminación. |

La relación con SyRS-012 es **parcial**: el envío de propuestas con sus adjuntos
y la revisión por coordinación no están incluidos en estas seis operaciones.
No se atribuye el requisito SyRS-001 (edición por coordinación de eventos ya
registrados) a la edición privada de borradores.

Fuentes: [requisitos de la entrega 1, versión de referencia](https://github.com/SteffannyLoorSuarez1/TA-PFC-E1-Proyecto-Fin-de-Curso/blob/88526852a3364680c0724476269b2d16beca4d78/docs/secciones/02-requisitos.tex)
y [responsabilidad de servicio-eventos](https://github.com/jloors13/PFC-SREI-ALM/blob/main/docs/taller/servicios-jordan.tex).
Referencias técnicas: [OpenAPI 3.0.3](https://spec.openapis.org/oas/v3.0.3.html)
y [esquemas oficiales de Postman](https://github.com/postmanlabs/schemas/tree/7f18facebafb3a8f8113ac1c90e0b8d2f485ab56/schemas/draft-07/v2.1.0).

## Verificación y entrega

La validación local comprueba estructura OpenAPI, esquemas y formatos de los
ejemplos, coincidencia con Postman, ausencia de token, cobertura de códigos y
rechazo de campos controlados por el servidor en el cuerpo editable. La colección
se comprueba contra el esquema oficial Postman 2.1. Se validaron seis operaciones,
34 respuestas, dos cuerpos y nueve parámetros sin errores. También se comprobaron
el calendario vacío, el borrador parcial y cuerpos con aforo inválido.

- [x] Contrato con al menos cinco operaciones, JWT, paginación y errores comunes.
- [x] Colección y entorno JSON preparados y comprobados localmente.
- [x] Carátula SGA de una página preparada con URL completa en una línea.
- [x] Contrato 0.2.0 cargado en Swagger Editor 5.11.3 y revisado sin errores visibles.
- [x] Captura real de Swagger Editor revisada, con fecha y hora del sistema
      visibles, guardada en `docs/api/validacion-swagger.png`.
- [x] Revisión, importación y exportación de los JSON desde Postman; seis
      peticiones y 34 respuestas conservadas, entorno con token vacío.
- [x] Documento LaTeX de dos páginas con justificación, tabla de requisitos,
      tabla de aportes y declaración de IA; PDF compilado y revisado en `docs/`.
- [ ] Revisión del estudiante y commits de autoría individual del avance.
- [ ] Publicación de los archivos, entrega del PDF en SGA y respuesta a la
      retroalimentación real del docente cuando exista.

## Uso de inteligencia artificial

Se utilizó ChatGPT (GPT 6.1 Astra) como apoyo para estructurar el contrato,
sus ejemplos y la documentación, revisar la redacción, corregir formatos y
verificar la coherencia entre el contrato, Postman y el documento técnico.
La revisión académica y la comprensión del diseño corresponden al estudiante.
No se presentan peticiones ejecutadas, aprobaciones del docente ni aportes de
otras personas que no se hayan verificado. La declaración también consta en el
documento técnico LaTeX de la entrega.
