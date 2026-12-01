# Evaluación formativa y accesibilidad

## Mis gastos — revisión del prototipo móvil

**Fecha:** 1 de diciembre de 2026  
**Prototipo revisado:** rama `feature/expense-management`, app Flutter para iOS y Android  
**Método:** walkthrough cognitivo y revisión experta de accesibilidad basada en WCAG 2.2  
**Alcance:** inspección de la interfaz y del flujo implementado; no se modificó código de la app.

> **Alcance de la evidencia:** esta es una evaluación formativa de escritorio basada en la inspección del prototipo y sus controles implementados. No participaron usuarios de prueba y no se ejecutó el prototipo en un dispositivo, con VoiceOver/TalkBack, teclado externo ni herramientas de contraste. Los resultados son hallazgos de inspección y riesgos por verificar; no equivalen a una certificación WCAG ni a resultados de laboratorio.

## 1. Protocolo de evaluación formativa

### Objetivo

Identificar dificultades tempranas de comprensión, descubribilidad, prevención de errores y recuperación en las tareas esenciales de registro de gastos y control de presupuesto. Se utilizó un **walkthrough cognitivo**: para cada paso se evaluó si una persona que usa la app por primera vez podría:

1. Entender qué intenta lograr en ese momento.
2. Descubrir la acción correcta sin ayuda.
3. Relacionar la etiqueta/ícono con el resultado esperado.
4. Reconocer que la acción tuvo éxito y saber cómo continuar o corregirla.

### Perfil y condiciones asumidas

- Persona adulta que quiere controlar gastos personales y no conoce previamente la app.
- Inicio sin cuenta; se usa el modo local del MVP.
- Comprensión básica de aplicaciones móviles y montos en pesos mexicanos.
- Se consideran los estados sin gastos, con gastos, y con un presupuesto configurado.
- La cámara y las notificaciones dependen de permisos del sistema; la sincronización de nube no forma parte del recorrido principal.

### Tareas y recorrido

1. **Registrar un gasto:** abrir “Añadir gasto”, ingresar “Supermercado” y `$450`, elegir “Comida”, guardar y localizar el nuevo movimiento.
2. **Añadir un ticket:** desde el formulario, iniciar la captura, conceder permiso a la cámara y asociar la foto al gasto.
3. **Configurar límites:** establecer un presupuesto semanal general y otro para una categoría; comprobar el avance mostrado.
4. **Encontrar un gasto anterior:** buscarlo por descripción y limitar el historial al mes actual.
5. **Corregir o eliminar un gasto:** abrir la edición, ajustar un campo, guardar y luego localizar la acción de eliminación.
6. **Entender un gráfico y una alerta:** determinar qué categoría representa cada segmento y qué significa una notificación de presupuesto.

### Registro y escala

Se inspeccionaron las pantallas, formularios, etiquetas, controles y callbacks presentes en el prototipo. Se registraron fricciones de interacción y aspectos que requieren comprobación en dispositivo. Severidad:

- **Alta:** puede causar pérdida de datos, impedir completar una tarea principal o excluir a una persona que usa tecnología de asistencia.
- **Media:** genera confusión, información difícil de interpretar o un riesgo de accesibilidad significativo con una alternativa parcial.
- **Baja:** fricción menor o mejora de claridad sin bloquear la tarea.

## 2. Resultados del walkthrough cognitivo

| ID / severidad | Hallazgo observado | Efecto posible | Mejora sugerida |
|---|---|---|---|
| **F1 · Alta** | El historial ofrece “Eliminar” desde el menú del movimiento. En el recorrido inspeccionado, la acción llama al borrado sin una confirmación previa. | Un toque accidental puede eliminar un gasto y su asociación con el ticket; el usuario puede no anticipar que la acción es irreversible. | Añadir diálogo de confirmación que identifique el gasto, explique el efecto y ofrezca “Cancelar” como acción segura. Evaluar además una opción breve de deshacer. |
| **F2 · Alta** | El aviso del 80% se recalcula al guardar un gasto o presupuesto, pero no al eliminar un gasto. | Puede quedar programada una notificación que ya no refleja el total actual, debilitando la confianza en el presupuesto. | Recalcular y programar/cancelar la alerta después de crear, editar **y eliminar** un gasto o presupuesto. Mostrar el porcentaje y la categoría que activó el aviso. |
| **F3 · Media** | El formulario permite capturar un ticket y marca el movimiento con “Ticket adjunto”. En la lista inspeccionada no se descubre una acción para volver a abrir el comprobante existente. | La persona puede pensar que la foto se perdió o volver a capturarla para comprobar su contenido. | Añadir “Ver ticket” desde el movimiento y desde la edición; etiquetar la acción, ofrecer zoom y un mensaje claro cuando no se pueda descifrar el archivo. |
| **F4 · Media** | El gráfico circular tiene leyenda visible, pero los segmentos no muestran valores directamente. La relación entre segmento, categoría y total requiere leer el gráfico y la leyenda en paralelo. | La comparación de gastos es lenta y más difícil para personas con baja visión o dificultades de percepción del color. | Mostrar importe y porcentaje junto a cada categoría; incluir un resumen textual ordenado (por ejemplo, “Comida: $450, 35%”) y una alternativa accesible al gráfico. |
| **F5 · Media** | La sección de historial combina selector de periodo y búsqueda. La búsqueda se reconoce por el texto de sugerencia “Buscar gasto”; no tiene un título persistente visible al escribir. | Al desaparecer la sugerencia puede perderse el contexto, especialmente con lector de pantalla o zoom. | Asignar etiqueta persistente (“Buscar por descripción”), conservarla al introducir texto e indicar con claridad cuántos resultados coinciden. |
| **F6 · Media** | Las acciones de edición y borrado están dentro de un menú emergente; editar también está disponible al tocar el movimiento. La segunda ruta no es evidente visualmente. | Una persona puede no descubrir cómo editar o interpretar que toda la fila solo abre detalles. | Hacer explícitas las acciones con etiquetas accesibles y consistentes; conservar menú como alternativa. Probar la ruta con lector de pantalla y navegación por foco. |
| **F7 · Baja** | El formulario de gasto agrupa varios campos y acciones en una hoja desplazable. La fecha es un botón separado y el ticket depende de permiso de cámara. | En pantallas pequeñas o con aumento de texto puede ser necesario desplazarse mucho y perder de vista el contexto de la tarea. | Mantener encabezado y contexto del formulario, asegurar desplazamiento con teclado abierto y ampliar texto, y comunicar el estado de fecha y ticket cerca de sus acciones. |

### Resumen del recorrido

- **Registro básico:** los controles tienen etiquetas visibles para descripción, importe, categoría y notas; el botón principal “Añadir gasto” da una entrada identificable al flujo.
- **Presupuesto:** se puede definir un límite general o por categoría, pero interpretar el avance exige comprender la relación “gastado/límite” y la barra.
- **Historial:** búsqueda y filtro mensual ayudan a encontrar registros; la etiqueta basada en sugerencia es menos robusta que una etiqueta persistente.
- **Acciones destructivas:** el borrado directo es el principal riesgo de error en el flujo revisado.
- **Tickets:** la captura tiene un flujo identificable, pero la recuperación del comprobante ya guardado no es descubrible en la lista inspeccionada.

## 3. Propuesta priorizada de mejora

1. **Evitar pérdidas accidentales:** confirmar el borrado con nombre e importe del gasto; permitir cancelar sin modificar datos.
2. **Mantener consistentes las alertas:** recalcular el umbral después de todas las operaciones CRUD de gastos y presupuestos; permitir abrir el presupuesto relacionado desde el aviso.
3. **Cerrar el ciclo del comprobante:** hacer que el indicador “Ticket adjunto” abra la foto cifrada descifrada solo para mostrarla; ofrecer zoom, cerrar y estados de error.
4. **Dar una alternativa textual a los gráficos:** presentar nombre, cantidad, porcentaje y orden de las categorías en texto; exponer nombre/valor de cada elemento al árbol semántico del sistema.
5. **Aclarar navegación y estado:** usar una etiqueta persistente para la búsqueda; anunciar los resultados y los guardados/fallos de forma comprensible y comprobable con lector de pantalla.
6. **Repetir la evaluación:** después de implementar cambios, repetir las mismas tareas con 5–7 participantes representativos, registrar éxito, tiempo, errores y comentarios. Incluir pruebas con VoiceOver, TalkBack, texto ampliado y uso a una mano.

## 4. Evaluación de accesibilidad basada en WCAG

W3C aclara que WCAG aplica a experiencias móviles; su documento **WCAG2Mobile** es guía informativa para aplicar WCAG a aplicaciones, no una norma móvil separada. Esta revisión es una inspección preliminar del código/interfaz, no una prueba formal de conformidad.

### Elementos revisados y mejoras

| Criterio WCAG 2.2 | Observación preliminar | Mejora o prueba recomendada |
|---|---|---|
| **1.1.1 Contenido no textual (A)** | El gráfico circular no declara explícitamente en la interfaz inspeccionada una alternativa equivalente accesible para sus segmentos. Una foto de ticket tampoco debe asumirse comprensible solo por estar adjunta. | Añadir resumen textual del gráfico y nombres/valores semánticos por categoría. Dar a la imagen una descripción asociada al gasto; no afirmar que contiene OCR si no existe. Probar VoiceOver y TalkBack. |
| **1.3.1 Información y relaciones (A)** | La leyenda da nombres y valores visuales, pero la relación semántica entre segmento y etiqueta podría no anunciarse como dato estructurado. | Exponer una lista/tabla accesible de categorías y montos; comprobar orden de lectura, agrupación y etiquetas de cada barra de progreso. |
| **1.4.3 Contraste mínimo (AA)** | Cálculo sobre colores definidos en el tema: `#16251f` sobre blanco ≈ **15.93:1**; verde `#14804a` sobre blanco ≈ **4.98:1**; `white70` sobre `#16251f` ≈ **8.46:1**. Son combinaciones que superan 4.5:1 para texto normal. Aun así, deben comprobarse los estilos finales de errores, placeholders y estados deshabilitados. | Auditar combinaciones reales de texto/ fondo, incluidos el formulario, errores, menús y modo de alto contraste; no basarse solo en el color semilla del tema. |
| **1.4.11 Contraste no textual (AA)** | En la paleta del gráfico, los colores de Comida (`#f97316`, ≈ **2.80:1** sobre blanco) y Salud (`#14b8a6`, ≈ **2.49:1**) quedan por debajo de 3:1 frente al fondo. En los demás segmentos también debe revisarse su contraste con segmentos adyacentes. | Ajustar tonos de los segmentos relevantes para alcanzar 3:1 con superficies adyacentes o distinguirlos con patrones/contornos y etiquetas. No depender únicamente del color para transmitir categoría o estado. |
| **1.4.10 Reflow (AA)** | La interfaz utiliza filas y una gráfica de altura fija; no se comprobó su adaptación a texto ampliado, zoom ni orientación en dispositivos pequeños. | Probar tamaños de texto grandes y orientación vertical/horizontal; asegurar que leyenda, importes, filtros y botones no se recorten ni requieran desplazamiento horizontal. |
| **1.4.4 Cambiar tamaño del texto (AA)** | Algunas cifras de la leyenda usan `fontSize: 11`; los títulos de movimientos se limitan a una línea y elipsis. No se verificó Dynamic Type/escala del sistema. | Permitir que el texto respete el escalado del sistema; ofrecer acceso al nombre completo y validar legibilidad sin pérdida de controles con texto ampliado. |
| **2.1.1 Teclado (A) / 2.4.7 Foco visible (AA)** | No se ejecutó recorrido con teclado externo. No se puede confirmar solo por inspección que el orden y el foco sean claros en todos los diálogos y formularios. | Recorrer todas las tareas con teclado externo/interruptor; garantizar orden lógico, foco visible y que cada acción táctil tenga una alternativa accionable mediante tecnología asistiva. |
| **2.5.8 Tamaño mínimo del objetivo (AA)** | Los objetivos de controles deben comprobarse con las excepciones del criterio; la inspección de código no mide el objetivo táctil efectivo en dispositivos. | Medir botones, iconos, opciones del menú y controles de fecha en pantalla real; dar espacio suficiente y apuntar a áreas táctiles nativas cómodas. |
| **3.3.1 Identificación de errores (A) / 3.3.2 Etiquetas (A)** | Descripción e importe tienen etiquetas y validación. El control de búsqueda se basa en `hintText`, que puede dejar de identificarlo cuando contiene texto. | Mantener una etiqueta persistente; asociar y anunciar el error al campo correspondiente y explicar cómo corregirlo, no solo cambiar el color. |
| **4.1.2 Nombre, función y valor (A)** | Los botones y menús deben anunciar acciones comprensibles; el gráfico y la barra de progreso requieren comprobar nombres y valores en el árbol semántico nativo. | Inspeccionar semantics con VoiceOver/TalkBack; nombrar iconos, porcentajes y acciones; anunciar cambios del presupuesto y mensajes de error/guardado. |

### Criterios WCAG aplicables de forma orientativa a móvil

- **Perceptible:** contraste, ampliación de texto, alternativa textual para gráficas e imágenes y uso que no dependa solo del color.
- **Operable:** áreas táctiles suficientes, foco visible y tareas posibles con teclado, VoiceOver/TalkBack u otros métodos de entrada.
- **Comprensible:** etiquetas persistentes, errores accionables y confirmación de acciones destructivas.
- **Robusto:** nombre, rol y valor expuestos correctamente por la semántica de Flutter a las tecnologías de asistencia del sistema operativo.

## 5. Plan de validación posterior

1. Repetir las seis tareas del protocolo con personas que no hayan visto antes la app.
2. Ejecutar el mismo recorrido con VoiceOver en iOS y TalkBack en Android; verificar nombre, rol, valor y orden de lectura.
3. Probar texto ampliado, alto contraste, orientación horizontal, uso con una mano y pantallas pequeñas.
4. Medir tamaños táctiles y contraste de texto/elementos gráficos en el dispositivo y con estados reales.
5. Registrar cada fallo con evidencia, severidad, pasos de reproducción y resultado esperado; volver a probar tras cada mejora.

## Referencias

- [W3C — WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [W3C — Guidance on Applying WCAG 2.2 to Mobile Applications (WCAG2Mobile)](https://www.w3.org/TR/wcag2mobile-22/)
- [W3C WAI — Mobile Accessibility](https://www.w3.org/WAI/standards-guidelines/mobile/)

