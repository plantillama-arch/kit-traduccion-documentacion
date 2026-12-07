# Traduce una guía de documentación al español

Usa una incidencia por documento para que quien traduce y quien revisa trabajen sobre la misma versión. La plantilla, la lista de revisión y el ejemplo son gratuitos. Puedes copiarlos y adaptarlos a tus proyectos.

**[Ver la plantilla de incidencia](.github/ISSUE_TEMPLATE/traduccion.md)** · **[Probarla en GitHub](https://github.com/plantillama-arch/kit-traduccion-documentacion/issues/new?template=traduccion.md)**

## Úsala en tu repositorio

1. Copia el archivo [traduccion.md](.github/ISSUE_TEMPLATE/traduccion.md) a la carpeta `.github/ISSUE_TEMPLATE/` de la rama predeterminada de tu repositorio.
2. En **Issues → New issue**, elige **Traducir un documento**. Añade el enlace permanente al original (en GitHub, pulsa **Y** al ver el archivo y copia la URL), el idioma de destino y el alcance. Si trabajas fuera de GitHub, pega el cuerpo de la plantilla en tu gestor de tareas.
3. Abre una solicitud de cambios con la traducción. Enlaza la incidencia, pide a otra persona que recorra los pasos y cierra la tarea cuando la versión revisada esté publicada.

## Ejemplo resuelto · Cómo cambiar el idioma de una aplicación

Ejemplo ficticio para una aplicación con interfaz en español e inglés. El original dice: “Open Settings, select Spanish under Language, and click Save. To undo the change, select English.”

| Campo | Decisión del equipo |
| --- | --- |
| Alcance | Traducir el párrafo de instrucciones de la guía de preferencias, del inglés al español. |
| Texto visible al empezar | La aplicación sigue en inglés. Los controles aún se llaman **Settings**, **Language** y **Save**. |
| Primera versión | «Abre Ajustes, elige Español en Idioma y pulsa Guardar». |
| Hallazgo de la revisión | Una persona que sigue los pasos por primera vez busca «Ajustes», pero su pantalla muestra «Settings». También falta el paso para volver al inglés. |

**Versión revisada:** «Abre **Settings**. En **Language**, selecciona **Spanish** y pulsa **Save**. Para volver al inglés, abre **Ajustes**, selecciona **Inglés** en **Idioma** y pulsa **Guardar**».

**Prueba de aceptación:** empieza con la interfaz en inglés. Sigue el texto hasta ver los menús en español. Sigue la última frase y comprueba que vuelven a mostrarse en inglés. Si alguna etiqueta difiere, anota cuál viste y en qué versión de la aplicación.

## Si hay varios capítulos

Puedes llevar responsables y fechas de cada capítulo en el [cronograma de Plantillama](https://plantillama.com/excel/cronograma-de-actividades/). Usa la [minuta](https://plantillama.com/excel/minuta-de-reunion/) para anotar decisiones de vocabulario que afecten a más de un documento.
