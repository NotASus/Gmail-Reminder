# Instrucciones para configurar el recordatorio de correos en Gmail

Este documento explica cómo importar y configurar el archivo `Gmail reminder.json` en n8n.

## 1. Propósito del flujo

El flujo revisa periódicamente los correos de Gmail y realiza las siguientes acciones:

1. Detecta si un correo proviene de un remitente específico.
2. Clasifica los demás correos como `importante` o `no_importante`.
3. Guarda los correos importantes en una tabla de datos con estado `pendiente`.
4. Envía una alerta por Telegram cuando se registra un correo importante.
5. Revisa periódicamente si los correos pendientes han recibido respuesta.
6. Envía hasta cinco recordatorios por correo.
7. Marca el correo como `abandonado` después del quinto recordatorio.
8. Marca un correo como `resuelto` cuando se detecta una respuesta.

## 2. Requisitos previos

Necesitas tener configurado:

- Una instancia de n8n activa.
- Una cuenta de Gmail con acceso OAuth2.
- Un proveedor de modelo de lenguaje compatible con el nodo `Text Classifier`: Ollama, Anthropic Claude, Google Gemini, OpenAI GPT u otro proveedor disponible en tu versión de n8n.
- Un bot de Telegram y su token.
- Una tabla de datos de n8n llamada `Pendientes`.
- Permisos para crear y ejecutar workflows.

## 3. Crear la tabla de datos

Antes de importar el archivo, crea una tabla con el nombre `Pendientes`.

Agrega las siguientes columnas:

| Columna | Tipo | Descripción |
|---|---|---|
| `threadId` | Texto | Identificador del hilo de Gmail |
| `asunto` | Texto | Asunto del correo |
| `remitente` | Texto | Dirección de correo del remitente |
| `fecha_ms` | Número | Fecha del correo en milisegundos |
| `recordatorios` | Número | Cantidad de avisos enviados |
| `estado` | Texto | `pendiente`, `resuelto` o `abandonado` |

El identificador que aparece en el archivo JSON es específico del workflow exportado. Durante la importación, reemplázalo por el identificador real de tu tabla `Pendientes`.

## 4. Importar el workflow

1. Abre n8n.
2. Abre el menú de workflows.
3. Selecciona **Importar desde archivo**.
4. Elige `Gmail reminder.json`.
5. Guarda el workflow con un nombre identificable.
6. Deja el workflow desactivado mientras completas la configuración.

## 5. Configurar las credenciales

### Gmail

En los nodos que usan Gmail:

- `Gmail Trigger`
- `Get a thread`

Selecciona o crea una credencial OAuth2 de Gmail y autoriza la cuenta correcta.

### Proveedor de inteligencia artificial

El nodo `Text Classifier` necesita un modelo de lenguaje conectado a su entrada de modelo AI. El archivo incluye un nodo `Ollama Chat Model` como ejemplo, pero puedes mantenerlo o sustituirlo por otro proveedor compatible.

#### Usar Ollama

1. Conserva el nodo `Ollama Chat Model`.
2. Configura la conexión y las credenciales de Ollama en n8n.
3. Selecciona un modelo que esté instalado y disponible para esa instancia.
4. Comprueba que Ollama sea accesible desde el entorno donde se ejecuta n8n. Si n8n está en Docker, la dirección de Ollama debe ser accesible desde el contenedor.
5. Verifica que la salida de modelo AI del nodo esté conectada a la entrada de modelo AI del nodo `Text Classifier`.

#### Usar Claude, Gemini, GPT u otro proveedor

1. En n8n, agrega el nodo de chat/modelo correspondiente al proveedor, por ejemplo `Anthropic Chat Model` para Claude, `Google Gemini Chat Model` para Gemini o `OpenAI Chat Model` para GPT. Los nombres exactos y los proveedores disponibles pueden variar según la versión de n8n.
2. Configura las credenciales del proveedor en n8n. Usa una clave API válida y guárdala como credencial; no la escribas directamente en el workflow.
3. Selecciona un modelo disponible en tu cuenta y compatible con el nodo `Text Classifier`.
4. Desconecta o elimina `Ollama Chat Model` si ya no lo vas a utilizar.
5. Conecta la salida de modelo AI del nuevo nodo a la entrada de modelo AI del `Text Classifier`.
6. Ejecuta una prueba y confirma que el clasificador devuelva una de las categorías configuradas: `importante` o `no_importante`.

No conectes varios modelos a la vez salvo que hayas configurado intencionalmente esa lógica. Si el proveedor no aparece en la lista de nodos, revisa la versión de n8n y las integraciones instaladas.

### Telegram

En los nodos de Telegram:

- `Send a text message`
- `Send a text message1`
- `Ultimo aviso de recordatorio`

Selecciona la credencial del bot de Telegram y reemplaza el `chatId` por el identificador de tu conversación o canal.

## 6. Ajustar las reglas del workflow

### Remitente especial

El nodo `If` compara la dirección del remitente con `example@gmail.com`, que es solo un valor de ejemplo. Reemplázalo por la dirección que quieras tratar de forma especial.

La condición inicial comprueba la dirección del correo entrante. En el nodo `If` puedes agregar más condiciones y elegir cómo combinarlas:

- Usa `AND` para que todas las condiciones deban cumplirse.
- Usa `OR` para que sea suficiente con que se cumpla una de ellas.

Los correos que coincidan con esta regla siguen una ruta diferente a la clasificación general.

### Clasificación

El nodo `Text Classifier` utiliza las categorías:

- `importante`: correos que deben recibir respuesta.
- `no_importante`: spam, redes sociales y otros correos sin prioridad.

Puedes modificar los nombres y descripciones de estas categorías según tus necesidades.

Los correos clasificados como `no_importante` no se guardan como pendientes ni reciben una etiqueta; esa ruta termina sin realizar otra acción.

### Frecuencia de revisión

Actualmente, el flujo tiene dos activadores de tiempo:

- El `Gmail Trigger` consulta Gmail cada minuto.
- El `Schedule Trigger` está configurado en segundos y obtiene los correos pendientes.

Revisa ambas frecuencias y establece intervalos razonables para evitar consumos innecesarios o límites de API.

## 7. Revisión del flujo

El flujo principal se conecta de esta manera:

```text
Gmail Trigger
  -> If
  -> (remitente de ejemplo) Insert row -> Send a text message1
  -> (otros remitentes) Text Classifier
       -> importante: Insert row -> Send a text message1
       -> no_importante: sin acción adicional
```

El flujo periódico funciona así:

```text
Schedule Trigger
  -> Obtener pendientes
  -> Iterar por correo
  -> Obtener hilo de Gmail
  -> Comprobar si continúa pendiente
  -> Detectar si llegó a cinco recordatorios
  -> Resolver, actualizar o abandonar
```

Estados posibles:

- `pendiente`: el correo todavía requiere respuesta.
- `resuelto`: el correo recibió respuesta y ya no necesita seguimiento.
- `abandonado`: se enviaron cinco recordatorios sin respuesta.

## 8. Prueba antes de activar

Realiza una ejecución manual y verifica:

1. Que Gmail pueda detectar un correo nuevo.
2. Que el clasificador devuelva una categoría válida.
3. Que se inserte una fila en `Pendientes`.
4. Que la fila contenga el `threadId`, asunto, remitente y estado correctos.
5. Que Telegram reciba el mensaje.
6. Que el activador programado encuentre los pendientes.
7. Que una respuesta marque el correo como `resuelto`.
8. Que cinco avisos cambien el estado a `abandonado`.

No active el workflow hasta completar estas pruebas.

## 9. Activar el flujo

Cuando todas las pruebas sean correctas:

1. Guarda el workflow.
2. Verifica que todas las credenciales estén configuradas.
3. Confirma que el `chatId` de Telegram sea correcto.
4. Activa el workflow desde n8n.

## 10. Operación normal

Cuando el flujo esté activo:

- Los correos importantes aparecerán como `pendiente`.
- Los mensajes del bot de Telegram indicarán el correo y el número de aviso.
- Después de cinco avisos, el flujo marcará el correo como `abandonado`.
- Una respuesta detectada cambiará el estado a `resuelto`.
- Los correos no importantes no se guardarán como pendientes ni recibirán una etiqueta.

## 11. Solución de problemas

### Gmail no detecta correos

- Comprueba la autorización OAuth2.
- Confirma que el activador esté activo.
- Verifica la frecuencia configurada.
- Revisa los permisos de lectura de Gmail.

### El nodo de IA o el clasificador devuelve errores

- Confirma que las credenciales del proveedor sean válidas y estén seleccionadas en el nodo de modelo.
- Comprueba que el modelo elegido esté disponible para tu cuenta o instalado en el caso de Ollama.
- Verifica que el modelo de chat esté conectado a la entrada AI del nodo `Text Classifier`.
- En Ollama, comprueba que el servicio sea accesible desde n8n y que el modelo esté descargado.
- En proveedores como Claude, Gemini o GPT, revisa el acceso a la API, los límites de uso y la disponibilidad del modelo seleccionado.

### Telegram no recibe mensajes

- Confirma que el token del bot sea válido.
- Revisa el `chatId`.
- Comprueba que el bot pueda enviar mensajes a esa conversación.

### No se crean filas en la tabla

- Comprueba que la tabla `Pendientes` exista.
- Confirma que los nombres de columnas coincidan exactamente.
- Selecciona nuevamente la tabla en cada nodo de `Data Table`.

### Las respuestas no marcan el correo como resuelto

- Comprueba que `threadId` se conserve en todas las operaciones.
- Verifica que el hilo pueda recuperarse con Gmail.
- Revisa la condición del nodo `continuar correo`.

## 12. Seguridad

- No compartas el archivo exportado si contiene credenciales o identificadores privados.
- No publiques el `chatId` ni los identificadores de cuenta.
- Usa las credenciales administradas por n8n en lugar de escribir claves directamente en expresiones.
- Haz una copia de seguridad del workflow antes de modificar las reglas.
