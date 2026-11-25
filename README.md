# Cuadernu de Criterios

Herramienta de evaluación por criterios para el profesorado de **Llingua Asturiana y Lliteratura** en Primaria, ESO y Bachillerato.

La interfaz está en asturiano por defecto, con selector AST/ES.

## Cómo se usa

1. Descarga `cuadernu-criterios.html`.
2. Ábrelo con el navegador (Chrome, Edge o Firefox). No necesita instalación.
3. Los datos del alumnado se guardan **solo en tu navegador** o en el archivo de datos que elijas. No se envían a ningún servidor.

Indica la versión que usas (aparece en la propia herramienta, p. ej. *Payares 261*) cuando envíes comentarios.

## Actualizaciones

La herramienta puede comprobar si hay una versión nueva consultando `version.json` en este repositorio (constante `UPDATE_URL` del HTML). Esa consulta solo descarga ese archivo y no envía ningún dato del alumnado, aunque el servidor ve la dirección IP de quien se conecta.

Mientras el repositorio sea privado, `UPDATE_URL` queda vacía y las versiones nuevas se reparten a mano.

### Publicar una versión nueva

1. En el HTML, sube `VERSION.build` en 1 y actualiza `nombre`, `num` y `fecha`.
2. Pon los mismos datos en `version.json`, con unas `notas` breves.
3. Sube los dos archivos en el mismo commit.

## Contacto

Comentarios y sugerencias: armestoxandru@uniovi.es

## Autoría y licencia

© 2026 Xandru Armesto Fernández. Desarrollado con la ayuda de Claude (Anthropic).

Licencia [Creative Commons Reconocimiento-NoComercial 4.0 Internacional (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/deed.es).

Los textos del currículo de Llingua Asturiana y Lliteratura proceden de la Consejería de Educación del Principado de Asturias.
