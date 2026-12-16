# M1 — Agente Base y Motor de Razonamiento (Checkpoint 1)

## Qué hace el agente
Actúa como Asistente de Triaje y Registro de Soporte Técnico B2B en **n8n** configurado en modo **Tools Agent**. Recibe mensajes entrantes desde el disparador, evalúa de forma autónoma si corresponde registrar un incidente técnico con datos válidos o responder directamente sin invocar herramientas, y mantiene un System Prompt modular (Rol, Ámbito, Objetivo y Reglas y Escalamiento) redactado en español neutro sin lenguaje inclusivo.

## Herramienta acoplada
- **Google Sheets Tool** (`Append Row` en la planilla `Soporte_Tickets_M1`, hoja `Tickets`), acoplada al puerto **Tool** del agente (no en línea secuencial).
- Cuenta con una descripción semántica detallada que define cuándo activarla y cuándo omitirla, completando los campos (`fecha`, `cliente_email`, `asunto`, `prioridad` y `estado`) sin inventar información.

## Límite de iteraciones
- Configurado en **Max Iterations = 7** dentro de las opciones avanzadas del nodo **AI Agent** (dentro del rango permitido de 5 a 10 iteraciones) para evitar bucles lógicos y acotar el consumo de tokens.

## Observabilidad
- Conectado a un nodo final de **Slack** que envía el log de observabilidad con el input del usuario, la ejecución de herramientas (cuando aplica) y la respuesta final entregada, auditado en verde antes de exportar `checkpoint1_nombre_apellido.json`.
