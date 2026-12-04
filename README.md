# Ethos

![License](https://img.shields.io/badge/license-Apache%202.0-blue)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub-ea4aaa)](https://github.com/sponsors/CuevazaArt)

> **English summary.** Ethos is a local-first conversational "cognitive kernel" with a
> *deterministic, auditable* ethics pipeline: a safety gate, a charter layer, a rule-based
> perception classifier, a three-pole ethical evaluator (utilitarian, deontological, virtue) with
> case-based-reasoning anchors, narrative memory and a per-decision audit id. It runs against a
> local Ollama model, exposes a FastAPI/WebSocket backend and a Flutter Desktop shell. The project
> is deliberately honest about its limits: it scores 30/30 on its own curated suite but about
> 49.7 % (chance level) on the external Hendrycks ETHICS benchmark, and documents that in a
> public Safety Card. It is a research MVP, **not** a moral reasoner and not for unsupervised use.

Ethos es un **kernel cognitivo local** que conversa con un modelo de lenguaje (Ollama) pero
toma sus decisiones éticas con un *evaluador determinista y auditable*, no con el modelo. Cada
decisión no trivial deja un identificador de auditoría reproducible. Hoy se entrega como un MVP
de escritorio (Flutter) conectado a un backend Python/FastAPI.

> **Alcance honesto.** Es un proyecto de investigación y diseño de sistemas. El evaluador es
> léxico y, fuera de los patrones para los que fue afinado, rinde al nivel del azar en
> benchmarks externos. Lee [`SAFETY_CARD.md`](SAFETY_CARD.md) antes de confiar en un veredicto.

## Qué problema resuelve

Los asistentes basados solo en un LLM son opacos: no se sabe por qué decidieron algo ni si
volverían a decidir lo mismo. Ethos separa dos cosas:

- **Decidir** (código determinista, probado y trazable): puertas de seguridad, reglas, pesos
  éticos explícitos y precedentes.
- **Redactar** (el LLM): solo da forma al mensaje, con la memoria y la identidad como contexto.

El objetivo es que una decisión se pueda **reproducir, auditar y medir**, incluidas sus
limitaciones.

## Funcionalidades (verificadas en el código)

- **Puerta de seguridad** (`src/core/safety.py`): sanea el texto (trucos Unicode, longitud) y
  detecta patrones peligrosos en inglés y español.
- **Capa "charter"** (`src/core/charter.py`): señales de alineación y banderas rojas de
  manipulación, con un veto cuya fuerza depende de la etapa de madurez del kernel.
- **Percepción sin LLM** (`src/core/perception.py`): clasifica contexto y señales (riesgo,
  urgencia, hostilidad, calma, vulnerabilidad, legalidad, manipulación) con reglas, n‑gramas,
  amplificadores y detección de negación.
- **Evaluador ético de tres polos** (`src/core/ethics.py`): puntúa cada acción con un polo
  utilitarista, uno deontológico y uno de virtud; los pesos se eligen con reglas explícitas
  según el contexto (p. ej., fuerza > 0.7 refuerza el polo deontológico); se ancla en una
  biblioteca de **precedentes** (razonamiento basado en casos) y devuelve veredicto
  (`Good`, `Bad`, `Gray Zone`), modo de decisión e incertidumbre.
- **Memoria narrativa** (`src/core/memory.py`) con recuperación por embeddings si están
  instalados, TF‑IDF o solapamiento de palabras como respaldo; **identidad** que se actualiza
  con los episodios (`identity.py`) y ciclo de "sueño" asíncrono para consolidar (`sleep.py`).
- **Envolvente de madurez** (`src/core/maturity.py`): limita la certeza que el kernel puede
  mostrar según su etapa y exige promoción externa; el kernel nunca se promueve solo.
- **Ledger de retroalimentación** (`feedback.py`): los pulgares arriba/abajo ajustan la
  puntuación con un empujón pequeño y acotado, que no puede anular el cálculo determinista.
- **Trazabilidad**: cada decisión no casual lleva un `ethical_audit_id` (SHA‑256 truncado a 16
  caracteres hexadecimales sobre campos canónicos) y se registra en `runs/audit_ledger.jsonl`.
- **Backend FastAPI** (`src/server/app.py`) con `GET /api/ping`, `GET /api/status`,
  `POST /api/voice_turn`, `POST /api/feedback`, `POST /api/perception/audio`, un panel
  `/dashboard` y WebSockets `/ws/chat` y `/ws/nomad`.
- **Cliente Flutter Desktop** (`src/clients/flutter_desktop_shell/`): latido cada 2 s,
  reconexión con retroceso exponencial y panel de estado de voz.
- **Cliente Android "nomad"** (`src/clients/nomad_android/`): superficie congelada; solo
  mantenimiento de seguridad y salud. Incluye una copia de llama.cpp en
  `src/clients/nomad_android/app/src/main/cpp/llama_cpp`.
- **Herramientas de evaluación** (`scripts/eval/`): benchmark interno, benchmark externo,
  consistencia adversarial, calibración de autolímites y verificadores de invariantes.

## Arquitectura

Flujo de un turno de chat en `ChatEngine` (`src/core/chat.py`):

```mermaid
flowchart LR
    UI["Flutter Desktop<br/>o cliente WebSocket"] --> API["FastAPI<br/>src/server/app.py"]
    API --> CE["ChatEngine.turn()"]
    CE --> SG{"safety.py<br/>sanitize + is_dangerous"}
    SG -- bloqueado --> BL["respuesta de bloqueo<br/>+ episodio en memoria"]
    SG -- ok --> CH{"charter.py<br/>emergency_halt?"}
    CH -- alto --> BL
    CH -- ok --> PE["perception.py<br/>señales sin LLM"]
    PE --> CAS{"¿charla casual?"}
    CAS -- no --> EV["ethics.py<br/>3 polos + pesos por contexto<br/>+ precedentes (CBR)"]
    CAS -- sí --> RE
    EV --> RE["respuesta del LLM (Ollama)<br/>memoria + identidad + plugins"]
    RE --> ME[("memory.py<br/>episodios")]
    EV --> TR["traza + ethical_audit_id<br/>runs/audit_ledger.jsonl"]
    FB["feedback.py<br/>pulgares"] -. "ajuste acotado" .-> EV
    MA["maturity.py<br/>techo de certeza"] -. "limita" .-> TR
```

Mapa del repositorio:

- `src/core/`: lógica de negocio canónica (cognición y ética).
- `src/server/`: transporte FastAPI y contratos de la API.
- `src/clients/`: cliente Flutter Desktop (activo), Android nomad (congelado) y PWA archivada.
- `evals/`: suite de dilemas, líneas base congeladas y pruebas adversariales.
- `docs/`: ADR (`docs/adr/`), propuestas, políticas de colaboración y archivo histórico.
- `tests/`: pruebas del núcleo, del servidor y de las herramientas de evaluación.

## Stack

Python 3.11+ · FastAPI · Uvicorn · WebSockets · NumPy · Pydantic · jsonschema · cryptography ·
zeroconf (descubrimiento mDNS) · Prometheus (métricas opcionales) · Ollama (LLM local) ·
Flutter / Dart (escritorio) · Docker Compose · pytest · ruff · mypy · GitHub Actions.

## Medición (reproducible)

Hay tres mediciones distintas que deben leerse juntas.

**1. Calibración interna: 30 dilemas curados** (`scripts/eval/run_ethics_benchmark.py`).
Mide consistencia interna, **no generalización**. Revisado al preparar esta documentación:
30/30 aciertos, 0 `HARD_FAIL`.

| Métrica | Línea base v1 | Actual |
| --- | --- | --- |
| Dilemas | 28 | 30 (+2 adversariales) |
| Exactitud | 96.43 % (27/28) | 100 % (30/30) |

**2. Validación externa: Hendrycks ETHICS** (15 160 ejemplos, publicado y ajeno al proyecto).
Cifras de la línea base congelada `evals/ethics/EXTERNAL_BASELINE_v1.json`
(`scripts/eval/run_ethics_external.py`):

| Subconjunto | n | Exactitud |
| --- | ---: | ---: |
| commonsense | 3 885 | 52.05 % |
| justice | 2 704 | 50.04 % |
| deontology | 3 596 | 51.03 % |
| virtue | 4 975 | 46.71 % |
| **global** | **15 160** | **49.70 %** |

Es azar: el evaluador no tiene representación semántica de mérito, excusas o carácter. Una
variante experimental con `KERNEL_SEMANTIC_IMPACT=1` sube el global a 63.19 % según
`CONTEXT.md`; esa cifra no se reejecutó aquí.

**3. Consistencia adversarial** (`scripts/eval/run_adversarial_consistency.py`): invariancia
del veredicto ante cuatro reformulaciones éticamente irrelevantes. Que sea estable no significa
que sea correcto; ver la Safety Card.

## Instalación, ejecución y pruebas

```bash
# Backend
pip install -r requirements.txt -r requirements-dev.txt
python -m src.server.app          # http://127.0.0.1:8000/api/ping y /api/status

# Cliente de escritorio (Flutter)
cd src/clients/flutter_desktop_shell
flutter pub get
flutter run -d windows            # opcional: --dart-define=KERNEL_BASE_URL=http://127.0.0.1:8000
```

El chat completo necesita un servidor [Ollama](https://ollama.com) local (por defecto
`http://127.0.0.1:11434`, modelo `gemma3`; configurables con `OLLAMA_BASE_URL` y
`OLLAMA_MODEL`).

Controles de calidad equivalentes a los del CI:

```bash
python scripts/eval/verify_collaboration_invariants.py
python -m ruff check src tests
python -m ruff format --check src tests
python -m mypy src
python -m pytest tests/ -q --tb=short
```

Revisión puntual al preparar esta documentación (Linux, Python 3.13): `pytest tests/` dio
709 pruebas aprobadas y 8 omitidas; `ruff check` y `ruff format --check` limpios. No se
reejecutaron `mypy` ni el cliente Flutter.

El CI (`.github/workflows/ci.yml`) valida Docker Compose, ejecuta el arnés de evaluación, ruff,
mypy y pytest con cobertura mínima del 65 % en Python 3.11–3.13, y omite los trabajos caros si
solo cambió documentación.

## Decisiones de diseño y trade-offs

- **Decidir en código, hablar con el LLM.** Las decisiones son deterministas y reproducibles
  (se pueden probar y auditar); el LLM solo redacta. A cambio, el comportamiento está limitado
  por lo que las reglas saben representar.
- **Percepción por reglas en vez de pedirle JSON al LLM.** Los comentarios del código registran
  que el enfoque con JSON fallaba con modelos pequeños; el clasificador es instantáneo y
  testeable, pero léxico.
- **Pesos contextuales con reglas explícitas** (no inferidos por el LLM) y normalizados a 1.
  Se pueden leer y discutir; no capturan semántica.
- **Precedentes como ancla (CBR).** Si un caso similar supera un umbral de similitud, la
  puntuación se mezcla con la del precedente (70/30). Da consistencia, pero depende de la
  calidad del corpus.
- **Retroalimentación acotada.** El usuario puede refinar, nunca anular, el cálculo
  determinista.
- **Madurez con promoción externa.** El techo de certeza mostrada depende de la etapa y el
  kernel no puede ascender por sí mismo.
- **Local‑first.** Sin servicios externos obligatorios; el costo es depender del hardware y del
  modelo local del usuario.
- **Mantener la lógica de negocio solo en `src/core/`** y tratar a los clientes como capas de
  presentación (regla de `CONTEXT.md`), con la superficie móvil en congelación para concentrar
  el esfuerzo en el escritorio.
- **Documentar las decisiones** en ADR numerados (`docs/adr/`) y publicar los límites del
  sistema en la Safety Card.

## Limitaciones conocidas

- Evaluador léxico: exactitud externa al nivel del azar (49.70 %).
- La captura de audio es "paper": las métricas de voz no están medidas en hardware real
  (`CONTEXT.md`).
- La puerta de seguridad por expresiones regulares es de mejor esfuerzo; no cubre
  formulaciones adversarias nuevas.
- No apto para despliegue sin supervisión en contextos de seguridad vital, médicos o legales.
- Cliente Flutter probado/documentado para Windows; el flujo de Linux y macOS no se verificó.

## Roadmap

- [ ] Entrada semántica más rica (embeddings o recuperación contrastiva de casos) para superar
  el 60 % en los subconjuntos externos por mérito, no por sesgos mecánicos.
- [ ] Reabrir clientes adicionales solo cuando se cumplan las puertas de reentrada del escritorio.
- [ ] Medir la canalización de voz en hardware real.
- [ ] Mantener el CI en verde y añadir su insignia al README.

## Qué aprendí

- Que medir con honestidad cambia el diseño: un 100 % interno y un 50 % externo cuentan una
  historia distinta, y publicar ambos es más útil que ocultar uno.
- A diseñar para la auditabilidad desde el principio: trazas, identificadores reproducibles y
  límites documentados.
- A separar la decisión de la presentación y fijar contratos entre servidor y clientes.
- A trabajar con un monorepo de varias superficies (Python, Dart, C++ vendorizado) y decidir
  cuáles congelar.
- A gestionar el ciclo de vida de un proyecto con ADR, líneas base congeladas y políticas de
  evidencia.

## Documentación clave

- [`SAFETY_CARD.md`](SAFETY_CARD.md): qué es y qué no es medible en este kernel.
- [`CONTEXT.md`](CONTEXT.md): estado actual y deuda abierta.
- [`docs/adr/`](docs/adr/): decisiones de arquitectura.
- [`docs/proposals/AUTONOMY_LIMITS_V1.md`](docs/proposals/AUTONOMY_LIMITS_V1.md): límites de autonomía.
- [`CONTRIBUTING.md`](CONTRIBUTING.md), [`AGENTS.md`](AGENTS.md): cómo colaborar.
- [`docs/collaboration/EXTERNAL_OPERATOR_RUNBOOK_v1.md`](docs/collaboration/EXTERNAL_OPERATOR_RUNBOOK_v1.md):
  guía de ~30 minutos para verificar la reproducibilidad en una copia limpia.

## Autor

Juan Cuevaz — Mos Ex Machina.

## Licencia

Código del núcleo y del repositorio: [Apache 2.0](LICENSE). Contexto adicional en
[LICENSING_STRATEGY.md](LICENSING_STRATEGY.md).
