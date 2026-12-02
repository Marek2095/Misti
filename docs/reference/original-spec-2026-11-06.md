# JARVIS — Especificación de arquitectura y diagnóstico técnico

**Versión:** Beta 1 — definición funcional y arquitectura propuesta  
**Fecha de consolidación:** 6 de noviembre de 2026  
**Estado:** Diseño conceptual; sin implementación ni benchmarks propios todavía  
**Propósito de este archivo:** Entregar el contexto íntegro de lo conversado a otro modelo (por ejemplo, Claude) para obtener un diagnóstico técnico, identificar riesgos y aterrizar un plan ejecutable.

> **Importante:** Las tecnologías, cifras, velocidades, precios y capacidades de modelos mencionadas abajo constituyen propuestas o información discutida, **no resultados verificados en el hardware del proyecto**. El diagnóstico debe verificar vigencia, licencias, compatibilidad, benchmarks, disponibilidad y requisitos exactos antes de recomendar compras o desarrollo.

---

## 1. Visión del producto

Crear **JARVIS**, un asistente personal multimodal orientado a productividad y desarrollo de software, inspirado en el asistente de Iron Man, pero diseñado como un sistema realista y controlable.

Debe poder:

- Recibir órdenes habladas en español, responder con voz y ofrecer interfaces visuales.
- Organizar proyectos, tareas, recordatorios, notas y rutinas de trabajo.
- Conocer los repositorios de software **explícitamente autorizados** dentro de rutas del Mac.
- Consultar proyectos, identificar tecnologías, leer y analizar código.
- Con autorización, **implementar funcionalidades**, modificar código, ejecutar pruebas, presentar diffs y preparar cambios para revisión.
- Funcionar con **IA local por defecto** (sin transmitir contenido a proveedores externos en operaciones locales).
- Delegar tareas avanzadas opcionalmente a agentes externos, como **Claude Code**, con controles de privacidad, permisos y costos.
- Ser accesible desde un **Mac**, una **Raspberry Pi** y una **app móvil Android/iPhone**.
- Permitir órdenes desde fuera de casa: el Mac mini estará encendido y ejecutará las operaciones recibidas desde el celular de forma segura.
- Mantener estado persistente y sincronizar una Raspberry que haya sido desconectada o apagada, sin perder las actualizaciones realizadas en los proyectos durante su ausencia.

La aspiración es **un orquestador de herramientas y agentes**, no simplemente un chatbot conectado a un micrófono.

### Ejemplos de interacción

- «Buenos días, Jarvis. ¿Qué tenemos pendiente hoy?»
- «Crea una tarea para revisar el backend mañana».
- «Archiva el proyecto de pruebas».
- «Abre PixelArt en VS Code».
- «Inicia el backend del proyecto registrado».
- «Analiza la estructura del proyecto».
- «Implementa una exportación de usuarios a Excel».
- «Usa Claude Code para implementar esa feature; muéstrame los cambios antes de aplicarlos».
- Desde datos móviles, fuera de casa: «Jarvis, abre el proyecto X en mi Mac».

**Semántica preliminar:**

- **Archivar un proyecto** significa inicialmente cambiar su estado en el catálogo, **sin borrar, mover ni comprimir archivos**. Acciones físicas adicionales necesitarían habilidades y confirmación específicas.
- **Abrir un proyecto** significa inicialmente lanzar el repositorio o workspace en VS Code en el Mac. **No implica visualizar VS Code en el celular**.

---

## 2. Alcance de Beta 1 y visión futura

### Beta 1 — objetivo mínimo que debe probarse

1. Un **catálogo explícito** de proyectos permitidos y sus rutas en el Mac.
2. Un servicio principal persistente en la Mac mini, con API local y autenticación.
3. Una **app móvil** que se conecte desde una red externa, permita pulsar para hablar y reciba una respuesta textual/por voz.
4. Reconocimiento de voz en español e interpretación local de una orden sencilla.
5. Ejecución segura sobre un proyecto autorizado, con mínimo dos acciones:
   - `projects.list` / `projects.get`
   - `projects.open` (abrir en VS Code)
   - `projects.archive` (archivado lógico, con confirmación), si entra en el alcance del primer incremento.
6. Registro de auditoría: quién solicitó qué, sobre cuál proyecto, qué se autorizó y el resultado.
7. Comprobación de conectividad y recuperación básica si el Mac o el servicio estuvo desconectado.

**Escenario de aceptación prioritario:** el usuario está fuera de casa, conectado por datos móviles; habla en la app, JARVIS interpreta «abre el proyecto X», verifica el catálogo y los permisos, abre ese workspace en el Mac encendido, registra el evento y confirma la acción al celular.

### Expansión posterior

- Raspberry Pi como terminal de voz y **nodo inteligente con memoria local**, no solo un micrófono.
- Replicación y sincronización de tareas/notas/estado entre Raspberry y Mac.
- Modelo pequeño ejecutado en Raspberry cuando el Mac no esté disponible.
- Agente local de programación con lectura, edición, comandos, tests y Git bajo aislamiento.
- Integración optativa con Claude Code y otros agentes externos.
- Varias Raspberry, sensores, automatización GPIO/domótica, cámara, dispositivos externos.
- Activación por wake word en móvil cuando los sistemas operativos y sus restricciones lo permitan.

### Fuera del alcance inicial

- Control arbitrario sin restricciones de toda la computadora.
- Acceso remoto al escritorio completo o streaming de VS Code en móvil.
- Entrenamiento desde cero de un LLM propio.
- Programación autónoma desatendida con permisos ilimitados.
- Despliegues automáticos a producción, borrados permanentes, administración del sistema o publicación de código sin aprobación.

---

## 3. Hardware previsto, presupuesto y limitaciones

### Mac mini — máquina principal

El usuario planea comprar un **Mac mini con chip M6, CPU de 12 núcleos, GPU de 12 núcleos y memoria unificada**, en una configuración económica:

- **Objetivo de compra:** 16 GB de memoria unificada + **256 GB SSD interno**.
- **Alternativa discutida:** 24 GB (+USD 200 sobre la variante base indicada); 32 GB como mejora más cara.
- **Conectividad:** Ethernet 2.5 GbE en la configuración mostrada; puertos USB-C/Thunderbolt.
- **Precio en la configuración que el usuario copió:** la página indicaba *desde USD 899* para el chip M6, pero el **resumen de la selección mostraba 24 GB, 256 GB y USD 1,099**. **Verificar la selección real antes de comprar:** la intención expresada es 16 GB, no 24 GB.
- **Almacenamiento externo futuro:** SSD de **1 TB** para modelos, repositorios, índices y workspaces; se prioriza esta opción antes que pagar por un SSD interno grande.
- El Mac permanecería **encendido en casa** para atender pedidos remotos, incluso si el usuario sale con el celular.

**Restricción principal:** 16 GB de memoria unificada se comparten entre macOS, GPU/Metal, modelo local, herramientas de desarrollo, compiladores y servicios. El SSD externo **amplía espacio, no RAM**. Swap no debe considerarse equivalente a ejecutar modelos grandes cómodamente.

### Raspberry Pi — nodo secundario

- Modelo preliminar recomendado: **Raspberry Pi 5 con 8 GB de RAM**; la de 16 GB no se considera necesaria de entrada.
- Soporte de Linux ARM64, conectividad Ethernet/Wi-Fi/Bluetooth, GPIO, USB.
- Requiere micrófono USB o arreglo de micrófonos, altavoz, fuente, refrigeración y almacenamiento confiable (microSD o SSD según necesidades).
- Debe poder apagarse/desconectarse, reiniciarse y **reconectarse sin perder consistencia**.
- Puede servir como terminal hablada y también ejecutar tareas locales, caché SQLite, reglas, automatizaciones y posiblemente un LLM pequeño.
- **No se presupone que pueda ejecutar eficientemente modelos de programación grandes.**
- Acelerador Hailo / AI HAT+ 2: posibilidad futura a evaluar con benchmarks compatibles. **No comprar por TOPS anunciados sin validar latencia de generación de texto y compatibilidad de modelos**.

### Celular

- Aplicación en **Android e iOS**, inicialmente propuesta en **Flutter**.
- Captura de voz mediante pulsación; reproducción de respuesta, estado del Mac, proyectos y confirmaciones.
- Conexión por internet móvil o Wi-Fi externo al Mac que queda en casa.
- La IA principal **no tiene que ejecutarse en el celular**.

---

## 4. Arquitectura conceptual distribuida

```text
                  EN CUALQUIER LUGAR
              ┌────────────────────────┐
              │ App móvil (Flutter)    │
              │ Micrófono, TTS/UI      │
              │ Proyectos y permisos   │
              └───────────┬────────────┘
                          │
                   Internet / VPN
                  Cifrado y autent.
                          │
  EN CASA                 ▼
┌──────────────────────────────────────────────────────────┐
│ Mac mini M6 — JARVIS Core                                │
│                                                          │
│ Rust: API / autenticación / políticas / orquestación     │
│ Catálogo de proyectos y tareas                           │
│ DB principal (SQLite en MVP; evaluar PostgreSQL después) │
│ Modelo(s) locales: Ollama / llama.cpp / MLX (evaluar)     │
│ STT: Whisper / whisper.cpp; TTS: Piper u otro             │
│ Registro de habilidades + motor de ejecución             │
│ Auditoría, jobs, cola y estados                           │
│                                                          │
│ Agente de programación local + Git + ejecutor aislado    │
│ Adaptador opcional Claude Code / agentes externos         │
└───────────┬──────────────────────────┬───────────────────┘
            │                          │
        LAN/VPN                     Recursos locales
            │                          │
            ▼                          ▼
┌────────────────────────┐    ┌───────────────────────────┐
│ Raspberry Pi            │    │ Catálogo autorizado        │
│ Wake word / audio       │    │ ~/JARVIS/Proyectos/...     │
│ IA pequeña opcional     │    │ Git/repositorios/worktrees│
│ SQLite + sincronización │    │ VS Code / Node / Flutter   │
│ Automatizaciones       │    │ Ejecución y pruebas        │
└────────────────────────┘    └───────────────────────────┘
```

### Principios arquitectónicos

- **Un núcleo central** mantiene la autoridad sobre proyectos y operaciones del Mac.
- **Varios clientes**: desktop, Raspberry y móvil; no se duplica el motor principal en cada uno.
- Raspberry puede operar en modo degradado con sus datos y capacidades locales.
- **Offline-first acotado:** operaciones realmente locales funcionan sin internet; acceso desde fuera de casa necesita conectividad en ambos extremos.
- Los agentes y proveedores LLM deben ser **reemplazables** mediante una interfaz común.
- Las capacidades del sistema no dependen de que un modelo “prometa” actuar bien: el software verifica permisos, entradas, consecuencias y resultados.

### Punto que necesita diseño posterior

La idea previa fue usar **Rust como servicio principal**; API HTTP + WebSocket es una primera alternativa. Hace falta decidir puertos, transporte de audio, streaming de respuestas, reintentos, acceso local/remoto y esquema de mensajes.

---

## 5. Plataforma de software y lenguajes propuestos

| Capa | Alternativa preferida | Motivo / consideración |
|---|---|---|
| Núcleo y coordinación | **Rust** | Binario nativo, bajo overhead, control de permisos y procesos. |
| Inferencia local | **llama.cpp (C/C++)**, Ollama como envoltorio inicial, **MLX** para evaluación en Apple Silicon | No desarrollar un motor de inferencia desde cero. Medir Metal y consumo real. |
| Voz a texto | **whisper.cpp** u otra alternativa STT offline | Audio en español, ejecución local. |
| Síntesis de voz | **Piper TTS** u otra voz española local | Respuesta sin depender de servicios de terceros. |
| Wake word | openWakeWord / Porcupine / detector equivalente | Probar robustez de «Jarvis» en español, falsos positivos y CPU. |
| Aplicación de escritorio | **Tauri + React + TypeScript** | Interfaz cruzada con WebView nativa y backend Rust. |
| Aplicación móvil | **Flutter** | Android e iOS con base de código compartida. |
| Base de datos local | **SQLite** | Catálogo, tareas, eventos, caché; evitar sobreingeniería al inicio. |
| Agente de programación | OpenCode / Aider / motor propio con herramientas | Evaluar integración por proceso/API y control externo de permisos. |
| Agente externo opcional | Claude Code CLI / integración oficial permitida / API | Delegación autorizada, privacidad y consumo externo. |
| Red remota | **Tailscale** como primera opción | VPN privada, sin exponer el puerto de la API al internet público. |

**Java no es la opción preferida para el núcleo** de bajo consumo, aunque se puede usar como toolchain para proyectos que lo requieran. El lenguaje del producto no limita los lenguajes que el agente puede analizar o compilar.

---

## 6. Modelos de IA locales — candidatos, no selección cerrada

### Para Mac mini M6 con 16 GB

| Modelo considerado | Rol propuesto | Observaciones |
|---|---|---|
| **Qwen3.5 4B** | Asistente diario e interpretación de solicitudes | Ligero comparado con modelos mayores. Evaluar calidad del español y uso de herramientas. |
| **Qwen3.5 9B** | Conversación y razonamiento más complejo | Potencial opción única; requiere medir RAM y ventana de contexto. |
| **Qwen2.5-Coder 7B** | Programación local de alcance acotado | Primer candidato para agente de código económico. |
| **DeepSeek-R1 Distill 7B/8B** | Razonamiento local alternativo | Comparar rapidez, capacidad de herramientas y robustez en español. |
| **Qwen3-Coder 30B** | Agente de programación más grande | No se considera adecuado para 16 GB con herramientas y macOS en paralelo. |
| **gpt-oss 20B** | Alternativa de razonamiento/agentes | Evaluar solo si caben pesos, contexto y herramientas; no asumir rendimiento suficiente. |

### Para Raspberry Pi 5 (8 GB)

| Modelo considerado | Función experimental | Advertencia |
|---|---|---|
| **DeepSeek-R1-Distill 1.5B** | Comprensión/respuestas básicas, razonamiento sencillo | No esperar calidad de programación compleja. |
| **Qwen3 0.6B / 1.7B** | Clasificación de intenciones y consultas breves | Probar tool calling, latencia y español. |
| **Gemma 3 1B** | Alternativa pequeña | Evaluar precisión y licencia. |
| **Qwen3.5 2B** | Alternativa más reciente de tamaño reducido | Verificar compatibilidad con ARM64/runner y consumo real. |

### Estrategia de inferencia

1. **Comandos deterministas** para funciones frecuentes cuando sea posible, sin invocar un LLM.
2. Un modelo ligero para interpretar solicitudes conversacionales.
3. Modelo más capaz en el Mac para análisis y desarrollo, cuando haga falta.
4. Delegación opcional a Claude Code u otro agente externo para tareas grandes.
5. **Evitar cargar varios LLM grandes a la vez**; descargar modelos tras inactividad, y reservar memoria para macOS y builds.
6. Limitar y medir la ventana de contexto; preferir búsqueda/indexación de código relevante en lugar de introducir un repositorio completo en el prompt.

**Criterios de decisión:** latencia hasta primer token, tokens/s, RAM y swap reales, precisión del comando (especialmente en español), obediencia a estructuras JSON/schema, uso correcto de herramientas, no ejecución de órdenes peligrosas y resultados en tareas de código.

**No asumir que “DeepSeek” es un solo modelo.** DeepSeek-R1 completo y versiones Distill de 1.5B/7B/etc. tienen requerimientos radicalmente diferentes. Tampoco confundir modelos abiertos de pesos con licencias y condiciones uniformes: se debe revisar cada licencia concreta.

---

## 7. Función ampliada de la Raspberry Pi

La Raspberry **no debe quedar reducida a micrófono/altavoz**. Responsabilidades propuestas:

1. **Terminal de voz:** wake word, captura y reproducción de audio; STT/TTS parcial o completo cuando la capacidad lo permita.
2. **Cerebro secundario:** modelo pequeño para consultas básicas cuando el Mac no esté conectado.
3. **Memoria persistente:** SQLite para notas, tareas, últimas versiones y estados de sincronización.
4. **Cola de órdenes offline:** solicitudes registradas para validación y entrega posterior, no ejecución automática sin revisión en caso de acciones sensibles.
5. **Automatizaciones y dispositivos físicos:** GPIO, Bluetooth, sensores, indicadores LED u otros periféricos futuros.
6. **Sincronizador:** ponerse al día con cambios hechos desde desktop/móvil en el servidor principal.

### Tres estados operativos

- **Conectada al Mac:** acceso al catálogo completo y al motor principal.
- **Aislada pero encendida:** solo opera sobre funciones realmente locales y datos en caché; informa que la información puede estar desactualizada.
- **Reconectando:** autenticación mutua, recuperación incremental de cambios, conciliación de operaciones pendientes, errores y conflictos visibles.

### Sincronización: requisitos mínimos

- Base principal en Mac y réplica **parcial**, no espejo total de archivos pesados, en Raspberry.
- Identificadores de operación únicos e **idempotencia** para evitar dobles ejecuciones.
- Registro de cambios versionado / cursor de sincronización.
- Reintentos con backoff y validación de permisos **en el momento de ejecutar**, no solo cuando se grabó la orden.
- Resolución explícita de conflictos cuando ambas partes cambien la misma entidad.
- La Pi puede **apagarse sin perder operaciones persistidas**, siempre que no se corte corriente durante una escritura no confirmada; evaluar alimentación y almacenamiento fiables.
- Separar sincronización de metadatos y tareas de sincronización de archivos/repositories Git.

### Limitaciones

- Si está completamente apagada, no escucha ni opera.
- Una Pi desconectada del Mac no puede abrir VS Code, compilar en la Mac ni leer archivos que solo existen en ella.
- Un HAT de IA no se compra hasta verificar compatibilidad y rendimiento real. TOPS no es sinónimo de tokens/s.

---

## 8. Catálogo y permisos de proyectos

Se eligió **catálogo explícito**, no descubrimiento indiscriminado de todo el disco.

### Ejemplo de catálogo

```yaml
projects:
  - id: pixelart
    name: PixelArt
    root: /Volumes/JARVIS-SSD/projects/pixelart
    technology: [nextjs, nestjs, postgresql]
    permissions:
      read: true
      plan: true
      edit_in_isolated_workspace: true
      run_tests: true
      commit_or_merge: require_approval
      network: require_approval
      deploy: false
    ai_policy: hybrid_confirm
    archived: false
```

Esta estructura es **un ejemplo conceptual, no un esquema validado o definitivo**.

### Registro de un proyecto

- El usuario selecciona una carpeta permitida.
- El servidor verifica ruta real/canónica, propiedad, permisos, enlaces simbólicos y alcance.
- Se inspeccionan descriptores (`package.json`, `pubspec.yaml`, `pyproject.toml`, `.git`, etc.).
- Se genera metadato: nombre, stack, directorio raíz, repositorio Git, estado y permisos.
- El servidor mantiene un identificador estable independiente del nombre o ruta de la carpeta.
- Detectar cambios de archivos o estado no implica autorizar automáticamente nuevas carpetas fuera del catálogo.

### Semántica de acciones

| Habilidad | Efecto esperado | Política inicial |
|---|---|---|
| `projects.list` | Consultar catálogo | Permitida en sesión autenticada |
| `projects.open` | Abrir workspace en VS Code del Mac | Permitida solo para proyectos autorizados |
| `projects.archive` | Marcar como archivado en BD | Confirmación expresa |
| `tasks.create` | Crear tarea | Permitida según perfil |
| `tasks.list_today` | Consultar pendientes | Permitida |
| `workspace.analyze` | Leer repo y generar análisis | Solo carpeta del proyecto |
| `workspace.run_tests` | Ejecutar pruebas en entorno aislado | Permitida para perfiles preaprobados |
| `workspace.implement_feature` | Editar copia y generar diff | Requiere permiso de agente |
| `workspace.apply_changes` | Aplicar cambios al repositorio origen | Aprobación expresa |
| `workspace.deploy` | Publicación/despliegue | **Deshabilitada por defecto** |

---

## 9. Agente de programación: capacidad esperada

JARVIS debe poder hacer algo más avanzado que generar código como texto. Se busca un **agente ejecutor**:

1. Localizar el proyecto autorizado.
2. Investigar la arquitectura y dependencias.
3. Proponer un plan de implementación.
4. Crear una copia o **Git worktree** para aislar cambios.
5. Editar archivos dentro del alcance.
6. Ejecutar comandos permitidos, instalación de dependencias si se autoriza y pruebas.
7. Leer errores, realizar correcciones y repetir de manera acotada.
8. Generar resumen, métricas, diff y resultados de tests.
9. Solicitar aprobación **antes de aplicar al repo principal**, hacer push o desplegar.

### Herramientas evaluadas conceptualmente

- **OpenCode**: candidato para un agente programador con herramientas y proveedores LLM locales.
- **Aider**: alternativa de edición asistida por terminal y Git.
- **OpenHands**: alternativa para ejecución de agentes con entornos separados.
- **Motor propio en Rust**: deseable como capa de permisos y orquestación, pero no es necesario reimplementar todas las funciones de edición y tool calling desde cero.

La selección real requiere pruebas de integración, restricciones de permisos, interfaz programática estable y compatibilidad con modelos locales.

### Consideraciones de seguridad críticas

- **Git worktrees no son un sandbox de seguridad.** Un agente con acceso indiscriminado al sistema puede leer o borrar otros archivos aunque trabaje en un worktree.
- Separar procesos de confianza y ejecutores. Para tareas Linux, evaluar contenedor o VM restringida, **sin montar todo el HOME**, sin credenciales y sin socket Docker del host.
- Para compilación iOS/Xcode u otras tareas nativas de macOS, se necesita una estrategia propia de aislamiento: el contenedor Linux no sustituye herramientas de macOS.
- Controlar accesos a red, filesystem, CPU, RAM, tiempo, subprocessos y salida.
- Prevenir path traversal, enlaces simbólicos fuera de la raíz, uso de `sudo` y acceso a `.env`, tokens o SSH keys.
- El modelo **nunca** debe tener el privilegio de habilitarse a sí mismo una nueva herramienta.
- Auditar entrada, política aplicada, comando real, resultado y diffs.

---

## 10. Delegación a Claude Code y otros agentes

**Necesidad:** una orden como «implementa esta feature» podría gestionarse en local, o delegarse a **Claude Code instalado en la Mac** cuando la complejidad lo justifique y el usuario lo autorice.

### Integración inicial propuesta

- Adaptador Rust que invoque el **CLI oficial de Claude Code** como subproceso, en el directorio de una copia de trabajo autorizada.
- Envío de una instrucción estructurada, recepción de salida JSON o JSON en streaming cuando la versión instalada lo permita.
- Separar **planificación** de **ejecución con permisos de edición**.
- Registrar estado de la tarea, costos/consumo si están disponibles, errores y resultados.
- Permitir seguimiento desde app móvil o Raspberry.

Ejemplo *ilustrativo* de una consulta no modificadora (verificar sintaxis contra documentación del CLI instalado):

```bash
claude -p "Analiza el proyecto y propone un plan. No modifiques archivos." \
  --permission-mode plan \
  --output-format json
```

### Reglas de integración

- La decisión de usar IA externa debe respetar una política por proyecto: `local_only`, `hybrid_confirm`, `cloud_allowed_with_limits`.
- Enviar únicamente el contexto necesario; por defecto excluir secretos y datos sensibles.
- Confirmación explícita antes de permitir transmisión de código de un proyecto híbrido.
- **Revisar las condiciones de Anthropic**: el uso programático personal del CLI oficial y la creación/distribución de un producto mediante API/SDK pueden estar sujetos a modalidades de autenticación y uso distintas.
- No diseñar el sistema de modo que requiera automatizar fraudulentamente autenticaciones ni eludir límites del proveedor.
- Los costos, límites de sesión y disponibilidad del proveedor deben ser observables.
- Claude Code se considera **adaptador opcional**, nunca autoridad de permisos ni núcleo de JARVIS.

**Importante:** que el razonamiento remoto se ejecute en la nube reduce la necesidad de cargar un LLM de código gigante en la Mac, pero **las pruebas, build, Docker, Node.js, Flutter y herramientas locales siguen consumiendo RAM/CPU**.

---

## 11. Móvil y conexión remota

### Caso de uso prioritario

El usuario sale de casa. La Mac mini queda encendida y el servicio JARVIS está activo. Abre la aplicación móvil, pulsa micrófono y ordena: «Archiva el proyecto X», «Abre Y» o «¿Cómo va la feature?». JARVIS ejecuta en la Mac si corresponde y confirma por voz.

### Arquitectura propuesta

- App Flutter Android/iPhone.
- La app se conecta al servidor de JARVIS en Mac mediante **red privada cifrada (por ejemplo Tailscale)**.
- API autentica **usuario y dispositivo** y valida permisos de cada operación.
- No abrir puertos del servidor directamente en el router ni publicar un endpoint inseguro.
- Capturar voz en celular; transmitir audio de forma protegida al servidor para STT local, o considerar STT del móvil según privacidad, batería y experiencia de uso.
- Síntesis de voz local al Mac o al móvil según la decisión de diseño; preferir una ruta clara y medible.
- Devolver respuesta textual y audio; indicador de estado, historial y confirmaciones.
- Activación inicial **push-to-talk**: el wake word continuo en segundo plano del móvil requiere investigación de permisos iOS/Android y batería.

### Requisitos del host

- Mac encendida y servicio activo; prevenir suspensión del host que impida recibir órdenes.
- Arranque del servicio al iniciar el sistema/boot, recuperación de fallos y logs persistentes.
- Verificar que el SSD externo con proyectos/modelos esté montado antes de iniciar tareas dependientes de él.
- Confirmar que las órdenes de interfaz gráfica (por ejemplo abrir VS Code) funcionen **en una sesión de usuario macOS activa**; un servicio ejecutado sin sesión GUI puede tener restricciones.

### Protección si el celular se pierde

- Registro/revocación de dispositivo.
- Autenticación fuerte y sesión caducable.
- Permisos por acción y confirmaciones sensibles.
- Auditoría, rate limiting y bloqueo ante abuso.
- No confiar solamente en el hecho de estar conectado a la VPN.

---

## 12. Política de autorización y privacidad

| Nivel | Ejemplos | Comportamiento esperado |
|---|---|---|
| 1. Consulta | Leer catálogo, tareas, notas permitidas | Automático, tras autenticación |
| 2. Cambios reversibles | Crear tarea, editar nota, actualizar estado | Permitido según ámbito/perfil |
| 3. Sensibles | Archivar proyecto, modificar muchos archivos, aprobar patch | Confirmación explícita y auditoría |
| 4. Críticas | Borrar archivos, ejecutar comandos arbitrarios, elevar privilegios, enviar secretos | Bloqueadas inicialmente; habilitación granular por capacidad |

### Modo estrictamente local

Cuando esté habilitado:

- Ningún proveedor LLM remoto ni agente conectado a internet procesa el contenido.
- No se envía código, notas ni audio fuera de la red autorizada.
- Política aplicada por software y controles de red/sandbox, **no solo por prompt**.
- Si una tarea requiere una integración externa, se informa de la restricción y se propone una alternativa sin violarla.

### Separación entre orden hablada y operación efectiva

Una frase ambigua como «borra lo de ayer» **no se convierte directamente en un comando shell**. La IA genera una intención/estructura propuesta; el motor valida identidad, proyecto, parámetros, permisos, precondiciones y confirmaciones antes de ejecutar.

---

## 13. Datos, almacenamiento y sincronización

### Almacenamiento propuesto

**SSD interno Mac (256 GB):** macOS, binarios JARVIS, servicios esenciales, configuración y temporales de sistema.  
**SSD externo (1 TB):** pesos de modelos descargados, repositorios, índices, copias de trabajo, archivos grandes, eventualmente backups operativos (que **no sustituyen una copia de seguridad independiente**).

Ejemplo conceptual:

```text
/Volumes/JARVIS-SSD/
├── models/
├── projects/
├── indexes/
├── workspaces/
└── archives/
```

Los modelos en Ollama podrían redirigirse a un directorio del SSD externo mediante configuración de almacenamiento (por ejemplo `OLLAMA_MODELS`, según versión).

### Datos de proyecto y sincronización

Entidades iniciales posibles:

- `devices`, `users`, `sessions`
- `projects`, `project_permissions`
- `tasks`, `notes`, `reminders`
- `commands`, `command_executions`, `jobs`, `job_events`
- `sync_cursors`, `change_log`, `offline_queue`
- `agents`, `model_profiles`, `project_ai_policies`

**No sincronizar Git automáticamente por el mecanismo de notas/tareas.** Los cambios al código siguen un flujo de control de versiones separado.

### Eventos y jobs largos

- Una tarea de programación **debe existir en la base de datos**, no solo en el proceso que contesta la solicitud HTTP.
- Estados sugeridos: `queued → running → awaiting_approval → completed` (más `failed`, `cancelled`, `paused`).
- Los clientes (móvil/Raspberry) pueden desconectarse sin cancelar automáticamente la tarea iniciada en Mac.
- Reconexión recupera estado mediante ID de job y secuencia de eventos.
- Distinguir *orden recibida*, *orden autorizada*, *operación ejecutada* y *resultado comprobado*.

---

## 14. Requisitos no funcionales propuestos

Estos son **objetivos de diseño por definir**, no métricas alcanzadas:

### Rendimiento

- Baja latencia de activación y respuesta para comandos comunes.
- Memoria de reposo controlada, con modelos descargados tras periodos de inactividad.
- Evitar cargas simultáneas de modelos grandes; planificar capacidad de builds/tests.
- Cotas de duración y recursos para agentes de código.
- Trazas para medir STT, inferencia, ejecución, TTS y tiempo total.

### Fiabilidad

- Recuperación automática del servicio central.
- Reconexión transparente del móvil y Raspberry.
- Idempotencia y protección ante duplicados.
- Persistencia de operaciones y resultados; cancelación segura.
- Modo degradado que informa claramente cuándo el Mac o su SSD no están disponibles.

### Seguridad

- Menor privilegio, permisos explícitos, autenticación mutua entre nodos, sin exponer servicios al internet abierto.
- Workspaces aislados y controles reales de filesystem/procesos/red.
- Auditoría inmutable o resistente a alteraciones.
- No almacenar secretos en prompts/logs; gestión de credenciales separada.
- Aprobación humana ante cambios críticos.

### Privacidad

- Procesamiento local por defecto.
- Políticas por proyecto para IA externa.
- Indicador visible cuando se delega a la nube.
- Control de retención de audio, transcripciones y logs.

### Experiencia

- Comandos en español.
- Respuesta de voz y respuesta textual coincidentes con el resultado real.
- Confirmaciones entendibles para acciones sensibles.
- Modo móvil push-to-talk inicialmente.
- Visibilidad del estado «Conectado», «Aislado», «Sincronizando» y estado de jobs.

---

## 15. Roadmap sugerido y criterios de aceptación

### Fase 0 — Investigación y benchmark (antes de comprar accesorios)

- Confirmar configuración exacta y disponibilidad del Mac mini elegido.
- Evaluar RAM real del sistema durante el uso habitual del desarrollador.
- Probar STT en español, TTS, modelos de 1B–9B en hardware disponible.
- Comparar llama.cpp/MLX/Ollama en Mac; `llama.cpp`/Ollama ARM64 en Pi.
- Medir precisión con un corpus de 30–50 órdenes reales y ambiguas.

**Salida:** matriz de selección de LLM, RAM, tiempos, errores, restricciones y presupuesto.

### Fase 1 — Beta 1: servidor + móvil + proyecto remoto

- Backend Rust con API, auth y SQLite.
- Catálogo autorizado de proyectos.
- Registrar/comprobar dispositivo móvil y comunicación VPN.
- Voz a texto local en Mac + intención de una acción tipada.
- Implementar `projects.list`, `projects.open`, `projects.archive` lógico (si se prioriza).
- Respuesta texto/audio y auditoría de cada acción.

**Aceptación:** desde datos móviles, abrir un proyecto en VS Code del Mac encendido y recibir confirmación real, sin que la app necesite acceso al filesystem del Mac.

### Fase 2 — Raspberry Pi autónoma/sincronizable

- Wake word y salida de audio; modelo local pequeño opcional.
- SQLite local, cola offline y versiones de sincronización.
- Prueba: desconectar la Pi, editar tareas en el Mac, reconectar y comprobar recuperación de cambios.
- Prueba de conflictos y duplicados; mensajes claros ante datos desactualizados.

### Fase 3 — Agente local de programación

- Analizador de repositorios y búsqueda selectiva de código.
- Ejecutor restringido y worktree aislado.
- Planificación, edición, ejecución de tests, diff y aprobación humana.
- Límites estrictos de RAM, procesos y tiempo.

### Fase 4 — Delegación opcional a Claude Code

- Adaptador CLI/SDK compatible y legalmente permitido.
- Aprobación de envío de contexto; política por proyecto.
- Jobs persistentes y seguimiento móvil/Raspberry.
- Medición de consumo, costos y errores; comparativa contra agente local.

### Fase 5 — Automatización expandida

- Sensores, GPIO, otras terminales de voz y habilidades extensibles.
- Herramientas adicionales y actualizaciones de modelos.

---

## 16. Riesgos prioritarios que el diagnóstico debe examinar

1. **Memoria unificada de 16 GB:** pesos, KV cache, macOS, Metal y compilaciones simultáneas.
2. **Disponibilidad real del Mac mini M6 y configuración exacta:** verificar documentación y selección de compra (hay una discrepancia entre intención de 16 GB y resumen copiado de 24 GB).
3. **Ejecutar IA de voz + IA conversacional + agente de programación** con consumo estable.
4. **Calidad de modelos pequeños:** JSON/tool calling, comprensión en español, instrucciones ambivalentes, alucinaciones y fiabilidad para operaciones.
5. **Seguridad del ejecutor de código:** límites concretos en macOS, procesos privilegiados y acceso a credenciales.
6. **Exposición de código a Claude:** política de proveedor, permisos, tratamiento de secretos y uso de API/CLI.
7. **Conexión remota:** VPN, NAT, reconexiones, latencia y revocación de un teléfono perdido.
8. **Acciones gráficas sobre macOS:** diferencia entre servicio de fondo y sesión de usuario abierta.
9. **Raspberry offline:** sincronización incremental, conflictos, datos obsoletos y operaciones que no deben reejecutarse.
10. **Costos y mantenimiento:** SSD externo, accesorios Pi, consumo eléctrico, modelos, servicios y compatibilidad futura.
11. **Espacio de 256 GB:** margen para swap, actualizaciones de macOS, Xcode si se usa, SDKs, cachés de compilación y contenedores.
12. **Licencias** de modelos, STT/TTS, agentes, componentes y posibilidad de distribuir JARVIS más adelante.

---

## 17. Decisiones tomadas frente a decisiones abiertas

### Decisiones acordadas conceptualmente

- Proyecto propio llamado **JARVIS**.
- Núcleo del sistema en **Mac mini encendida en casa**.
- Configuración objetivo económica: **16 GB de memoria y 256 GB internos**; futuro SSD externo **1 TB**.
- **Raspberry Pi con rol significativo**: voz, automatizaciones, memoria y posible IA pequeña, sincronizable tras desconexión.
- **App móvil** para uso remoto por voz desde fuera de casa.
- **Catálogo explícito** de proyectos/rutas autorizadas en lugar de escaneo indiscriminado del equipo.
- **IA local por defecto**, con agentes externos opcionales y controlados.
- **Rust** como opción preferida para el núcleo; C/C++ para inferencia/voz; Tauri desktop y Flutter mobile como propuestas.
- **Aprobación humana** para modificaciones de alto impacto y políticas granulares por proyecto.
- Beta 1 enfocada en el flujo real móvil → Mac → acción → respuesta.

### Preguntas abiertas (sin cerrar)

- ¿Qué compra exacta se confirma, 16 GB o 24 GB, y qué presupuesto incluye accesorios Raspberry?
- ¿Mac mini funcionará como servidor 24/7 con sesión de escritorio activa o también como servicio/headless?
- ¿La base de datos central será SQLite suficiente durante Beta 1 o conviene PostgreSQL desde una fase posterior?
- ¿Se procesará STT en Mac, Raspberry, móvil o combinación adaptativa según conexión?
- ¿Qué TTS español tiene calidad y licencia aceptables?
- ¿Qué modelo es realmente más fiable para **comandos estructurados** en Raspberry y Mac?
- ¿El agente de programación local inicial será OpenCode, Aider o implementación propia con adaptadores?
- ¿Qué mecanismo de aislamiento eficaz utilizaremos en macOS para compilar código no confiable?
- ¿Cómo funcionarán las aprobaciones remotas si JARVIS se queda esperando y el usuario abandona la app?
- ¿Qué nivel de autonomía tendrá la Raspberry cuando no exista Mac disponible?
- ¿Qué sistema de sincronización y estrategia de resolución de conflictos es más simple y seguro?
- ¿Cómo se manejarán credenciales, actualizaciones, backups y recuperación ante fallos?
- ¿Qué proveedores externos serán admisibles y bajo qué límites de uso/costo por proyecto?

---

## 18. Solicitud de diagnóstico para Claude

> **Instrucciones para el modelo revisor:** actúa como arquitecto senior de sistemas, IA local, seguridad y agentes de código. Lee esta especificación y elabora un diagnóstico crítico. **No asumas que las propuestas son correctas**, ni inventes benchmarks o APIs. Distingue claramente hechos verificados, hipótesis y decisiones por validar. Considera que el presupuesto está ajustado y que la Mac objetivo es de 16 GB/256 GB, no una workstation grande.
>
> Entrega, en este orden:
>
> 1. **Resumen ejecutivo y veredicto de viabilidad** de Beta 1 con Mac mini M6 16 GB/256 GB y SSD externo posterior.
> 2. **Errores, contradicciones y supuestos peligrosos** de la arquitectura. Prioriza los que impedirían el MVP.
> 3. **Arquitectura recomendada** (incluye diagrama) y decisión concreta sobre qué ejecutar en Mac, Raspberry y móvil.
> 4. **Modelos locales recomendados** para voz, enrutamiento, conversación y programación, con tamaños, cuantizaciones, RAM pico *estimada* y contexto; explicita qué datos necesitas medir.
> 5. **Benchmark mínimo reproducible** para comparar DeepSeek Distill, Qwen y otras alternativas en español y tool calling.
> 6. **Diseño del motor de permisos**: esquema de capabilities, aislamiento, validación de rutas, confirmaciones, auditoría, secretos y prevención de prompt injection.
> 7. **Diseño de sincronización offline/online** Raspberry ↔ Mac, incluyendo event log, versiones, colas, conflictos e idempotencia.
> 8. **Diseño de ejecución de código** en una Mac de 16 GB: Git worktrees, sandbox realista de macOS, builds/tests, límites, cancelación, snapshots y aprobación de diffs.
> 9. **Evaluación técnica/legal de Claude Code** como agente externo: interfaz oficial, modo no interactivo, permisos, restricciones de autenticación y tratamiento de datos.
> 10. **Diseño de la API móvil y conexión remota segura** (por ejemplo Tailscale), incluyendo autenticación y recuperación ante desconexiones.
> 11. **Roadmap de Beta 1** con tareas concretas en orden de dependencia, entregables y criterios de aceptación verificables.
> 12. **Lista de compra mínima y alternativas**, señalando qué hardware NO comprar todavía.
> 13. **Tabla de riesgos** con probabilidad, impacto, mitigación y experimentos que los resuelvan.
> 14. **Recomendación final de stack**, justificando Rust vs alternativas y si simplificarías componentes inicialmente.
>
> Si detectas que Beta 1 incluye demasiado alcance, **propón un recorte del MVP** que preserve el caso de uso móvil remoto sobre proyectos de la Mac. Sé riguroso y evita recomendaciones genéricas.

---

## 19. Referencias técnicas de partida para contrastar

> Enlaces orientativos citados o asociados a herramientas mencionadas durante la conversación; **el diagnóstico debe consultar documentación actual y no tratar este listado como prueba de compatibilidad o rendimiento**.

- Raspberry Pi 5: https://www.raspberrypi.com/products/raspberry-pi-5/
- Raspberry Pi AI HAT: https://www.raspberrypi.com/products/ai-hat/
- llama.cpp: https://github.com/ggml-org/llama.cpp
- whisper.cpp: https://github.com/ggml-org/whisper.cpp
- Ollama: https://ollama.com/
- DeepSeek-R1 en Ollama: https://ollama.com/library/deepseek-r1
- Qwen en Ollama: https://ollama.com/search?q=qwen
- MLX: https://github.com/ml-explore/mlx
- Piper: https://github.com/OHF-Voice/piper1-gpl
- openWakeWord: https://github.com/dscripka/openWakeWord
- Tauri: https://v2.tauri.app/
- Flutter: https://flutter.dev/
- OpenCode: https://opencode.ai/
- Aider: https://aider.chat/
- OpenHands: https://www.all-hands.dev/
- Claude Code: https://code.claude.com/docs/
- Tailscale: https://tailscale.com/

---

**Fin del documento — JARVIS Beta 1.**
