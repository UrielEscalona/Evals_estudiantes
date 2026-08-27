# Sobre este espacio

Por aquí voy dejando mis notas del curso: los cambios que le hice al entorno base y los proyectos que fui entregando, mi repositorio es [agentic-evals](https://github.com/cuauhtemocbe/agentic-evals).

## Proyectos

- [**Proyecto 1: Agente de Clasificación de Datos con LLM local**](https://github.com/cuauhtemocbe/agentic-evals/tree/main/docs/Modulo%2001/Proyecto_01): consume por HTTP la API de Ollama con **Qwen3-VL-4B** forzando salida JSON (`category`, `description`, `confidence`) para dos tareas: clasificar texto no estructurado y analizar imágenes de facturas, tickets y logos. Incluye prompts versionados en `prompts/`, dataset e imágenes mock, logging de cada llamada (modelo, latencia y errores), configuración por `.env` y 7 pruebas de pytest (mocks + evals reales contra el modelo).
  - **Mi aportación**: el contenedor `ollama` en `docker-compose.yml` para correrlo sin instalar nada en el host, el [notebook](https://github.com/cuauhtemocbe/agentic-evals/blob/main/docs/Modulo%2001/Proyecto_01.ipynb) que documenta el flujo con fallback a mocks si Ollama no está activo, y `app.py` con la interfaz en Streamlit.
- [**Proyecto 2: Agente de Cumplimiento Legal**](https://github.com/cuauhtemocbe/agentic-evals/tree/main/docs/Modulo%2002/Proyecto_02): (LFPDPPP/LGPDPPSO) con *Privacy by Design*: un proxy local anonimiza la PII (nombre, CURP, RFC, correo, teléfono) antes de llamar a Gemini y la reinserta al final, sobre un RAG de leyes mexicanas cifrado con AES-256-GCM. Incluye herramienta ARCO (derecho al olvido con purga de vectores), escalación humana, UI en Streamlit y una suite de evals (prompt injection, sesgos y grounding RAG) más 10 pruebas unitarias.
  - **Mi aportación**: dockerización del proyecto, manejo de dependencias con Poetry, deploy en Railway y la sección de **Auditoría de Escalación Humana**: un registro de los eventos en los que el agente detectó Oposición del titular (Derecho ARCO) o Datos Personales Sensibles de Alto Riesgo y transfirió el caso a un Oficial de Privacidad humano para su revisión.
  - <details><summary><b>📸 Evidencias del <a href="https://compliance-agent-production-a25c.up.railway.app/">deploy en Railway</a></b></summary>

    | Evidencia | Captura |
    |---|---|
    | Panel de control (API Key, RAG cifrado, Derecho ARCO) | [01_inicio.png](evidencias/01_inicio.png) |
    | Documento de prueba cargado | [02_documento_cargado.png](evidencias/02_documento_cargado.png) |
    | Flujo CoT, prompt anonimizado vs. reporte des-anonimizado y escalación disparada | [03_analisis_reporte.png](evidencias/03_analisis_reporte.png) |
    | Búsqueda en el vector store cifrado (AES-256-GCM) | [04_rag_cifrado.png](evidencias/04_rag_cifrado.png) |
    | Suite de evals: prompt injection, sesgos y grounding (las 3 en verde) | [05_evals_suite.png](evidencias/05_evals_suite.png) |
    | Auditoría de Escalación Humana con el log real | [06_auditoria_escalacion.png](evidencias/06_auditoria_escalacion.png) |
    | Centro educativo (Privacy by Design y leyes) | [07_centro_educativo.png](evidencias/07_centro_educativo.png) |

    ![Análisis de cumplimiento con anonimización](evidencias/03_analisis_reporte.png)

    ![Auditoría de Escalación Humana](evidencias/06_auditoria_escalacion.png)

    </details>

## Cambios al entorno base

| Cambio | Descripción |
|---|---|
| Propuesta: Docker first + Poetry + Python 3.13 | Docker como vía principal para levantar todo el entorno (`make build` + `make up`); adentro del contenedor, Poetry maneja las dependencias sobre Python 3.13 (`Dockerfile.dev` corre `poetry install`). |
| Ollama como contenedor propio | Servicio `ollama` en `docker-compose.yml` (imagen `ollama/ollama`, puerto `11434`, healthcheck y volumen persistente) del que depende el servicio `api`, para no instalar/correr Ollama en el host. |
| Git hook de pre-commit | `.githooks/pre-commit` (habilitado con `make install-hooks`): corre `ruff check` y `ruff format --check` dentro de Docker antes de cada commit. |
| Lint y tipado | `ruff` (reglas `E`, `F`, `I`, `UP`, formato con comillas dobles) y `mypy` en modo `strict`, configurados en `pyproject.toml` con targets en el `Makefile` (`make lint`, `make format-check`, `make typecheck`). |

## Cambios a los notebooks

**Modulo 02:**

- **Reto_01 (Anti-alucinaciones)**: reemplacé `Mistral-7B-Instruct-v0.2` (vía `transformers`, pensado para GPU de Colab) por **Qwen3-4B servido con Ollama**, consumido por HTTP contra el mismo contenedor `ollama` de `docker-compose.yml`.
- **Reto_02 y Reto_3**: siguen usando Gemini (sin cambio de modelo); solo se ajustó la lectura de la API key para que venga de un `.env` local en vez del gestor de secretos de Colab.
