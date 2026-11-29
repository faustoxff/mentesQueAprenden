# Contexto para asistentes de IA (y para el equipo)

Leé esto **antes de modificar código**. Junta las decisiones de diseño que ya se tomaron y por qué. Muchas cosas que parecen "mal" o "repetidas" están así a propósito; si vas a cambiar una, primero confirmalo con quien te lo pidió.

Más detalle en [docs/GUIA-DEL-CODIGO.md](docs/GUIA-DEL-CODIGO.md) (cómo está armado) y [docs/API.md](docs/API.md) (endpoints).

## Reglas de trabajo

- **No cambies código de producción para que un test pase.** Un bug conocido se deja marcado con `test.failing` (Jest) o `it.fails` (Vitest) y un comentario `// DEF-XX` (ver `testing/defectos-automatizados.md`).
- **Un refactor no cambia comportamiento:** los tests existentes tienen que seguir pasando **sin cambiar lo que esperan**. Si hay que tocar un resultado esperado, cambiaste comportamiento: avisá.
- **Nunca imprimas ni commitees secretos** (`.env`, claves de Supabase u OpenRouter).
- **La base de Supabase es compartida con todo el equipo.** No corras tests de integración, Newman ni E2E, ni scripts que escriban, sin avisar. Si creás datos de prueba, borralos.
- Antes de commitear: `npm test` y `npm run lint` en `server` y `client`. Los tests unitarios no usan red ni credenciales (Supabase falso: `server/__tests__/unit/helpers/fakeDb.js`). No bajes los pisos de cobertura (`server/jest.config.js`, `client/vite.config.js`).
- Tests con IDs `CP-U…` (unitarios), `CP-A…` (API), `CP-E…` (E2E), estilo preparar → ejecutar → verificar, un comportamiento por test. Cada ID nuevo va a `testing/trazabilidad.md`.
- Commits chicos y en español.
- **Nada va directo a `master`, y se mergea solo con el CI en verde.** Cada cambio va en su rama (`fix/...`, `feat/...`) con un PR a `master`. Se espera a que terminen **Tests** y **CodeQL**, y se mergea solo si pasan los dos. Si falla alguno, se arregla en la rama y se vuelve a esperar. Un push a `master` publica en Vercel, así que mergear es publicar. GitHub todavía no lo exige (`master` no tiene protección de rama), así que depende de cada uno.

## Arquitectura del backend (decisiones)

**Capas:** `routes → services → repositories → Supabase`.
- **Rutas** (`server/src/routes`): validan la entrada y traducen errores a HTTP.
- **Services** (`server/src/services`): reglas de negocio. Lanzan errores con `err.status` (404, 409, 422…).
- **Repositories** (`server/src/repositories`): **solo** las consultas a Supabase (tablas, `rpc`, Storage), una clase por tabla.
- **ESLint falla** si un service o una ruta importa `config/supabase`. Única excepción: `AuthService`, que usa Supabase Auth (login, tokens), no tablas. No agregues más excepciones: creá o usá un repositorio.

**Errores de la base:** los repositorios traducen los códigos de PostgREST/Postgres a `ErrorDeDatos` con un `tipo` (`NO_ENCONTRADO`, `DUPLICADO`, `CHOQUE_HORARIO`, `FUNCION_INEXISTENTE`, `OTRO`) en `repositories/errores.js`. Los services deciden el status según el `tipo`; **ningún service mira `error.code`**. `datosOpcionales` es para lecturas donde "no está" y "no se pudo leer" se tratan igual.

**Cliente de Supabase:**
- Los repositorios reciben `db`, el cliente con el token del profesional, así **RLS decide qué filas ve cada uno**.
- Las funciones que usan el cliente admin (ignora RLS) terminan en `ComoAdmin`, y el service las llama **solo después de verificar el permiso**. No uses el cliente admin para "arreglar" un error de permisos.

**La seguridad vive en la base (a propósito):** las políticas RLS, `puede_acceder_paciente()` (exige paciente activo y acceso), los triggers (choque de consultorio y rol) y las funciones `consultorio_libre` / `turnos_ocupacion` están en Postgres (migración 008). Aunque el server tenga un error, la base bloquea el acceso indebido. **No las saques de la base.** Consecuencia aceptada: cambiar Supabase por otra base no es simple (habría que reescribir esas reglas y el login).

**Pacientes:**
- Todo lo que aplica **reglas de pacientes** (existe, no está dado de baja, RLS lo deja ver) pasa por `PacienteService`: `asegurarAcceso`, `obtenerDatosBasicos`, `buscar`.
- **Trade-off:** las consultas que traen datos básicos del paciente *junto con* un turno, una sesión, un pago, etc. (joins como `paciente:pacientes(...)`) se quedan como **una sola consulta en su repositorio**. Pasarlas por `PacienteService` obligaría a hacer más consultas y escribir más código, sin ganar nada (no aplican reglas y RLS ya controla el acceso).
- **Búsqueda de pacientes:** se filtra palabra por palabra (cada palabra en nombre, apellido o DNI), en el listado y en el chat. `PacienteService.buscar` (chat) además, si no hay coincidencia exacta, busca parecidos con `buscarParecidos` (`utils/busqueda.js`: un error de tipeo por palabra, acentos, mayúsculas) entre los pacientes que RLS deja ver. Se hace en el server y no en la base para no depender de una extensión de Postgres.
- **Menta nunca le pide ni le muestra un ID a la persona:** el `paciente_id` lo consigue con `buscar_pacientes`. El formulario de turno del chat completa el nombre a partir del id.
- Un service puede usar el repositorio de otra tabla para **lecturas simples** (por ejemplo, la IA lee sesiones con `SesionRepository`). Las escrituras y las reglas van por el service dueño.
- Crear un turno o una sesión verifica el acceso al paciente adentro de `TurnoService.crear` / `SesionService.crear` (404), venga del formulario o del chat.

**Respuestas que parecen inconsistentes pero son a propósito:**
- Subir un archivo a un paciente ajeno o dado de baja responde **403** "Sin acceso a este paciente", no 404. El equipo prefiere saber que es un problema de acceso.
- Asignar un paciente a otro profesional es solo de admin: **403** tanto desde el formulario como desde el chat.

**Sesiones y consultorios:** `sesiones` no tiene columna de consultorio. El consultorio de una sesión es el de su **turno vinculado** (`turnos.sesion_id`), así la agenda, las barras de ocupación y el control de choques de la base tienen una sola fuente. Si crear el turno falla, la sesión recién creada se deshace.

## Validaciones

- **El front y el back validan las mismas cosas a propósito:** el front da una respuesta rápida sin esperar al servidor; el back vuelve a validar todo antes de guardar. No borres ninguna de las dos.
- El **DNI es opcional** (migración 009): sin DNI se guarda `null`, nunca `''` (chocaría con el `UNIQUE`). La **regla del DNI** (7 u 8 dígitos, solo si viene) vive en `server/src/utils/dni.js` y `client/src/utils/dni.js`. Un test (`client/src/utils/dni.test.js`) verifica que las dos digan lo mismo: si cambiás una, cambiá la otra.
- La **fecha de nacimiento** no puede ser futura ni de hace más de 150 años (con "hoy" en hora argentina). Mismo esquema que el DNI: `server/src/utils/fechaNacimiento.js` y `client/src/utils/fechaNacimiento.js`, comparadas por `client/src/utils/fechaNacimiento.test.js`. Los campos de fecha **no** usan `min`/`max`: el navegador frenaba el formulario con su propio cartel y no se veía el mensaje de la regla.
- Las reglas de crear paciente, sesión y turno están en `server/src/validaciones/`. Las usan **las rutas y el chat** (con `exigirDatosValidos`), así los dos dan los mismos errores.

## Asistente de IA (Menta)

| Archivo | Qué hace |
|---|---|
| `services/ChatService.js` | El chat: prompt de Menta (`SYSTEM_PROMPT_BASE`), conversación y las 12 herramientas (`ejecutarTool`) |
| `services/IAService.js` | Funciones clínicas: sugerir notas, resumir sesión, sugerir derivación, analizar documento. El nombre quedó así por ahora (se pensó `AsistenteClinicoService`) |
| `services/clienteIA.js` | La **única** conexión a OpenRouter, los reintentos por saturación, el proveedor de respaldo (Groq) y la consulta del uso diario. No crees otra conexión |
| `utils/fechas.js` | `calcularEdad`, `hoyArgentina`, `formatearFechaHora` |

- **El chat hace lo mismo que la app:** sus herramientas llaman a los mismos services y validaciones que los formularios. No metas lógica de negocio ni consultas en una herramienta.
- **Acciones inventadas por el modelo:** si pide una acción parecida a una real (`listar_agenda`), se ejecuta la real (`ALIAS_ACCIONES`); si no existe, no se le muestra el error a la persona: se le avisa al modelo cuáles hay.
- **La tarjeta de agenda del chat** (`ChatToolResults.jsx`) dibuja el formato que devuelve `ver_agenda` en `ChatService` (`desde`, `hasta`, `inicio` en texto). Si cambiás uno, cambiá el otro.
- **Errores técnicos en el chat:** si una herramienta falla con un error sin `status` (por ejemplo, de la base), solo un admin ve el detalle; el resto, y el modelo cuando les responde, reciben un aviso genérico (`mensajeDeErrorDeHerramienta` en `ChatService`). Los errores con status (404, 409, 422) sí se muestran tal cual.
- **El chat no borra:** `eliminar_paciente` solo devuelve una solicitud con un token firmado (`utils/confirmacion.js`, vence a los 5 minutos). La baja la ejecuta el botón (`POST /ia/confirmar`). Así nadie puede hacer borrar algo inyectándole instrucciones al modelo.
- **Una sesión creada desde el chat no lleva consultorio ni turno** a propósito: es para agendar rápido; después se completa desde la pantalla de la sesión.
- **Límite diario y respaldo:** el plan gratuito de OpenRouter da 50 pedidos por día para toda la cuenta (1000 con 10 créditos cargados), y cada mensaje del chat gasta 2 o 3. Cuando OpenRouter responde 429 o sigue saturado, `clienteIA` pasa el mismo pedido a Groq (`GROQ_API_KEY`, opcional; modelo en `GROQ_MODELO`). Tras un límite diario, por 10 minutos va directo a Groq. Los informes y la lectura de documentos todavía no usan el respaldo.
- **Uso del día:** `GET /ia/uso` le pregunta a OpenRouter (`/api/v1/key`, no gasta cuota) cuánto se usó; lo muestra el menú de los 3 puntitos a todos los usuarios. No se guarda nada en la base.
- **No pruebes contra el modelo real sin avisar:** cada pedido de prueba sale de esa misma cuota diaria (el 2026-11-16 las pruebas la agotaron).
- **El modelo es de razonamiento:** piensa antes de responder y eso cuenta dentro de `max_tokens`. No bajes los límites (chat 2000, resumen 1000, etc.): con 500 el razonamiento se comía todo y la respuesta llegaba vacía ("Error al conectar con la IA"). Aun con 2000 a veces pasa: el chat pide de nuevo una vez con el doble de tokens. El largo de la respuesta se controla desde el prompt.
- **Tiempos:** el chat y las funciones clínicas esperan como mucho 25 s por intento, con 1 reintento, para no pasar los 60 s del navegador y de Vercel. Además, el chat tiene un tope total de 55 s para todas sus llamadas encadenadas (`LIMITE_TOTAL_MS`): si se acaba después de haber consultado datos, devuelve esos datos con un aviso en vez de perder el pedido. Medido el 2026-11-16: cada llamada tarda 3 a 8 s cuando el modelo no está saturado. Los informes y la lectura de documentos usan el tiempo por defecto (textos largos), y cada uno conserva su propia lógica de reintentos.
- **Regla fija para los prompts clínicos:** todo prompt que le pida al modelo texto clínico sobre un paciente (notas, resúmenes, informes, sugerencias) tiene que prohibir explícitamente inventar datos que no estén en lo que se le pasa, y separar claramente lo pasado (historial) de lo que hay que redactar. El modelo gratuito es chico e inventa con facilidad.

## Pendientes conocidos (no son errores de diseño)

- Cobertura baja en las funciones clínicas de `IAService`.
- `ChatService.ejecutarTool` es un `switch` largo; el lint lo marca por complejidad.
- Defectos abiertos y su prioridad: `testing/defectos-automatizados.md`.
