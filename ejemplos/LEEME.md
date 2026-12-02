# Caso de ejemplo (ficticio)

Equipo de voluntariado del comedor comunitario "Las Palmas". Seis integrantes, cinco respondieron el test sociométrico; la sexta persona estaba ausente el día de la aplicación. Personas, nombres y respuestas son inventados.

Las carpetas siguen el orden del trabajo, del papel al informe.

| Carpeta | Qué contiene | Para qué sirve |
|---|---|---|
| `1_instrumentos_llenados` | Cinco tests sociométricos respondidos (Word), uno por persona | Ver cómo luce el instrumento aplicado, con nombres y el código que anota quien aplica |
| `2_codificacion` | Tabla de correspondencia entre nombres y códigos | Mostrar el paso de anonimizar. En un trabajo real este archivo es confidencial, se guarda aparte y no se sube a la página |
| `3_captura` | Plantilla de Excel llenada con códigos | Es lo que se abre en la página con "Abrir plantilla o proyecto" |
| `4_concentrados` | Tablas concentradas (Excel) y el proyecto guardado (.json) | Matriz general, una matriz por criterio, índices por persona, distribución por aros, relaciones (mutualidades, rechazos mutuos, incongruencias, triángulos) e indicadores del grupo |
| `5_tablas_y_figuras` | Tablas y sociogramas en PNG, formato APA | Las imágenes que se pegan en la plantilla de informe |

## Lo que muestra el caso

- P1 y P2 son las personas más elegidas (popular).
- P1, P3 y P5 forman un triángulo de elecciones recíprocas.
- P4 elige a otras personas pero nadie lo elige (olvidado) y concentra los rechazos (rechazado).
- P4 elige a P1, P2 y P3, que lo rechazan (tres incongruencias).
- P3 y P4, y P4 y P5, se rechazan mutuamente.
- P6 no respondió, pero recibe elecciones. Por eso no se le asigna tipología de aislado o solitario.
- Elena dejó en blanco la pregunta de conflictos. Una pregunta sin respuesta no es un error; cuenta como que respondió el test.

Todas las tablas y figuras se analizan con "Todos los criterios", salvo la Figura 5, que muestra solo el criterio Alianzas.

Para reproducirlo, en la página usa "Cargar ejemplo" o abre `3_captura/Captura_sociometrica_llenada.xlsx`.
