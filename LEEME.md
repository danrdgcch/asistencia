# Pase de lista — Versión 4 (19 dic 2026)

## Qué cambia respecto a la v3
- **Una pestaña por grupo** (se llama igual que el grupo, por ejemplo `1101`), al estilo de tu lista de Excel:

  | A Cuenta | B Nombre | C % | D Asistencias | E Clases | F Faltas | G Cumple 80% | H Faltas que aguanta | I, J, K… una columna por fecha |
  |---|---|---|---|---|---|---|---|---|

  - En cada fecha: **1 = asistió, 0 = faltó**, vacío = no cuenta.
  - Al abrir el pase de lista, el script crea la columna de hoy y pone **0 a todos**; cada alumno que se registra (o que marcas a mano) pasa a **1**.
  - Las columnas C a H son **fórmulas de la hoja** (como tu `SUMIF(...;1)/COUNTA(...)`): el % se recalcula solo al momento. Ya no hay actualización cada hora ni botón de "Actualizar resumen".
  - Puedes corregir a mano: cambia un 0 por 1 (o al revés) y el % se ajusta solo.
  - Si quieres, puedes escribir tú las fechas por adelantado en la fila 1 (desde la columna I); el script usa la columna que tenga la fecha de hoy, o la primera con encabezado vacío.
  - Un alumno que agregas a medio semestre aparece con sus fechas pasadas vacías, así que no le cuentan como faltas.
- **Se quitan** la hoja Resumen (ya no se actualiza; puedes borrarla), el disparador de cada hora y los botones de activar/desactivar.
- Nuevo botón: **Pase de lista → Crear / actualizar pestañas de grupos**. Crea las pestañas que falten y agrega a las existentes los alumnos nuevos que pegues en *Alumnos*. No borra nada.
- index.html **no cambia** (misma URL de la web app).

## Qué pasa con lo que ya capturaste
- *Control*, *Alumnos*, *Sesiones* y *Asistencia* **se quedan igual** y se siguen usando. *Asistencia* queda como bitácora (hora, celular, avisos de "REVISAR").
- La **primera vez** que usas "Crear / actualizar pestañas de grupos", cada pestaña nueva se llena con tu historial: cada fecha con sesión o con algún registro de ese grupo es una columna, con 1 a quien se registró y 0 a quien no. Así no pierdes nada de lo de la v3.
- Ese botón también borra el disparador de cada hora de la v3.
- Después de eso, la pestaña del grupo es la que manda: si cambias algo a mano ahí, el script no lo sobrescribe.
- Si abriste una sesión de prueba, borra esa columna de la pestaña del grupo.

## Ligar el % al archivo de calificaciones de cada grupo
Los dos archivos tienen que ser Hojas de cálculo de Google. En el archivo de calificaciones, si la cuenta del alumno está en A2 y el grupo es 1101:

    =SIERROR(BUSCARV(TEXTO(A2;"0"); IMPORTRANGE("URL_DEL_ARCHIVO_DE_ASISTENCIA"; "'1101'!A:H"); 3; FALSO); "")

- Cambia `1101` por el grupo de ese archivo. Deja las comillas simples alrededor del nombre ('1101').
- El 3 trae el **%**. Otros números: 4 Asistencias · 5 Clases · 6 Faltas · 7 Cumple 80% · 8 Faltas que aguanta.
- Esto **reemplaza** la fórmula de la v3 que apuntaba a `Resumen!B:I`: cámbiala en cada archivo de calificaciones.
- La primera vez aparece #REF! con el botón **Permitir acceso**: dale clic una vez por archivo.
- Ponle formato de porcentaje a esa celda (Formato → Número → Porcentaje).
- Si tu hoja usa coma como separador, cambia los ";" por ",".

## Instalar la v4
1. Abre el Sheet "Pase de lista" → Extensiones → Apps Script.
2. Reemplaza todo el código por el de **Codigo.gs** de esta versión y guarda.
3. Implementar → Administrar implementaciones → lápiz → Versión: **Nueva versión** → Implementar. Así la URL no cambia y no hay que tocar index.html.
4. Recarga el Sheet y usa **Pase de lista → Crear / actualizar pestañas de grupos**. Revisa que cada grupo tenga su pestaña con su historial.
5. Si quieres, borra la hoja *Resumen* (ya no se usa).
6. Cambia la fórmula en tus archivos de calificaciones (ver arriba).

## Web app
https://script.google.com/macros/s/AKfycbxKA4Bksg6GbWgL9K7Jb0vMrQdFbwvdC36A_HVQiVOz9KEFk9YnUiI-aenZJty-gbf5Ww/exec
