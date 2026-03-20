# Claude para Devs

Esta guía es una introducción práctica al uso de Inteligencia Artificial para desarrolladores. Cubre los conceptos fundamentales — qué son los tokens, cómo funciona Claude, y cómo usar Claude Code en el día a día — con foco en aplicarlos directamente en el trabajo de desarrollo de software.

---

## 1. ¿Qué es la IA?

La **Inteligencia Artificial** es software que aprende patrones a partir de datos para realizar tareas que antes requerían inteligencia humana.

```mermaid
flowchart TD
    A[Datos de entrenamiento\nmiles de millones de textos] --> B[Entrenamiento\nel modelo ajusta sus pesos]
    B --> C[Modelo de lenguaje\nLLM]
    C --> D[Predice el siguiente token\ncon mayor probabilidad]
    D --> E[Respuesta coherente]

    style C fill:#d4a8ff,stroke:#7c3aed,color:#1a1a1a
```

Tres niveles para entenderla:

| Nivel | Qué es | Ejemplo |
|-------|--------|---------|
| **IA** | Cualquier sistema que simula inteligencia | Filtro de spam |
| **Machine Learning** | Aprende de datos sin programarse explícitamente | Recomendaciones de Netflix |
| **LLM** | Modelo entrenado con texto masivo, predice lenguaje | Claude, GPT, Gemini |

> [!tip] La idea clave
> Un LLM no "entiende" — predice el texto más probable dado el contexto. El resultado parece inteligente porque fue entrenado con todo el conocimiento escrito de la humanidad.

---

## 2. ¿Qué es un token?

> [!info] Video recomendado
> Ver como intro: [¿Qué son los tokens en IA?](https://youtu.be/2aN_-m1uU4k?si=5Yj_giKFXTrdY4t8)

Un **token** es la unidad mínima de texto que un modelo de IA procesa. No es una palabra, no es un carácter — es algo intermedio.

```
"Hola mundo"   → ["Hola", " mundo"]              = 2 tokens
"function"     → ["function"]                    = 1 token
"refactorizar" → ["ref", "actor", "izar"]         = 3 tokens
```

> Regla práctica: **1 token ≈ 4 caracteres en inglés** / un poco menos en español y alemán

### Por qué importa

```mermaid
flowchart LR
    A[Tu mensaje] -->|tokenizacion| B[Tokens de entrada]
    B --> C[Modelo]
    C --> D[Tokens de salida]
    D -->|detokenizacion| E[Respuesta]

    style C fill:#d4a8ff,stroke:#7c3aed,color:#1a1a1a
```

- Los modelos tienen un **límite de contexto** (cuántos tokens pueden "ver" a la vez)
- Más tokens = más costo y más tiempo de respuesta
- Claude Sonnet: **200,000 tokens** de contexto (~150,000 palabras — casi dos novelas)

### Tokens por idioma — no todos los idiomas son iguales

El mismo texto en distintos idiomas usa diferente cantidad de tokens, porque los tokenizadores se entrenaron principalmente con inglés.

| Idioma  | Frase                                                       | Tokens aprox. |
| ------- | ----------------------------------------------------------- | ------------- |
| Inglés  | "I need to implement user authentication with JWT"          | ~9 tokens     |
| Español | "Necesito implementar autenticación de usuario con JWT"     | ~12 tokens    |
| Alemán  | "Ich muss Benutzerauthentifizierung mit JWT implementieren" | ~14 tokens    |
|         |                                                             |               |

**Implicación práctica:** escribir prompts en inglés es más barato y deja más espacio en el contexto. En proyectos multilingues, hay que tener esto en cuenta.

> [!info] Herramientas para explorar tokens en vivo
> - [Tiktokenizer](https://tiktokenizer.vercel.app/) — visualizador interactivo, soporta múltiples modelos
> - [OpenAI Tokenizer](https://platform.openai.com/tokenizer) — tokenizador oficial de OpenAI (misma familia de tokens que Claude)
> - [Anthropic — Claude Token Counter](https://docs.anthropic.com/en/docs/resources/claude-token-counter-tool) — herramienta oficial de Anthropic

### La ventana de contexto

```mermaid
block-beta
  columns 5
  A["Sistema\n(instrucciones)"] B["Historial\nde chat"] C["Tu\nmensaje"] D["Archivos\nadjuntos"] E["Respuesta\ndel modelo"]

  style A fill:#e0f2fe,stroke:#0284c7
  style B fill:#f0fdf4,stroke:#16a34a
  style C fill:#fef9c3,stroke:#ca8a04
  style D fill:#fff7ed,stroke:#ea580c
  style E fill:#fce7f3,stroke:#db2777
```

> [!tip] Tip clave
> Todo lo que está en el contexto "cuesta" tokens. Si el chat se alarga mucho, el modelo empieza a olvidar el principio — o ralentiza. Usa `/compact` para limpiar el historial.

---

## 3. Claude — el modelo

**Claude** es el modelo de lenguaje de Anthropic. Es el "cerebro" detrás de Claude.ai y Claude Code.

### Familia de modelos

| Modelo | Velocidad | Capacidad | Ideal para |
|--------|-----------|-----------|------------|
| Haiku | Muy rápido | Buena | Tareas simples, alta frecuencia |
| Sonnet | Balanceado | Muy alta | Uso general, código, análisis |
| Opus | Más lento | Máxima | Tareas complejas, razonamiento profundo |

> [!note] Hoy en 2026
> El modelo actual es **Claude Sonnet 4.6** — el que usamos en Claude Code por defecto.

### Claude vs. ChatGPT — diferencia de filosofía

```mermaid
quadrantChart
    title Comparacion de modelos LLM
    x-axis Lento --> Rapido
    y-axis Cerrado --> Configurable
    quadrant-1 Agil y configurable
    quadrant-2 Potente y configurable
    quadrant-3 Potente pero cerrado
    quadrant-4 Agil pero cerrado
    Claude Sonnet: [0.65, 0.82]
    Claude Haiku: [0.92, 0.75]
    GPT-4o: [0.62, 0.44]
    Gemini Pro: [0.55, 0.5]
```

Claude destaca por:
- Instrucciones largas y complejas (contexto de 200k tokens)
- Razonamiento estructurado ("thinking")
- Seguir instrucciones con precisión
- Más honesto cuando no sabe algo

---

## 4. Claude Code — el CLI para desarrolladores

Claude Code es una **interfaz de línea de comandos** que convierte a Claude en un agente que trabaja directamente en tu código.

```
npm install -g @anthropic-ai/claude-code
claude
```

### ¿Qué puede hacer?

```mermaid
mindmap
  root((Claude Code))
    Leer y editar codigo
      Lee archivos del proyecto
      Hace ediciones quirurgicas
      Crea archivos nuevos
    Terminal
      Ejecuta comandos bash
      Corre tests
      Instala dependencias
    Git
      Crea commits con formato
      Revisa diffs
      Maneja branches
    Web
      Busca documentacion
      Consulta APIs externas
    Agentes
      Lanza sub-agentes paralelos
      Delega tareas complejas
```

### Flujo de trabajo típico

```mermaid
sequenceDiagram
    actor Dev
    participant CC as Claude Code
    participant FS as File System
    participant Git

    Dev->>CC: "Agrega validacion al formulario de login"
    CC->>FS: Lee los archivos relevantes
    CC->>Dev: Propone el plan de implementacion
    Dev->>CC: Aprueba
    CC->>FS: Edita los archivos
    CC->>Git: Verifica cambios con git diff
    CC->>Dev: Resumen de lo hecho
```

> [!tip] Buena práctica
> Siempre describe el **qué** y el **por qué**, no el **cómo**. Claude elige el cómo — tú defines el objetivo.

---

## 5. Comandos `/` — Skills

Los comandos con `/` son **skills**: prompts pre-escritos que le dicen a Claude exactamente cómo ejecutar una tarea.

### Comandos más útiles para devs

| Comando | Qué hace |
|---------|----------|
| `/commit` | Crea un commit con mensaje bien formateado (tipo Conventional Commits) |
| `/review-pr` | Revisa un pull request: bugs, mejoras, estilo |
| `/compact` | Comprime el historial del chat para liberar contexto |
| `/help` | Lista todos los comandos y shortcuts disponibles |
| `/fast` | Activa modo rápido (más velocidad, mismo modelo) |

### Cómo funcionan internamente

```mermaid
flowchart TD
    A["Escribes /commit"] --> B[Claude Code busca el skill]
    B --> C[Carga el prompt pre-escrito]
    C --> D[Combina con tu contexto actual]
    D --> E[Claude ejecuta la tarea]

    style C fill:#fef3c7,stroke:#d97706
```

> [!info] Dato clave
> Los skills son solo texto — prompts guardados que se expanden al usarlos. Puedes crear los tuyos propios en `~/.claude/skills/`.

### Crear un skill personalizado

```markdown
# ~/.claude/skills/standup.md

Prepara mi standup de hoy basandote en:
- Los commits del ultimo dia (git log --since=yesterday)
- Los archivos que modifique
- Cualquier tarea pendiente visible en el codigo

Formato: 3 bullets, maximo 2 lineas cada uno. Sin formalidades.
```

Luego lo usas con: `/standup`

---

## 6. MCP — conectar Claude con el mundo exterior

**MCP (Model Context Protocol)** es el protocolo de Anthropic para conectar Claude con herramientas externas en tiempo real.

```mermaid
flowchart LR
    subgraph Claude["Claude (el modelo)"]
        M[Razonamiento]
    end

    subgraph MCP["Servidores MCP"]
        G[GitHub]
        D[Base de datos]
        O[Obsidian]
        A[APIs externas]
    end

    M <-->|lee y actua| G
    M <-->|lee y actua| D
    M <-->|lee y actua| O
    M <-->|lee y actua| A

    style Claude fill:#e0e7ff,stroke:#4338ca
    style MCP fill:#f0fdf4,stroke:#15803d
```

### Skills vs. MCP

| | Skills `/comando` | MCP |
|--|--|--|
| Qué es | Prompt pre-escrito | Conexión a servicio externo |
| Acceso a datos reales | No | Sí |
| Requiere configuración | No | Sí (servidor MCP) |
| Ejemplo | `/commit` | Leer issues de GitHub en tiempo real |

> En resumen: **MCP amplía lo que Claude puede ver y hacer. Los Skills definen cómo lo hace.**

---

## 7. Tips y trucos para el día a día

### Dar contexto siempre gana

```
❌ "Arregla el bug"
✓  "Hay un bug en auth/login.ts línea 42 — el token JWT no se refresca cuando expira.
    El usuario queda logueado pero las llamadas a la API empiezan a fallar con 401."
```

### CLAUDE.md — el archivo de instrucciones del proyecto

Crea un archivo `CLAUDE.md` en la raíz de cualquier proyecto. Claude lo lee automáticamente al abrirlo.

```markdown
# CLAUDE.md

## Stack
- Next.js 14, TypeScript, Prisma, PostgreSQL
- Tests con Vitest, componentes con Storybook

## Convenciones
- Commits: Conventional Commits (feat/fix/chore)
- Estilos: Tailwind, sin CSS modules
- No usar `any` en TypeScript

## Lo que NO hacer
- No instalar dependencias sin preguntar
- No modificar el schema de Prisma sin confirmacion
```

> [!tip] Pro tip
> Esto es especialmente útil en equipos — todos tienen el mismo comportamiento de Claude en el proyecto.

### Modo plan antes de actuar

Para tareas grandes, deja que Claude planifique antes de ejecutar:

```
"Quiero refactorizar el modulo de autenticacion para separar la logica de sesion
del manejo de tokens. Primero hazme un plan detallado antes de tocar cualquier codigo."
```

Claude entra en **Plan Mode** — propone el plan, espera tu aprobación, luego ejecuta.

### Usar archivos como contexto

```
"Lee @src/api/users.ts y @types/user.d.ts y agrega validacion de Zod
al endpoint POST /users siguiendo el patron que ya existe."
```

Con `@archivo` puedes referenciar cualquier archivo de tu proyecto directamente en el mensaje.

### Atajos de teclado útiles

| Atajo | Acción |
|-------|--------|
| `Esc` | Interrumpir la respuesta actual |
| `Ctrl+C` | Cancelar la operación en curso |
| `↑` | Ver mensaje anterior enviado |
| `Shift+Enter` | Salto de línea sin enviar |
| `Ctrl+R` | Buscar en historial de comandos |
| `Ctrl+U` | Corta el borrador actual y lo guarda en el buffer |
| `Ctrl+Y` | Pega el borrador guardado para seguir editándolo |

> [!tip] Pausa el borrador y consulta primero
> Escribe tu prompt a medias → `Ctrl+U` para guardarlo → envía tu pregunta → `Ctrl+Y` para recuperar el borrador y terminar.

---

## 8. Workflow recomendado para un proyecto

```mermaid
flowchart TD
    A[Nuevo proyecto / feature] --> B[Crea o revisa CLAUDE.md]
    B --> C[Abre Claude Code en la raiz del proyecto]
    C --> D{Tarea compleja?}
    D -->|Si| E[Pide plan primero]
    D -->|No| F[Describe la tarea con contexto]
    E --> G[Revisa y aprueba el plan]
    G --> F
    F --> H[Claude ejecuta]
    H --> I[Revisa los cambios con git diff]
    I --> J{Todo bien?}
    J -->|Si| K["/commit"]
    J -->|No| L[Describe que ajustar]
    L --> F

    style E fill:#fef3c7,stroke:#d97706
    style K fill:#d1fae5,stroke:#059669
```

---

## 9. Worktrees — trabajar en paralelo sin perder el hilo

### ¿Qué es un Git Worktree?

Normalmente, un repositorio git tiene **un solo directorio de trabajo**. Si estás en `feature/auth` y necesitas revisar algo en `main`, tienes que cambiar de branch — interrumpiendo lo que estabas haciendo.

Un **worktree** te permite tener **múltiples branches abiertas al mismo tiempo**, cada una en su propia carpeta, sin que interfieran entre sí.

```mermaid
flowchart TD
    R[(".git\nrepositorio compartido")]

    R --> A["📁 /mi-proyecto\nbranch: main"]
    R --> B["📁 /mi-proyecto-auth\nbranch: feature/auth"]
    R --> C["📁 /mi-proyecto-fix\nbranch: hotfix/login"]

    style R fill:#e0e7ff,stroke:#4338ca
    style A fill:#d1fae5,stroke:#059669
    style B fill:#fef3c7,stroke:#d97706
    style C fill:#fee2e2,stroke:#dc2626
```

```bash
# Crear un worktree para una nueva branch (local)
git worktree add ../mi-proyecto-auth feature/auth

# Crear un worktree a partir de una branch remota existente
git fetch origin
git worktree add ../mi-proyecto-auth origin/feature/auth

# Listar todos los worktrees activos
git worktree list

# Eliminar un worktree cuando terminas
git worktree remove ../mi-proyecto-auth
```

> [!tip] Branch remota con seguimiento automático
> Si la branch remota no existe localmente todavía, Git la crea y configura el tracking automáticamente al hacer `git worktree add` desde `origin/nombre-branch`.

> Todos los worktrees comparten el mismo `.git` — es el mismo repositorio, no una copia.

---

### Claude --worktree

> [!warning] Limitación importante
> `claude --worktree` crea un worktree aislado automáticamente, pero **no acepta flags adicionales** como `--branch` o `--base`. Para control total sobre el nombre de la branch, la base de origen, o trabajar con branches remotas existentes, usa **git worktree directamente** (ver sección anterior) y luego lanza `claude` dentro del worktree.

```bash
# Claude crea un worktree aislado con nombre automático y trabaja dentro de él
claude --worktree
```

```mermaid
sequenceDiagram
    actor Dev
    participant CC as Claude Code
    participant WT as Worktree aislado
    participant Main as Tu branch actual

    Dev->>CC: claude --worktree "implementa el módulo de pagos"
    CC->>WT: Crea worktree en branch nueva (nombre automático)
    CC->>WT: Trabaja, edita, corre tests
    Note over Main: Sin interrupciones
    CC->>Dev: "Listo — revisa los cambios en el worktree"
    Dev->>Main: Merge cuando estés conforme
```

Claude genera el nombre de branch automáticamente a partir de tu instrucción:

| Instrucción | Branch generada |
|-------------|-----------------|
| `"agrega autenticacion con JWT"` | `feature/add-jwt-authentication` |
| `"fix bug en el formulario de login"` | `fix/login-form-bug` |
| `"refactor modulo de pagos"` | `refactor/payments-module` |

Si necesitas más control (nombre de branch, base específica, branch remota existente), usá **git worktree** directamente y luego abrí Claude dentro:

```bash
# Control total: worktree desde develop con nombre específico
git fetch origin
git worktree add ../mi-proyecto-pagos -b feature/payments-module origin/develop

# Abrir Claude Code dentro del worktree
cd ../mi-proyecto-pagos && claude
```

### Finalizar y abrir un PR

Cuando Claude termina, el worktree queda en su propia branch lista para revisar e integrar:

```bash
# 1. Revisar los cambios antes de subir
git diff main..feature/add-jwt-authentication

# 2. Pushear la branch del worktree al remoto
git -C ../mi-proyecto-auth push origin feature/add-jwt-authentication

# 3. Abrir el PR hacia la branch de origen con gh CLI
gh pr create \
  --head feature/add-jwt-authentication \
  --base main \
  --title "feat: add JWT authentication" \
  --body "Implementado por Claude Code en worktree aislado."

# 4. Una vez mergeado, limpiar el worktree local
git worktree remove ../mi-proyecto-auth
```

> [!tip] Pídele a Claude que abra el PR
> Si usas `gh` CLI, puedes pedirle directamente a Claude: `"abre un PR de esta branch hacia main con título y descripción"` — lo hace solo desde dentro del worktree.

### ¿Cuándo usarlo?

| Situación | Sin worktree | Con --worktree |
|-----------|-------------|----------------|
| Claude trabaja en una tarea larga | Bloquea tu branch | Trabaja en paralelo |
| Quieres revisar los cambios antes de integrarlos | Git diff sobre tu trabajo | Branch separada, PR limpia |
| Tarea riesgosa o experimental | Afecta tu código directamente | Totalmente aislada |

---

## 10. Plugins — extender Claude con herramientas del equipo

Los **plugins** son paquetes de skills, MCPs y configuraciones empaquetados y distribuidos como unidad. En lugar de configurar cada herramienta por separado, un plugin agrupa todo lo necesario para un flujo de trabajo específico y se instala con un solo comando.

```mermaid
flowchart LR
    P["Plugin\n(skills + MCPs + config)"] --> A[Claude Code]
    A --> B[Flujo de trabajo listo para usar]

    style P fill:#e0e7ff,stroke:#4338ca
    style B fill:#d1fae5,stroke:#059669
```

### Marketplace de plugins en Meli

MercadoLibre mantiene un marketplace interno de plugins de Claude Code donde los equipos publican y comparten herramientas propias:

| Marketplace | Descripción |
|-------------|-------------|
| [fury_meli-claude-marketplace](https://github.com/melisource/fury_meli-claude-marketplace) | Marketplace principal de Meli — plugins generales para equipos de desarrollo |
| [fury_cx-plugins-marketplace](https://github.com/melisource/fury_cx-plugins-marketplace) | Fork del equipo CX-IT — plugins orientados a Customer Experience |
| [fury_crm-fe-core-claude-marketplace](https://github.com/melisource/fury_crm-fe-core-claude-marketplace) | Fork del equipo CRM Frontend Core — plugins especializados para ese contexto |

> [!tip] Empieza por el marketplace de tu equipo
> Si trabajas en CX o CRM, el fork de tu equipo probablemente ya tiene plugins adaptados a sus flujos y convenciones. El marketplace principal tiene los plugins transversales compartidos por toda la organización.

---

## 11. Recursos para seguir aprendiendo

- [Documentación oficial de Claude Code](https://docs.anthropic.com/claude-code)
- [Anthropic Cookbook](https://github.com/anthropics/anthropic-cookbook) — ejemplos prácticos con la API
- [Model Context Protocol (MCP)](https://modelcontextprotocol.io) — cómo conectar Claude con tus herramientas
- [Prompt engineering guide](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview) — cómo escribir mejores prompts
- [Tiktokenizer](https://tiktokenizer.vercel.app/) — explorar tokens en vivo
