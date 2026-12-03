# Caso de ejemplo (ficticio)

Equipo de voluntariado del comedor comunitario "Las Palmas". Seis integrantes, cinco respondieron el test sociométrico; la sexta persona estaba ausente el día de la aplicación. Antes del test se observó al grupo en una dinámica breve con las seis personas presentes. Además se entrevistó a las cinco personas que respondieron el test y a dos personas que coordinan o supervisan desde fuera del equipo, siete entrevistas en total. Personas, nombres y respuestas son inventados.

El test sociométrico se captura en la plantilla de Excel y se analiza en la página Sociograma APA. La entrevista semiestructurada se analiza en QualCoder. Los dos análisis se juntan en la triangulación.

Las carpetas siguen el orden del trabajo, del papel al informe.

| Carpeta | Qué contiene | Para qué sirve |
|---|---|---|
| `1_tests_sociometricos_llenados` | Cinco tests sociométricos respondidos (Word), uno por persona | Ver cómo luce el instrumento aplicado, con nombres y el identificador que anota quien aplica |
| `2_identificadores` | Tabla de correspondencia entre nombres e identificadores | Mostrar el paso de anonimizar. En un trabajo real este archivo es confidencial, se guarda aparte y no se sube a la página |
| `3_captura` | Plantilla de Excel llenada con identificadores | Es lo que se abre en la página con "Abrir plantilla o proyecto" |
| `4_concentrados` | Tablas concentradas (Excel) y el proyecto guardado (.json) | Matriz general, una matriz por criterio, índices por persona, distribución por aros, relaciones (mutualidades, rechazos mutuos, incongruencias, triángulos) e indicadores del grupo |
| `5_tablas_y_figuras` | Tablas y sociogramas en PNG, formato APA | Las imágenes que se pegan en la plantilla de informe |
| `6_entrevistas_semiestructuradas` | Guía de entrevista, siete transcripciones (Word y texto), libro de códigos (Excel y .qdc) y ejemplo de triangulación | Material para practicar en QualCoder: importar con Seudonimización, codificar con las mismas categorías del test (sus seis criterios) y contrastar con el sociograma |
| `7_observacion` | Guion de observación llenado de la dinámica "La torre de periódico" (Word) | Ver cómo se registra una observación por momentos y categorías, con su registro cronológico y su vaciado. La plantilla en blanco está en `plantillas/Plantilla_guion_de_observacion.docx` |
| `8_ejercicio_triangulacion` | Proyecto de QualCoder ya codificado (.zip), instrucciones con rúbrica y Tablas 5 y 6 en blanco (Word) | Ejercicio de triangulación y redacción del informe. La presentación está en `guia/Ejercicio_triangulacion_e_informe.pptx` y la clave para el docente en `guia/docente` |

## Lo que muestra el caso

- P1 y P2 son las personas más elegidas (popular).
- P1, P3 y P5 forman un triángulo de elecciones recíprocas.
- P4 elige a otras personas pero nadie lo elige (olvidado) y concentra los rechazos (rechazado).
- P4 elige a P1, P2 y P3, que lo rechazan (tres incongruencias).
- P3 y P4, y P4 y P5, se rechazan mutuamente.
- P6 no respondió, pero recibe elecciones. Por eso no se le asigna tipología de aislado o solitario.
- Elena dejó en blanco la pregunta de conflictos. Una pregunta sin respuesta no es un error; cuenta como que respondió el test.

Todas las tablas y figuras se analizan con "Todos los criterios", salvo la Figura 5, que muestra solo el criterio Alianzas.

| Entrevista | Persona | En el test |
|---|---|---|
| E1 | Coordinadora general del comedor | No participa |
| E2 | Coordinador del turno de la tarde | P2 |
| E3 | Responsable del voluntariado de la parroquia | No participa |
| E4 | Voluntaria de cocina | P1 |
| E5 | Voluntaria de cocina | P3 |
| E6 | Voluntario del almacén | P4 |
| E7 | Voluntaria de atención al público | P5 |

P6 no respondió el test y tampoco se le entrevistó, de modo que su versión falta en esos dos instrumentos. La observación sí lo incluye. Llegó tarde porque venía de cargar la camioneta, trabajó junto a P2 y salió antes del cierre.

En la observación se ven el subgrupo P1, P3 y P5, el papel de enlace de P2, la propuesta de P4 que nadie retoma y un comentario sarcástico de P3 hacia P4. La triangulación de ejemplo ya incluye la columna de observación.

En las entrevistas, la coordinación y las integrantes de cocina y atención confirman el subgrupo P1, P3 y P5 y reconocen a P1 y P2 como referentes. P4 (E6) describe desde su lado el aislamiento del almacén y cuenta que propuso trabajar con P3, que lo rechaza. P3 (E5) explica su rechazo a P6 por la información que no llega a cocina. La triangulación ordena esas coincidencias y diferencias.

Las transcripciones traen nombres a propósito, para practicar la Seudonimización de QualCoder con la tabla de correspondencia (Ana P1, Beto P2, Carla P3, Diego P4, Elena P5, Fernando P6). El libro de códigos en .qdc no se probó en QualCoder; si no se importa, crea los códigos a mano a partir del Excel.

Para reproducir el sociograma, abre en la página `3_captura/Captura_sociometrica_llenada.xlsx` o `4_concentrados/proyecto_ejemplo.json` con "Abrir plantilla o proyecto". El proyecto .json conserva además el acomodo de los nodos y los ajustes de las figuras.
