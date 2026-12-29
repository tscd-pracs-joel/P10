# Campos que no deben imprimirse en los registros

En un repositorio público, cualquier persona con una cuenta de GitHub puede leer los registros.

| Campo | Por qué | Qué mostrar en su lugar |
|---|---|---|
| `secrets.*` | Son claves: dan acceso a servicios | Si está configurado: `secrets.X != ''` |
| `github.token` | Permite actuar sobre el repositorio mientras dura el trabajo | Nada |
| `github` completo | Incluye el *token* y todo el evento | Solo los campos necesarios, como `github.event_name` |
| `github.event` completo | Contiene nombres, correos y textos de terceros | `github.event_name` |
| `github.actor` | Identifica a una persona | Nada: no ayuda a diagnosticar |
| Todas las variables (`printenv`) | Pueden incluir claves asignadas al paso | Las variables concretas que hagan falta |
| Rutas de una máquina propia (`runner.temp`) | Pueden revelar nombres de usuario | `runner.os` y `runner.arch` |

## Por qué no basta con los asteriscos

GitHub sustituye los secretos por `***`, pero solo reconoce su valor y algunas transformaciones conocidas. Impreso al revés o por partes no coincidiría. Su documentación advierte de que el ocultamiento no está garantizado.

## Criterio aplicado

El paso `Safe diagnostics` de [contextos.yml](.github/workflows/contextos.yml) usa una lista de campos permitidos. Es más seguro que imprimir un contexto completo y quitar lo sensible, porque un campo nuevo no aparece por descuido.
