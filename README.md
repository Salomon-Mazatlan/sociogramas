# Sociograma APA

Página web para elaborar matrices sociométricas y sociogramas en formato APA (7.ª ed.) a partir de un test sociométrico. Pensada para estudiantes de cursos de trabajo con grupos y dinámica de grupos.

Todo funciona en el navegador, sin conexión a internet y sin librerías externas: la página lee y escribe archivos de Excel por sí misma. Los datos no se envían a ningún servidor.

## Qué hace

- Captura las respuestas del test como en el cuestionario en papel (quién elige, 1.ª, 2.ª y 3.ª elección) o desde una plantilla de Excel.
- Admite varios criterios a la vez, positivos (elecciones) y negativos (rechazos), y permite analizarlos por separado o juntos.
- Pondera cada elección por su orden de preferencia o le asigna valor 1.
- Genera, listas para pegar en Word,
  - la matriz sociométrica con totales (filas, quien elige; columnas, la persona elegida),
  - el sociograma de elecciones positivas y negativas,
  - el sociograma de mutualidades por aros,
  - el sociograma de rechazos por aros,
  - el sociograma de incongruencias (una persona elige y la otra rechaza),
  - la tabla de índices por participante con tipologías (popular, aislado, solitario, olvidado, rechazado).
- Escribe una nota APA automática para cada figura y un borrador del análisis descriptivo, que el estudiante completa con su interpretación.
- Descarga cada figura en PNG o SVG y todas las tablas en Excel.
- Importa matrices hechas en Excel, CSV o la tabla Código-Documento de ATLAS.ti y QualCoder.
- Guarda y abre proyectos en formato `.json`.

## Estructura

```
index.html                                  La aplicación (un solo archivo)
plantillas/Plantilla_captura_sociometrica.xlsx   Plantilla de captura vacía
plantillas/Plantilla_captura_sociometrica_GoogleSheets.xlsx   Plantilla de captura para usar en Google Sheets
plantillas/Ejemplo_captura_sociometrica.xlsx     La misma plantilla con datos ficticios
plantillas/Plantilla_informe_sociometrico.docx   Estructura del informe y test modelo
plantillas/Plantilla_guion_de_observacion.docx   Guion de observación paso a paso (en blanco)
guia/Guia_de_uso_Sociograma_APA.pptx       Presentación con la guía de uso (Excel o QualCoder)
guia/Ejercicio_triangulacion_e_informe.pptx   Presentación del ejercicio de triangulación
guia/docente/                             Clave del ejercicio para el docente
ejemplos/                                   Caso ficticio completo: tests, captura, figuras y entrevistas para QualCoder (ver ejemplos/LEEME.md)
.nojekyll                                   Indica a GitHub Pages que publique los archivos tal cual
```

## Publicar en GitHub Pages

1. Crea un repositorio público, por ejemplo `sociograma-apa`.
2. Sube todos los archivos de esta carpeta a la rama `main`, conservando las subcarpetas.
3. En el repositorio entra a **Settings > Pages**.
4. En **Build and deployment** elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
5. En uno o dos minutos la página queda en `https://TU-USUARIO.github.io/sociograma-apa/`.

Desde la terminal sería así.

```bash
git init
git add .
git commit -m "Primera versión de Sociograma APA"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/sociograma-apa.git
git push -u origin main
```

## Uso para estudiantes

1. Aplica el test (el modelo está en el Anexo A de la plantilla de informe).
2. Sustituye los nombres por identificadores (P1, P2...) y guarda la correspondencia en otro lugar.
3. Captura las respuestas en la pestaña **Datos** o llena la plantilla de Excel y ábrela con **Abrir plantilla o proyecto**.
4. Elige el criterio en **Qué se analiza**.
5. Revisa cada pestaña, ajusta número, título y nota, y descarga el PNG.
6. Pega las imágenes en la plantilla de informe y redacta análisis e interpretación.
7. Analiza la entrevista semiestructurada en QualCoder y contrasta sus hallazgos con el sociograma en la tabla de triangulación.

La plantilla de Excel y esta página son para el test sociométrico; la entrevista semiestructurada se trabaja en QualCoder.

## Base teórica

- Rojas Arredondo, J. y Vivas i Elias, P. (2009). Procesos de grupos. En P. Vivas i Elias, J. Rojas Arredondo y M. E. Torras Virgili, *Dinámica de grupos*. Fundació per a la Universitat Oberta de Catalunya.
- Bezanilla, J. M. (2011). *Sociometría. Un método de investigación psicosocial*. PEI Editorial.
- Bastin, G. (1965). *Los tests sociométricos*. Kapelusz.

## Créditos

Desarrollo, Lorenzo Salomón Cárdenas. Inspirado en trabajos de campo de estudiantes de licenciatura sobre caracterización de grupos.
