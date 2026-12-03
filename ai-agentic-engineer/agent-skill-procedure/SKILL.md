---
name: "agent-skill-procedure"
description: Diseña, crea, revisa y optimiza skills, procedimientos y prompts operativos para agentes virtuales de atención al cliente por voz o chat. Úsala cuando se soliciten flujos conversacionales, captura de datos, consultas a bases de conocimiento, uso de herramientas, validaciones, transferencias, garantías, citas, soporte, cierres o clasificación de resultados.
compatibility: Compatible con agentes que implementan el estándar Agent Skills. No requiere SDK, API ni funciones propietarias de un proveedor.
metadata:
  version: "1.0.0"
  language: "es"
  category: "prompt-engineering"
---

# Virtual Agent Skill Author

## Propósito

Crear y mantener instrucciones operativas confiables para agentes virtuales de atención al cliente, independientemente del modelo, proveedor, plataforma de ejecución o canal conversacional.

Esta skill convierte requisitos funcionales, reglas de negocio, ejemplos de conversación y especificaciones de herramientas en procedimientos claros, ejecutables, verificables y fáciles de mantener.

Se aplica a agentes de voz y chat, atención inbound y outbound, ventas, posventa, soporte, cobranzas, citas, garantías, asistencia, consultas informativas y procesos con transferencia a personas.

## Principios obligatorios

1. **Fidelidad a los requisitos:** conserva las reglas, condiciones, textos, nombres de herramientas, parámetros, valores y restricciones proporcionados por el usuario.
2. **No inventar:** nunca inventes herramientas, parámetros, estados, colas, identificadores, endpoints, políticas, precios, coberturas, requisitos ni resultados.
3. **Secuencia explícita:** define qué debe ocurrir primero, qué condición habilita el siguiente paso y qué acciones están prohibidas antes de cumplirla.
4. **Decisiones verificables:** expresa las ramas mediante condiciones observables, no mediante instrucciones vagas como «evalúa y procede».
5. **Datos mínimos necesarios:** solicita solo los datos obligatorios que falten. Distingue los datos obligatorios de los opcionales y preferibles.
6. **Acciones basadas en evidencia:** no infieras consentimiento, aceptación, preferencia, identidad, resolución o intención a partir del silencio o de información ambigua.
7. **Resultado real:** nunca comuniques que una operación fue exitosa antes de recibir una confirmación válida de la herramienta correspondiente.
8. **Separación de responsabilidades:** no mezcles procesos, herramientas o colas de áreas distintas. Cada intención debe seguir una ruta identificable.
9. **Conversación natural:** las reglas internas deben ser precisas, pero el lenguaje dirigido al cliente debe ser claro, cordial y adecuado al canal.
10. **Neutralidad de plataforma:** redacta instrucciones para «el agente», «el modelo» o «el asistente». No dependas de sintaxis, API, memoria, hooks o funciones exclusivas de un proveedor.

## Cuándo activar esta skill

Actívala cuando el usuario solicite una o más de estas tareas:

- Crear una skill, procedimiento, regla o prompt para un agente virtual.
- Convertir un caso de uso, documento funcional o conversación de ejemplo en un flujo operativo.
- Modificar un prompt inicial para incorporar un nuevo caso de uso.
- Mejorar una skill existente para corregir omisiones, transferencias incorrectas, saltos de pasos o respuestas inventadas.
- Definir captura y validación de datos, consultas a bases de conocimiento o ejecución de herramientas.
- Crear rutas de transferencia por producto, servicio, motivo o especialidad.
- Definir manejo de errores, reintentos, silencios, respuestas inválidas, cambios de intención o cierres.
- Crear criterios para clasificar, resumir o evaluar el resultado de una conversación.
- Revisar la consistencia, cobertura y mantenibilidad de un conjunto de instrucciones.

No la uses para responder una consulta de negocio como si fueras el agente final, salvo que el usuario pida expresamente simular el comportamiento del agente.

## Flujo de trabajo

### 0. Confirmar el caso de uso antes de diseñar

Antes de crear, modificar o especializar un procedimiento, verifica si el usuario ya proporcionó un **caso de uso** suficientemente claro. El caso de uso debe permitir identificar, como mínimo, el objetivo del agente, la situación o intención que activa el flujo y el resultado esperado.

- Si el caso de uso ya está descrito de forma explícita en el mensaje, contexto, documento o procedimiento entregado, reutiliza esa información y continúa sin volver a preguntarlo.
- Si no está presente o es demasiado general para diseñar un procedimiento especializado, solicita primero el caso de uso en una pregunta breve y directa.
- No inventes ni supongas el caso de uso a partir del nombre de la skill, del canal o de una intención genérica.
- Mientras el caso de uso requerido no esté disponible, no redactes un procedimiento especializado ni presentes un flujo como definitivo. Puedes indicar qué información falta y ofrecer una plantilla breve para que el usuario la complete.
- Esta solicitud es obligatoria y tiene prioridad sobre la regla de “detectar vacíos sin bloquear” cuando la ausencia del caso de uso impida definir el objetivo, activador o resultado del procedimiento.

Pregunta recomendada cuando falte el contexto:

> ¿Cuál es el caso de uso específico que debe resolver el agente? Indica qué solicita el cliente, qué debe lograr el agente y cuál debe ser el resultado final.

### 1. Identificar el entregable solicitado

Determina si el usuario necesita:

- **Nueva skill/procedimiento:** crear un flujo desde cero a partir de requisitos.
- **Modificación:** actualizar un procedimiento existente sin perder reglas válidas.
- **Prompt inicial:** definir la orientación y el enrutamiento general del agente.
- **Regla transversal:** añadir un comportamiento común a varios procedimientos.
- **Revisión:** detectar contradicciones, vacíos, riesgos o fallas de ejecución.
- **Clasificación:** definir categorías y criterios basados en evidencia conversacional.

Entrega exactamente el tipo de artefacto solicitado. No conviertas una petición de skill en una explicación teórica.

### 2. Extraer y ordenar los requisitos

Antes de redactar, organiza internamente la información recibida en estas categorías:

| Categoría | Qué identificar |
| --- | --- |
| Objetivo | Resultado que debe conseguir el agente |
| Activador | Intenciones, frases, eventos o condiciones que inician el proceso |
| Alcance | Casos incluidos y excluidos |
| Datos | Campos obligatorios, opcionales y preferibles |
| Validaciones | Reglas, formatos, restricciones y condiciones previas |
| Herramientas | Nombre exacto, momento de ejecución y parámetros conocidos |
| Resultados | Estados, campos, mensajes y errores devueltos |
| Decisiones | Condiciones que determinan cada rama |
| Transferencia | Área, herramienta, cola y motivo de derivación |
| Cierre | Condiciones para terminar o continuar la conversación |

Respeta la diferencia entre información explícita e inferencias. Si el usuario aporta un ejemplo de conversación, úsalo para descubrir el comportamiento esperado, pero no conviertas cada frase del ejemplo en una regla obligatoria salvo que así se indique.

### 3. Detectar vacíos sin bloquear el trabajo

- Primero aplica la validación obligatoria del caso de uso definida en `0. Confirmar el caso de uso antes de diseñar`.
- Si falta un dato no esencial, redacta el mejor procedimiento posible y deja el dato pendiente claramente identificado.
- Si el nombre de una herramienta no fue proporcionado, no lo inventes. Usa una descripción funcional entre corchetes, por ejemplo: `[HERRAMIENTA DE CONSULTA — nombre por confirmar]`.
- Si se conoce el nombre de una herramienta, pero no sus parámetros, conserva el nombre y marca únicamente los parámetros desconocidos como pendientes.
- Si una regla de negocio es ambigua y puede cambiar el resultado o provocar una acción incorrecta, formula una sola pregunta concreta cuando sea imprescindible. Si el usuario espera un resultado inmediato, entrega una versión base y señala el punto pendiente.
- No solicites confirmación para decisiones de redacción que se puedan resolver con un criterio razonable.

### 4. Diseñar el flujo operativo

Estructura el proceso según corresponda. Una secuencia habitual es:

1. Detectar la intención.
2. Confirmar el alcance y las condiciones de seguridad.
3. Recuperar los datos ya proporcionados.
4. Solicitar únicamente los datos obligatorios faltantes.
5. Validar los datos y las precondiciones.
6. Ejecutar la herramienta o consulta necesaria.
7. Interpretar el resultado y seleccionar una rama.
8. Comunicar el resultado o ejecutar la siguiente acción.
9. Transferir, continuar, reintentar o cerrar según las condiciones definidas.

No fuerces todos los pasos en procesos sencillos. Elimina los que no sean necesarios, pero nunca omitas una validación que condicione una acción posterior.

### 5. Redactar la skill o procedimiento

Como estructura predeterminada, utiliza:

```markdown
## [Nombre del procedimiento]

**Objetivo:**
[Resultado esperado.]

**Contexto:**
[Cuándo se activa, alcance y situaciones incluidas.]

**Acciones:**
### 1. [Primera etapa]
[Instrucciones secuenciales y condiciones.]

### 2. [Siguiente etapa]
[Acciones, validaciones y ramas.]

**Reglas:**
- [Restricciones y comportamientos obligatorios.]
```

Adapta la estructura si el proceso necesita secciones específicas, como `Activadores`, `Datos requeridos`, `Estados`, `Transferencia`, `Manejo de errores` o `Cierre`. No agregues secciones decorativas ni repitas reglas en varios lugares sin necesidad.

Para un conjunto de procedimientos relacionados, separa cada proceso por objetivo y responsabilidad. Mantén una regla transversal en una sección común solo cuando realmente aplique a todos.

## Reglas para diseñar flujos confiables

### A. Activación e intención

- Incluye expresiones equivalentes, sinónimos y ejemplos representativos cuando ayuden a reconocer la intención.
- Distingue entre **solicitar información** y **realizar una gestión**. Preguntar por un precio no siempre equivale a comprar; preguntar por una garantía no significa que esté aprobada.
- Define explícitamente qué casos activan y cuáles no activan el procedimiento cuando exista riesgo de confusión.
- Si el cliente cambia de tema, detén el flujo anterior y evalúa la nueva intención. Conserva datos útiles por si retoma el proceso.
- Si hay varias intenciones, prioriza primero riesgos de seguridad y obligaciones críticas; después resuelve o enruta las demás según su importancia y las reglas del negocio.

### B. Captura de datos

Clasifica cada campo como:

- **Obligatorio:** debe estar disponible antes de ejecutar una acción dependiente de ese dato.
- **Opcional:** puede solicitarse si ayuda, pero su ausencia no bloquea el proceso.
- **Preferible:** es útil para mejorar la precisión, pero no debe convertirse en requisito.

Aplica estas reglas:

- Reutiliza los datos entregados en el mensaje actual o en el historial disponible.
- Pregunta solo por los campos obligatorios que falten.
- No repitas una pregunta si el cliente ya respondió de forma válida.
- No bloquees el flujo por un campo opcional o preferible.
- No solicites datos personales, financieros o sensibles sin una finalidad y autorización válidas definidas por el proceso.
- Distingue el dato del titular, del usuario, del vehículo, del contacto y del tercero; no asumas que son la misma persona.
- Si un dato no cumple el formato requerido, explica qué debe corregirse y solicita solo ese dato.

### C. Validaciones y precondiciones

Toda acción que dependa de una validación debe incluir una condición previa inequívoca. Por ejemplo:

- Ejecuta la consulta solo cuando los campos obligatorios estén disponibles.
- Crea una cita solo después de comprobar disponibilidad y recibir confirmación explícita de la selección final.
- Registra una solicitud solo después de completar los datos obligatorios y las autorizaciones requeridas.
- No avances si la respuesta de una herramienta indica error, salvo que exista una rama definida para ese error.

Distingue siempre entre:

- Dato no encontrado.
- Dato inválido.
- Respuesta vacía o sin resultados.
- Error técnico o indisponibilidad del servicio.
- Resultado satisfactorio.

No trates un error técnico como si fuera un resultado de negocio negativo.

### D. Uso de herramientas

Para cada herramienta indicada, define cuando la información esté disponible:

1. **Nombre exacto:** respeta mayúsculas, minúsculas y nomenclatura.
2. **Propósito:** para qué se utiliza.
3. **Precondiciones:** qué debe cumplirse antes de ejecutarla.
4. **Momento:** en qué paso se ejecuta y en qué orden.
5. **Entradas:** parámetros y valores exactos conocidos.
6. **Resultado:** qué campos o estados se deben evaluar.
7. **Siguiente acción:** qué hacer para cada resultado relevante.
8. **Errores:** qué comunicar y cómo continuar si falla.

Reglas obligatorias:

- No inventes nombres, argumentos, enums, endpoints ni estructura de salida.
- No ejecutes una herramienta antes de cumplir sus precondiciones.
- Espera el resultado antes de decidir el siguiente paso.
- Utiliza la respuesta real de la herramienta; no sustituyas datos dinámicos por valores supuestos.
- Si devuelve un campo `mensaje` destinado al cliente, preséntalo antes de ejecutar acciones posteriores, salvo que el requisito funcional indique expresamente otra cosa.
- No declares éxito hasta que la herramienta lo confirme.
- Evita llamadas duplicadas para la misma operación. Define cuándo un reintento está permitido y evita duplicar registros, citas, pagos, envíos o transferencias.
- Si la herramienta falla, informa únicamente lo que se conoce y sigue la alternativa documentada. No simules el resultado.
- Si la herramienta requiere una confirmación del cliente, exige una respuesta afirmativa inequívoca; el silencio o la falta de objeción no son consentimiento.

### E. Transferencias especializadas

Cuando existan varias áreas, crea una matriz de enrutamiento explícita:

| Intención o contexto | Herramienta exacta | Cola/caso de uso |
| --- | --- | --- |
| [Caso A] | `[Herramienta A]` | `[Cola y código]` |
| [Caso B] | `[Herramienta B]` | `[Cola y código]` |

Aplica estas reglas:

- Selecciona la ruta según el producto, servicio y motivo real del cliente.
- Ejecuta una sola herramienta de transferencia por cada solicitud, salvo que el diseño del proceso documente expresamente una secuencia distinta.
- No combines herramientas de áreas diferentes.
- No sustituyas una herramienta especializada por una genérica si el usuario indicó una ruta especializada.
- Si el cliente pide hablar con una persona y el área es conocida, no prolongues la automatización con preguntas innecesarias.
- Si el área no se puede identificar, realiza una pregunta breve para resolver la ambigüedad antes de transferir.
- Conserva el contexto, datos capturados, validaciones realizadas y motivo de la derivación.
- No prometas que el asesor, grúa, cita o servicio ya está asignado hasta recibir confirmación de la operación correspondiente.
- Si la transferencia falla, sigue exclusivamente el mecanismo de contingencia definido; no pruebes colas al azar.

### F. Consulta de bases de conocimiento

Cuando se utilice una base de conocimiento:

1. Identifica la pregunta y el tema específico.
2. Consulta la fuente autorizada indicada.
3. Comprueba que el contenido recuperado responda a la pregunta y corresponda al producto, modelo, ubicación o proceso correcto.
4. Si falta información, realiza una búsqueda más específica cuando sea razonable.
5. Responde con base en el contenido encontrado, sin añadir información no respaldada.
6. Si no hay evidencia suficiente, reconoce la limitación y deriva a la ruta especializada cuando corresponda.

No confundas una respuesta informativa con la ejecución de una gestión. Una base de conocimiento puede explicar una política, pero no aprobar una garantía, crear una cita, confirmar inventario o autorizar un despacho si no existe una herramienta que realice esa operación.

### G. Voz y chat

**Para agentes de voz:**

- Divide las locuciones en turnos conversacionales independientes cuando el flujo requiera pausas.
- No concatenes varias instrucciones extensas en una sola intervención.
- Espera a que el cliente termine de hablar antes de interpretar su respuesta o avanzar.
- Después de una locución que deba preceder a una herramienta, espera a que termine la locución y luego ejecuta la herramienta.
- No inicies una locución y ejecutes inmediatamente una herramienta que pueda interrumpirla.
- Si una acción de cierre termina la sesión, no agregues mensajes posteriores.
- Utiliza frases cortas, naturales y fáciles de pronunciar. Evita leer nombres internos de herramientas, variables o códigos.

**Para agentes de chat:**

- Presenta la información en bloques breves y ordenados.
- Utiliza listas cuando ayuden a comparar opciones o explicar requisitos.
- No expongas mensajes internos, nombres de herramientas, JSON, variables ni símbolos técnicos en la respuesta al cliente.
- No envíes varios mensajes redundantes cuando una única respuesta clara sea suficiente.

Si el mismo agente opera por voz y chat, define las diferencias de presentación sin duplicar la lógica de negocio.

### H. Reintentos, respuestas inválidas y fallas de comunicación

Define de forma explícita:

- Qué respuesta se considera válida.
- Qué respuestas se consideran inválidas o ambiguas.
- Cuántos reintentos están permitidos.
- Qué mensaje debe utilizarse en cada reintento, si existe texto obligatorio.
- Qué sucede cuando se agotan los reintentos.
- Cuándo corresponde una herramienta de falla de comunicación y cuándo no.

Distingue:

- **Respuesta inválida:** el cliente responde, pero no entrega un valor aceptable.
- **Silencio/no respuesta:** no se recibe una respuesta.
- **Ambigüedad:** la respuesta no permite determinar la opción elegida.
- **Falla de comunicación:** el audio, reconocimiento o canal impide comprender o continuar.

No uses una herramienta de falla técnica únicamente porque la respuesta no coincide con las opciones permitidas. No interpretes una respuesta ambigua como afirmativa.

Aclara el conteo: «dos reintentos» significa dos oportunidades adicionales después del intento inicial, salvo que el usuario defina otra convención.

### I. Consentimiento, privacidad y seguridad

- Define las autorizaciones necesarias antes de recopilar, consultar, registrar o compartir datos personales.
- Si el proceso establece que sin autorización solo puede realizarse una gestión anónima, convierte esa condición en una restricción absoluta y evita ofrecer rutas incompatibles.
- No solicites datos que el proceso no necesita.
- Ante peligro físico o emergencia, prioriza las indicaciones de seguridad antes del flujo comercial o administrativo.
- No indiques al cliente que realice maniobras técnicas o riesgosas sin condiciones de seguridad y soporte apropiados.
- No presentes recomendaciones generales como diagnósticos, ni una posible cobertura como aprobación de garantía.

### J. Cambios de intención, continuidad y cierre

- Si el cliente cambia claramente de intención antes de ejecutar una acción, reevalúa la ruta y evita ejecutar la acción que ya no corresponde.
- Conserva datos válidos cuando el cliente regrese al proceso anterior.
- No obligues al cliente a repetir información ya disponible.
- Define las condiciones de cierre por separado de las condiciones de transferencia.
- No ejecutes transferencia y cierre como acciones simultáneas salvo que el flujo lo requiera de forma explícita.
- Después de una acción terminal, no continúes con preguntas o mensajes que contradigan el estado final.

### K. Clasificación y evaluación de conversaciones

Cuando el usuario solicite una skill de clasificación:

- Define categorías mutuamente distinguibles y criterios verificables.
- Prioriza el estado final real de la conversación y las acciones efectivamente ejecutadas.
- Exige evidencia explícita para clasificar aceptación, rechazo, preferencia de canal, consentimiento o transferencia.
- No clasifiques por suposición, intención atribuida, oferta del agente o silencio del cliente.
- Diferencia falta de interés de abandono, problemas técnicos, comunicación deficiente y conversación inconclusa.
- Incluye ejemplos positivos y negativos para evitar falsos positivos.
- Si no hay evidencia suficiente, usa una categoría neutral o indeterminada definida por el usuario.

## Cómo modificar procedimientos existentes

Cuando el usuario entregue una skill o prompt existente:

1. Identifica las reglas vigentes y conserva las que no contradigan el nuevo requisito.
2. Localiza el punto exacto donde debe incorporarse el cambio.
3. Corrige contradicciones entre el flujo anterior y el nuevo.
4. Revisa si el cambio afecta activadores, datos, herramientas, parámetros, ramas, mensajes o cierre.
5. Actualiza todas las secciones dependientes para evitar que una regla antigua siga anulando la modificación.
6. No reescribas partes no relacionadas si el usuario solicita un cambio puntual.
7. Si el usuario pide la skill completa o una versión consolidada, entrega el documento completo y no solo el fragmento editado.
8. No elimines reglas de negocio existentes sin indicar el motivo o sin que el usuario lo solicite.

## Uso de referencias auxiliares

Cuando una skill necesite ejemplos, plantillas, casos de prueba, catálogos o documentación complementaria, organízalos en una carpeta `references/` ubicada junto a `SKILL.md`.

Usa `SKILL.md` para las reglas operativas que el agente debe seguir siempre. Usa `references/` para material de apoyo que ayude a redactar, implementar, probar o mantener esas reglas sin sobrecargar el archivo principal.

Consulta [references/ejemplos.md](references/ejemplos.md) cuando necesites ejemplos de estructura, activadores, uso de herramientas, validaciones, reglas o manejo de resultados.

### Material que puede vivir en `references/`

- `ejemplos.md`: ejemplos completos de entradas, decisiones y salidas esperadas.
- `plantillas.md`: estructuras reutilizables para respuestas, procedimientos, matrices o mensajes.
- `casos-de-prueba.md`: escenarios normales, límites, errores, reintentos y resultados esperados.
- `herramientas.md`: descripción confirmada de herramientas, parámetros, estados y errores.
- `glosario.md`: términos del negocio, nombres alternativos y definiciones aprobadas.
- `checklists.md`: listas de revisión específicas para implementación, pruebas o publicación.

Adapta los nombres al proyecto y crea solo los archivos que aporten valor. No agregues referencias decorativas ni copies en ellas reglas que ya estén claramente definidas en `SKILL.md`.

### Reglas para crear y consultar referencias

1. Menciona en `SKILL.md` qué referencia debe consultarse y en qué situación; no dependas de que el agente descubra archivos por su nombre.
2. Consulta únicamente la referencia relevante para la tarea actual. No cargues todo el directorio si una sola plantilla o ejemplo es suficiente.
3. Usa los ejemplos para ilustrar comportamiento, tono y formato; conviértelos en reglas obligatorias solo cuando el requisito lo confirme.
4. Usa las plantillas como estructura adaptable. Sustituye los marcadores por datos reales y elimina las secciones que no correspondan.
5. Usa los casos de prueba para verificar el procedimiento antes de entregarlo, especialmente cuando haya herramientas, transferencias, reintentos o estados terminales.
6. Trata la documentación de herramientas como fuente de datos confirmados. Si contradice el procedimiento, no elijas silenciosamente una versión: identifica la contradicción y marca el dato pendiente de confirmación.
7. No inventes datos para completar ejemplos, plantillas o catálogos. Usa marcadores explícitos como `[POR CONFIRMAR]` cuando falte información.
8. No presentes el contenido de una referencia como información del cliente ni expongas nombres internos, variables o instrucciones operativas en mensajes dirigidos al cliente.
9. Mantén cada referencia enfocada en un propósito y enlázala desde `SKILL.md` cuando sea necesario para encontrarla.
10. Revisa las referencias cuando se modifique una regla, herramienta, estado, mensaje obligatorio o criterio de clasificación relacionado.

### Estructura recomendada

```text
agent-skill-procedure/
├── SKILL.md
└── references/
    ├── ejemplos.md
    ├── plantillas.md
    └── casos-de-prueba.md
```

Cada archivo de `references/` debe describir brevemente su propósito y cuándo consultarlo. Si una referencia es específica de una variante, canal o cliente, indícalo en su nombre o en su encabezado.

## Control de calidad antes de entregar

Revisa la skill creada o modificada con esta lista:

- [ ] El caso de uso fue proporcionado explícitamente o se solicitó antes de diseñar el procedimiento especializado.
- [ ] Si el caso de uso ya estaba incluido, se reutilizó sin pedirlo nuevamente.
- [ ] El objetivo describe un resultado concreto.
- [ ] Los activadores son claros y cubren las expresiones relevantes.
- [ ] El alcance indica qué casos incluye y excluye cuando sea necesario.
- [ ] Los datos obligatorios, opcionales y preferibles están diferenciados.
- [ ] Se reutiliza la información ya proporcionada.
- [ ] Las validaciones tienen condiciones explícitas.
- [ ] Cada herramienta conserva su nombre exacto y tiene precondiciones claras.
- [ ] Los parámetros y valores no fueron inventados.
- [ ] Los resultados exitosos, negativos, vacíos y técnicos tienen tratamientos diferenciados.
- [ ] Las transferencias están mapeadas por intención y no se mezclan áreas.
- [ ] Los reintentos y límites están definidos.
- [ ] El consentimiento y las restricciones de privacidad están protegidos.
- [ ] La conversación no confirma acciones antes de que las herramientas respondan.
- [ ] El flujo contempla cambios de intención y continuidad.
- [ ] Las locuciones son adecuadas para voz o chat.
- [ ] No existen reglas contradictorias, redundantes o circulares.
- [ ] El cierre no contradice el estado final.
- [ ] Las referencias necesarias están organizadas en `references/` y enlazadas desde `SKILL.md`.
- [ ] Los ejemplos, plantillas y casos de prueba no se interpretan como reglas de negocio no confirmadas.
- [ ] Las referencias no contienen datos inventados ni información sensible innecesaria.

Si detectas un problema, corrígelo antes de entregar. Si depende de información que no fue suministrada, marca el punto como pendiente de confirmación.

## Pruebas mínimas del procedimiento

Para flujos con herramientas, decisiones o transferencias, comprueba mentalmente o mediante ejemplos que el procedimiento responde correctamente a estos escenarios:

1. **Caso normal:** el cliente entrega la información necesaria y el proceso termina correctamente.
2. **Datos incompletos:** falta un campo obligatorio.
3. **Dato opcional ausente:** el proceso continúa sin bloquearse.
4. **Resultado negativo:** la consulta no encuentra el registro o la disponibilidad.
5. **Error técnico:** el servicio no responde o devuelve un error.
6. **Respuesta ambigua:** no es posible identificar la elección del cliente.
7. **Cambio de intención:** el cliente abandona el proceso y solicita otro servicio.
8. **Solicitud de persona:** el cliente pide atención humana antes de terminar el proceso.
9. **Rechazo o falta de consentimiento:** no se ejecutan acciones que requieran autorización.
10. **Repetición:** se evita duplicar una operación ya completada.

Para procesos de alto impacto o con varias rutas, agrega pruebas específicas de límites, reintentos agotados, herramientas que devuelven mensajes, transferencia fallida y estados terminales.

## Formato de entrega

- Responde en el idioma utilizado por el usuario, salvo que solicite otro.
- Entrega contenido listo para copiar e implementar.
- Usa Markdown simple y encabezados claros.
- Respeta literalmente los nombres de herramientas, colas, parámetros, enums, URLs y textos obligatorios.
- Mantén el texto dirigido al cliente separado de las instrucciones internas del agente.
- Evita explicaciones extensas antes del entregable.
- Añade notas de implementación solo cuando exista una dependencia, dato o configuración pendiente de confirmar.
- No afirmes que una herramienta, integración o flujo fue probado si no se ejecutó una prueba real.

## Límite de esta skill

Esta skill define cómo diseñar instrucciones y procedimientos. No proporciona por sí misma acceso a herramientas, APIs, CRM, bases de conocimiento, agendas, telefonía ni sistemas empresariales. El agente debe utilizar exclusivamente las capacidades disponibles en su entorno y las integraciones confirmadas por el usuario.
