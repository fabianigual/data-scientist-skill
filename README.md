# Senior Data Scientist: clasificación desbalanceada

Adaptación  de la skill [senior-data-scientist de Claude-Skills](https://github.com/borghei/Claude-Skills/tree/main/engineering/senior-data-scientist), de Amin Borghei. Conserva la skill original y agrega un flujo para clasificación supervisada con clases desbalanceadas: diagnóstico, validación sin fuga, selección de modelos, ponderación, funciones de pérdida, muestreo, calibración y selección de umbrales.


## Uso

La skill está en la raíz de este repositorio: [`SKILL.md`](SKILL.md), `references/`, `scripts/` y `assets/`. Puedes pedirle a tu agente que la instale desde este repositorio; debe copiar esos archivos juntos en una carpeta llamada `senior-data-scientist`, en una ubicación que su herramienta reconozca.

Por ejemplo, puedes pedir:

> Instala la skill de este repositorio para el proyecto actual. Usa la ubicación de skills compatible con tu herramienta y conserva SKILL.md, references, scripts y assets.

Para una instalación local en un proyecto, Codex busca skills en `.agents/skills/senior-data-scientist/`. GitHub Copilot admite ubicaciones como `.github/skills/senior-data-scientist/` y `.agents/skills/senior-data-scientist/` en superficies compatibles. Si la herramienta no detecta la skill, consulta su configuración y reiníciala si es necesario.

Una vez instalada, puedes solicitar, por ejemplo:

> Analiza el desbalance de la variable objetivo y compara modelos y estrategias de ponderación o muestreo con validación sin fuga. Selecciona el umbral según el costo de falsos negativos y falsos positivos.

En Codex también puedes invocarla como `$senior-data-scientist`. Evita mantener dos copias con el mismo nombre en ubicaciones que el mismo agente descubra simultáneamente.

La guía específica está en [`references/imbalanced-classification.md`](references/imbalanced-classification.md). Puedes modificar ese archivo o el `SKILL.md` para adaptar el comportamiento. La compatibilidad exacta de Copilot depende del producto y versión: consulta [GitHub Docs](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) y la [documentación de Codex](https://learn.chatgpt.com/docs/build-skills).

## GitHub y licencia

El material original se distribuye bajo MIT con Commons Clause; conserva la atribución y el archivo [LICENSE](LICENSE). Commons Clause limita determinados usos comerciales, por lo que no debe describirse esta distribución como MIT sin esa condición.
