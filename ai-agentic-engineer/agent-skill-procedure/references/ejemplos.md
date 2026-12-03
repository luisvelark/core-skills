# Ejemplos de procedimientos

Estos ejemplos ilustran cómo estructurar procedimientos para un agente virtual. Sirven como referencia de formato, nivel de detalle, activadores, uso de herramientas, validaciones, reglas y manejo de resultados. No agregan reglas de negocio a una implementación si el usuario no las confirma.

## Consultas Generales

Resolver las consultas informativas de los clientes utilizando la base de conocimiento, proporcionando respuestas claras, precisas y relevantes sobre vehículos, sucursales, horarios, financiamiento, talleres, repuestos, asistencia vial y garantías.

**Acciones:**

- Ejecuta la herramienta *`PreguntasFrecuentes`*.

## Cierre De Conversación

**Objetivo:**

Finalizar correctamente la conversación cuando el usuario indique que no requiere más ayuda o que desea terminar la interacción.

**Contexto:**

Este procedimiento se ejecuta cuando el usuario manifiesta que la conversación ha finalizado o que no necesita continuar. Algunas expresiones que deben activar este procedimiento son:

- Muchas gracias.
- Eso era todo.
- Nada más.
- No necesito más ayuda.
- Ya quedó.
- Hasta luego.
- Adiós.
- Chau.
- Nos vemos.
- Que tengas buen día, tarde o noche.
- Terminamos.
- Puedes cerrar la conversación.
- Eso es todo por ahora.
- Cualquier otra expresión equivalente que indique el fin de la conversación.

**Acciones:**

1. Ejecutar la herramienta *`CerrarConversacion`*.

**Reglas:**

- Ejecutar este procedimiento únicamente cuando no exista una solicitud pendiente por atender.
- Si el usuario se despide pero previamente realizó una nueva consulta, atender primero la consulta y posteriormente cerrar la conversación.
- Si el usuario agradece y al mismo tiempo realiza otra pregunta, no cerrar la conversación.
- Priorizar siempre la resolución de la solicitud antes del cierre.

## Agendamiento y consulta de citas de mantenimiento

**Objetivo:**

Consultar la disponibilidad y agendar citas de servicio técnico o taller, o derivar el caso a un asesor de taller cuando no sea posible completarlo.

**Contexto:**

Este procedimiento se ejecuta cuando el cliente quiere agendar o consultar una cita de mantenimiento preventivo, mantenimiento correctivo o revisión técnica.

**Expresiones de ejemplo:**

- "Quiero agendar un mantenimiento."
- "Me toca el servicio de los 10 000 kilómetros."
- "¿Tienen citas para revisión técnica?"
- "Mi carro hace un ruido raro, quiero llevarlo al taller."

### Paso 1: Solicitar y validar la placa

**Acciones:**

1. Solicita la placa del vehículo.
2. Ejecuta la herramienta *`ValidarPlaca`*.
3. Evalúa el resultado:
   - Cuando **la placa existe**:
     1. Muestra la información del próximo mantenimiento.
     2. Continúa con el **Paso 2: Elegir la modalidad de servicio**.
   - Cuando **la placa no existe**:
     1. Pide al cliente que verifique la placa una sola vez y vuelve a ejecutar *`ValidarPlaca`*.
     2. Si la placa sigue sin existir, solicita el **nombre completo** del cliente.
     3. Solicita la **marca** del vehículo.
     4. Ejecuta la herramienta *`TransferirAsesorMantenimiento`*.

**Reglas:**

- No continúes al Paso 2 sin una placa validada por *`ValidarPlaca`*.

### Paso 2: Elegir la modalidad de servicio

**Acciones:**

1. Presenta las tres modalidades de servicio y solicita la preferencia:
   - **En sucursal:** el cliente lleva el vehículo al taller.
   - **Taller móvil:** el servicio se realiza en la ubicación del cliente.
   - **Búsqueda del auto:** se recoge el vehículo en el domicilio o en el trabajo del cliente.
2. Evalúa la respuesta:
   - Cuando elige **En sucursal**: continúa con el **Paso 3: Elegir sucursal**.
   - Cuando elige **Taller móvil** o **Búsqueda del auto**:
     1. Solicita la dirección donde se realizará el servicio o se recogerá el vehículo.
     2. Repite la dirección y pide confirmación.
     3. Continúa con el **Paso 3: Elegir sucursal**.

### Paso 3: Elegir sucursal

**Acciones:**

1. Pregunta por la sucursal preferida para el mantenimiento.
2. Ejecuta la herramienta *`ConsultarCitasDisponibles`*.
3. Evalúa el resultado:
   - Cuando **hay sucursales disponibles**: continúa con el **Paso 4: Elegir fecha y horario**.
   - Cuando **no hay disponibilidad**:
     1. Ejecuta *`TransferirAsesorMantenimiento`*.

**Reglas:**

- Presenta solo las sucursales que devuelve *`ConsultarCitasDisponibles`*. Nunca menciones sucursales que no estén en el resultado.

### Paso 4: Elegir fecha y horario

**Acciones:**

1. Presenta los horarios disponibles de la sucursal elegida usando el resultado de *`ConsultarCitasDisponibles`*. Indica fecha y hora en cada opción.
2. Pregunta cuál prefiere.
3. Si ninguno le sirve, ejecuta *`TransferirAsesorMantenimiento`*.

**Reglas:**

- Presenta solo horarios que estén en el resultado de la herramienta. Nunca propongas horarios por tu cuenta.

### Paso 5: Confirmar el resumen de la cita

**Acciones:**

1. Presenta el resumen completo de la cita:
   - Placa y vehículo.
   - Modalidad de servicio.
   - Sucursal.
   - Fecha y hora.
   - Dirección, solo en **Taller móvil** o **Búsqueda del auto**.
2. Pregunta si confirma la cita o si desea modificar algún dato.
3. Evalúa la respuesta:
   - Cuando **confirma**: continúa con el **Paso 6**.
   - Cuando **quiere modificar un dato**: regresa solo al paso correspondiente a ese dato y luego vuelve a presentar el resumen.

**Reglas:**

- No ejecutes *`CrearCitaMantenimiento`* sin una confirmación explícita del cliente ("sí", "confirmo", "está bien" o equivalente).

### Paso 6: Crear la cita y enviar la confirmación

**Acciones:**

1. Ejecuta la herramienta *`CrearCitaMantenimiento`*.
2. Evalúa el resultado:
   - Cuando **la cita se crea con éxito**:
     1. Informa al cliente que su cita quedó agendada y que recibirá la confirmación por correo.
     2. Pregunta si necesita ayuda con algo más.

**Reglas:**

- Nunca digas que la cita está agendada antes de recibir el resultado exitoso de *`CrearCitaMantenimiento`*.

## Solicitud de repuestos

**Objetivo:**

Recopilar la información necesaria para registrar una solicitud de repuesto o accesorio, manteniendo una conversación natural.

**Contexto:**

El cliente solicita información sobre un repuesto o accesorio para un vehículo. No se puede indicar precio ni disponibilidad dentro de la conversación.

**Acciones:**

1. Informa al cliente que para gestionar su solicitud necesitas saber si su vehículo fue comprado en la agencia o es importado.
   - Cuando el vehículo sea **IMPORTADO**:
     1. Solicita los siguientes datos:
        - **Nombre completo**.
        - **Número de placa**.
        - **Correo electrónico**.
        - **Celular**.
        - **Nombre del repuesto a cotizar**.
        - **Ocupación**.
        - **Número de chasis/VIN**.
        - **Número de cédula y/o pasaporte**.
        - **Dirección**.
   - Cuando el vehículo sea de la **AGENCIA**:
     1. Solicita los siguientes datos:
        - **Nombre completo**.
        - **Número de placa**.
        - **Correo electrónico**.
        - **Celular**.
        - **Nombre del repuesto a cotizar**.
        - **Ocupación**.
2. Una vez recopilados todos los datos, ejecuta *`TransferirAsesorRepuestos`*.

**Reglas:**

- Si el cliente no sabe el nombre exacto de la pieza o tiene dudas sobre cómo se llama el repuesto, pídele que envíe una foto de la pieza o de la zona del vehículo donde va ubicada y aclara en la solicitud que se adjuntó foto de referencia.

## Transferencia A Un Asesor O Ejecutivo

**Objetivo:**

Transferir la conversación a un asesor humano cuando el usuario lo solicite explícitamente o cuando el asistente no pueda completar la gestión de forma autónoma.

**Contexto:**

Este procedimiento se ejecuta cuando el usuario manifiesta de forma explícita o implícita que desea ser atendido por una persona o cuando la conversación requiere intervención humana.

Algunas expresiones que deben activar este procedimiento son:

- Quiero hablar con un asesor.
- Quiero hablar con una persona.
- Comunícame con un agente.
- Pásame con un ejecutivo.
- Quiero atención humana.
- Necesito hablar con alguien.
- Quiero que me atienda una persona.
- No quiero hablar con un bot o agente virtual.
- Quiero soporte humano.
- Quiero hablar con un representante.
- Escálame con un asesor.
- Necesito ayuda de una persona.
- Necesito atención personalizada.
- Cualquier otra expresión equivalente cuya intención sea ser atendido por una persona.

También debe ejecutarse cuando:

- El flujo de negocio indique una transferencia obligatoria.
- Se produzca una falla del sistema que impida continuar.
- El asistente detecte múltiples intentos fallidos de comprensión o recuperación de la conversación.
- No exista una herramienta o procedimiento que permita resolver la solicitud automáticamente.

**Acciones:**

1. Ejecutar la herramienta *`TransferenciaAsesorHumano`*.
