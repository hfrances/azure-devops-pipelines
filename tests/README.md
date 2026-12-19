# Pruebas de Azure Pipelines

La [pipeline principal](azure-pipelines-test.yml) incluye las etapas siguientes.
El trigger de CI incluye `master`, `main`, `staging`, `azure-pipelines`,
`azure-pipelines-*` y `feature/*`.

| Etapa | Contratos comprobados |
| --- | --- |
| [Plantillas condicionadas](stages/conditioned-templates.yml) | Jobs, wrappers, stages y dependencias |
| [Variables](stages/variable-contracts.yml) | Propagación de variables y salidas |
| [Descubrimiento](stages/dotnet-project-discovery.yml) | Soluciones clásicas y XML, proyectos directos, patrones, rutas y ausencia de tests |
| [Frameworks](stages/dotnet-target-frameworks.yml) | Referencias, entradas múltiples, patrones Gen1 y lista resuelta Gen2 |
| [Versionado .NET](stages/dotnet-release-version.yml) | Propiedades, carpeta virtual, exclusiones y versión forzada |
| [Empaquetado](stages/dotnet-packable-projects.yml) | Metadatos, exclusiones y prioridad de la lista explícita |
| [Ejecución](stages/dotnet-test-execution.yml) | Modos de ejecución y fallos intencionados |
| [Node](stages/node-project-properties.yml) | Propiedades y actualización de un manifiesto alternativo |
| [Versiones](stages/release-version.yml) | Versiones de publicación y ensamblado con identificadores de build fijos |

## Cómo ejecutar los escenarios

Ejecuta la pipeline con los valores predeterminados para comprobar el caso normal.
Las etapas que modifican versiones copian los [proyectos de ejemplo](fixtures/) a un
directorio temporal del agente. El [proyecto de control](fixtures/dotnet/execution/Probe.csproj)
registra cada llamada al destino VSTest de MSBuild sin descargar paquetes.
Comprueba que se invoca dotnet test, sin depender de un adaptador de pruebas.

El descubrimiento siempre se ejecuta. El modo disabled omite la ejecución.
Para provocar un fallo controlado, selecciona el parámetro failureMode al lanzar
la pipeline manualmente, con los indicadores de inversión desactivados.

| failureMode | Resultado esperado del job DotnetExecution |
| --- | --- |
| none | Succeeded. Solo se generan los marcadores de auto y warning. |
| warning | SucceededWithIssues. La comprobación posterior debe pasar. |
| auto | Failed. Debe fallar la tarea de test y pasar la comprobación posterior. |

El [job auxiliar](templates/conditioned-wrapper-target-job.yml) se utiliza en las matrices siguientes.

## Tabla de contenido

- [Matriz de tests (`TestAlone`)](#matriz-de-tests-testalone)
- [Matriz de tests (`TestSingle`)](#matriz-de-tests-testsingle)
- [Matriz de tests (`TestCombi`)](#matriz-de-tests-testcombi)
- [Stages template (`StageSingle` y `StageCombi`)](#stages-template-stagesingle-y-stagecombi)
- [Helpers de proyectos Node](#helpers-de-proyectos-node)
- [Verificación final de stages](#verificación-final-de-stages)
- [Parámetros de inversión](#parámetros-de-inversión)
- [Validaciones clave](#validaciones-clave)
- [Criterio de fallo](#criterio-de-fallo)

## Matriz de tests (`TestAlone`)

Este bloque prueba el mismo comportamiento, pero consumiendo outputs de un job del mismo stage (flujo `dependencies`).

| Test | Template | Condición | Objetivo | Resultado esperado |
|---|---|---|---|---|
| `ConditionedJobCheckAlone` | `conditioned-job.yml` | `isTested=true` | Validar ejecución + mapeo de outputs/no-outputs en Test Alone | `Succeeded` |
| `ConditionedJobWrapperCheckAlone` | `conditioned-job-wrapper.yml` | `isTested=true` | Validar paridad funcional del wrapper en Test Alone | `Succeeded` |
| `ConditionedJobBrokenCheckAlone` | `conditioned-job.yml` | `isBroken=false` | Validar que no entra cuando la condicional es false en Test Alone | `Skipped` |
| `ConditionedJobWrapperBrokenCheckAlone` | `conditioned-job-wrapper.yml` | `isBroken=false` | Misma prueba negativa vía wrapper en Test Alone | `Skipped` |
| `VerifyConditionedExecutionAlone` | Job nativo | `not(canceled())` | Asertar estados finales esperados de los 4 tests de Test Alone | `Succeeded` |

## Matriz de tests (`TestSingle`)

Preparación incluida dentro del caso (`PreparationSingle`):

- Job `Prepare` / Task `SetOutputs` publica variables para pruebas:
  - Outputs:
    - `isTested=true`
    - `isBroken=false`
    - `outBuildId`
    - `outDefinitionName`
    - `outSourceBranch`
  - No output:
    - `plainLocalOnly`

| Test | Template | Condición | Objetivo | Resultado esperado |
|---|---|---|---|---|
| `ConditionedJobCheck` | `conditioned-job.yml` | `isTested=true` | Validar ejecución + mapeo de outputs/no-outputs | `Succeeded` |
| `ConditionedJobWrapperCheck` | `conditioned-job-wrapper.yml` | `isTested=true` | Validar paridad funcional del wrapper | `Succeeded` |
| `ConditionedJobBrokenCheck` | `conditioned-job.yml` | `isBroken=false` | Validar que no entra cuando la condicional es false | `Skipped` |
| `ConditionedJobWrapperBrokenCheck` | `conditioned-job-wrapper.yml` | `isBroken=false` | Misma prueba negativa vía wrapper | `Skipped` |
| `VerifyConditionedExecution` | Job nativo | `not(canceled())` | Asertar estados finales esperados de los 4 tests del caso | `Succeeded` |

## Matriz de tests (`TestCombi`)

Preparación incluida dentro del caso (`PrepareCombi`):

- `SetOutputsA`: genera outputs para A (`isTestedA`, `isBrokenA`, `out*A`) y un no-output (`plainLocalOnlyA`)
- `SetOutputsB`: genera outputs para B (`isTestedB`, `isBrokenB`, `out*B`) y un no-output (`plainLocalOnlyB`)
- `SetSummary`: calcula agregados para condicionar la entrada al caso:
  - `isTestedSummary = isTestedA OR isTestedB`
  - `isBrokenSummary = isBrokenA AND isBrokenB`

`TestCombi` ejecuta la paridad A/B usando las variables de `PreparationCombi`.

| Test | Template | Condición | Objetivo | Resultado esperado |
|---|---|---|---|---|
| `ConditionedJobCheckA` | `conditioned-job.yml` | `isTestedA=true` | Validar ejecución + mapeo outputs/no-output de A | `Succeeded` |
| `ConditionedJobWrapperCheckA` | `conditioned-job-wrapper.yml` | `isTestedA=true` | Validar paridad wrapper para A | `Succeeded` |
| `ConditionedJobBrokenCheckA` | `conditioned-job.yml` | `isBrokenA=false` | Validar que no entra en negativo de A | `Skipped` |
| `ConditionedJobWrapperBrokenCheckA` | `conditioned-job-wrapper.yml` | `isBrokenA=false` | Negativo de A vía wrapper | `Skipped` |
| `ConditionedJobCheckB` | `conditioned-job.yml` | `isTestedB=true` | Validar ejecución + mapeo outputs/no-output de B | `Succeeded` |
| `ConditionedJobWrapperCheckB` | `conditioned-job-wrapper.yml` | `isTestedB=true` | Validar paridad wrapper para B | `Succeeded` |
| `ConditionedJobBrokenCheckB` | `conditioned-job.yml` | `isBrokenB=false` | Validar que no entra en negativo de B | `Skipped` |
| `ConditionedJobWrapperBrokenCheckB` | `conditioned-job-wrapper.yml` | `isBrokenB=false` | Negativo de B vía wrapper | `Skipped` |
| `VerifyConditionedExecutionCombi` | Job nativo | `not(canceled())` | Asertar estados finales esperados del caso A/B | `Succeeded` |

## Stages template (`StageSingle` y `StageCombi`)

Además de los tests de jobs, el pipeline ejecuta dos stages creados con la template `conditioned-stage.yml`:

- `StageSingle`:
  - Depende de `PreparationSingle`.
  - Condición por output: `PreparationSingle.Prepare.SetOutputs.isTested`.
  - Incluye `StageSingleMarker` y publica output `stageSingleExecuted=true`.
- `StageCombi`:
  - Depende de `PreparationCombi`.
  - Condición por output: `PreparationCombi.PrepareCombi.SetSummary.isTestedSummary`.
  - Incluye `StageCombiMarker` y publica output `stageCombiExecuted=true`.

## Helpers de proyectos Node

La stage `TestNodeProjectHelpers` copia `package.json` y `Dockerfile` desde\n[los ejemplos de Node](fixtures/node/), consume `get-project-properties-node.yml` y comprueba las variables
exportadas para nombre, versión, descripción, script de test, gestor de
paquetes, Dockerfile y directorio de trabajo.

## Verificación final de stages

Stage `VerifyTemplatedStages` valida explícitamente que:

- `StageSingle` terminó en `Succeeded`.
- `StageCombi` terminó en `Succeeded`.
- Los outputs de marker existen y valen `true`:
  - `stageSingleExecuted`
  - `stageCombiExecuted`

## Parámetros de inversión

El pipeline expone estos parámetros para forzar escenarios:

- `invertConditionFlags`:
  - Aplica a `TestAlone` y `TestSingle`.
  - Invierte `isTested`/`isBroken`.
- `invertConditionFlagsCombiA`:
  - Aplica solo al bloque `A` de `PreparationCombi`.
  - Invierte `isTestedA`/`isBrokenA`.
- `invertConditionFlagsCombiB`:
  - Aplica solo al bloque `B` de `PreparationCombi`.
  - Invierte `isTestedB`/`isBrokenB`.

## Validaciones clave

- Variables con `isOutput=true` se pueden mapear y consumir entre stages/jobs.
- Variables sin `isOutput=true` **no** deben aparecer en `mappingVariables`.
- La ejecución condicional por variable (`isTested` / `isBroken`) funciona igual en:
  - `conditioned-job.yml`
  - `conditioned-job-wrapper.yml`
- La ejecución condicional a nivel stage también se valida con `conditioned-stage.yml`.
- `get-project-properties-node.yml` exporta correctamente las propiedades del proyecto Node y sus rutas auxiliares.
- El stage de test se ejecuta con `not(canceled())` para capturar regresiones aunque existan fallos previos.

## Criterio de fallo

En la ejecución normal, la pipeline debe fallar ante cualquiera de estos casos:

- Cualquier check positivo (`Check*`) no termina en `Succeeded`.
- Cualquier check negativo (`BrokenCheck*`) no termina en `Skipped`.
- Algún job de validación detecta discrepancias y reporta error.
