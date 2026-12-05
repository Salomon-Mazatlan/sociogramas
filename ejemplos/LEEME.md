# Caso de ejemplo (ficticio)

Equipo de voluntariado del comedor comunitario "Las Palmas", con cinco integrantes. Las cinco personas respondieron el test sociométrico, participaron en una dinámica observada antes del test y fueron entrevistadas después. En todos los instrumentos se identifican igual, de P1 a P5. Personas, nombres y respuestas son inventados.

El test sociométrico se captura en la plantilla de Excel y se analiza en la página Sociograma APA. La entrevista semiestructurada se analiza en QualCoder. Los dos análisis, junto con la observación, se juntan en la triangulación.

Las carpetas siguen el orden del trabajo, del papel al informe.

| Carpeta | Qué contiene | Para qué sirve |
|---|---|---|
| `1_tests_sociometricos_llenados` | Cinco tests sociométricos respondidos (Word), uno por persona | Ver cómo luce el instrumento aplicado, con nombres y el identificador que anota quien aplica |
| `2_identificadores` | Tabla de correspondencia entre nombres e identificadores | Mostrar el paso de anonimizar. En un trabajo real este archivo es confidencial, se guarda aparte y no se sube a la página |
| `3_captura` | Plantilla de Excel llenada con identificadores | Es lo que se abre en la página con "Abrir plantilla o proyecto" |
| `4_concentrados` | Tablas concentradas (Excel) y el proyecto guardado (.json) | Matriz general, una matriz por criterio, índices por persona, distribución por aros, relaciones (mutualidades, rechazos mutuos, incongruencias, triángulos) e indicadores del grupo |
| `5_tablas_y_figuras` | Tablas y sociogramas en PNG, formato APA | Las imágenes que se pegan en la plantilla de informe (Tablas 3 a 5 y Figuras 1 a 5) |
| `6_entrevistas_semiestructuradas` | Guía de entrevista, cinco transcripciones (Word y texto), libro de códigos (Excel y .qdc) y ejemplo de triangulación | Material para practicar en QualCoder: importar con Seudonimización, codificar con las mismas categorías del test (sus seis criterios) y contrastar con el sociograma |
| `7_observacion` | Guion de observación llenado de la dinámica "La torre de periódico" (Word) | Ver cómo se registra una observación por momentos y categorías, con su registro cronológico y su vaciado. La plantilla en blanco está en `plantillas/Plantilla_guion_de_observacion.docx` |
| `8_ejercicio_triangulacion` | Proyecto de QualCoder ya codificado (.zip), instrucciones con rúbrica y Tablas 6, 7 y 8 en blanco (Word) | Ejercicio de triangulación y redacción del informe. La presentación está en `guia/Ejercicio_triangulacion_e_informe.pptx` y la clave para el docente, con el modelo de redacción, en `guia/docente` |

## Lo que muestra el caso

- P1 y P2 son las personas más elegidas (popular); las cuatro restantes los eligen.
- P1, P3 y P5 forman el único triángulo de elecciones recíprocas; P1 y P2 también se eligen mutuamente.
- P4 elige a otras personas pero nadie lo elige (olvidado) y recibe los cuatro rechazos posibles (rechazado).
- P4 elige a P1, P2 y P3, que lo rechazan (tres incongruencias).
- P3 y P4, y P4 y P5, se rechazan mutuamente.
- P5 dejó en blanco la pregunta de conflictos. Una pregunta sin respuesta no es un error; cuenta como que respondió el test.

Todas las tablas y figuras se analizan con "Todos los criterios", salvo la Figura 5, que muestra solo el criterio Alianzas.

En la observación se ven el subgrupo P1, P3 y P5, el papel de enlace de P2, la propuesta de P4 que nadie retoma hasta que P2 la repite y un comentario sarcástico de P3 hacia P4.

En las entrevistas, las integrantes de cocina y atención confirman el subgrupo y reconocen a P1 y P2 como referentes. P4 describe desde su lado el aislamiento del almacén y cuenta que propuso trabajar con P3, que lo rechaza. La triangulación de ejemplo ordena esas coincidencias y diferencias por criterio del test.

Las transcripciones traen nombres a propósito, para practicar la Seudonimización de QualCoder con la tabla de correspondencia (Ana P1, Beto P2, Carla P3, Diego P4, Elena P5). El libro de códigos en .qdc no se probó en QualCoder; si no se importa, crea los códigos a mano a partir del Excel.

Para reproducir el sociograma, abre en la página `3_captura/Captura_sociometrica_llenada.xlsx` o `4_concentrados/proyecto_ejemplo.json` con "Abrir plantilla o proyecto".
