# Práctica 10: Variables de contexto en GitHub Actions

## Entregables

| Entregable del enunciado | Archivo o enlace |
|---|---|
| Documento PDF explicando el trabajo realizado | [P10_Joel_Ojeda_Santana.pdf](P10_Joel_Ojeda_Santana.pdf) |
| Workflow de ejemplo, con nueve contextos | [.github/workflows/contextos.yml](.github/workflows/contextos.yml) |
| Salida de una ejecución por *push* | [salidas/push.txt](salidas/push.txt) |
| Salida de una ejecución manual en pruebas | [salidas/manual_pruebas.txt](salidas/manual_pruebas.txt) |
| Salida de una ejecución manual en producción | [salidas/manual_produccion.txt](salidas/manual_produccion.txt) |
| Campos que no deben imprimirse en los registros | [campos_sensibles.md](campos_sensibles.md) |

El despliegue es simulado y el secreto utilizado es un valor inventado.

## Reproducir

Con GitHub CLI, en una copia del repositorio:

```bash
gh variable set API_URL --body "https://api.example.com"
gh secret set DEPLOY_TOKEN --body "fake-token"
gh workflow run contextos.yml -f environment=produccion -f dry_run=false
```
