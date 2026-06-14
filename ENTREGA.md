# ENTREGA — OpenSpec Sandbox

Ejercicio de Spec-Driven Development: instalación de OpenSpec, aplicación deliberada de los 3 Pilares en una micro-tarea y observaciones de la exploración del framework.

---

## 1. Evidencia de instalación

OpenSpec quedó instalado y operativo. Salida de los comandos de verificación:

```bash
$ openspec --version
1.4.1

$ ls -R openspec/
openspec/:
changes  config.yaml  specs

openspec/changes:
archive

openspec/changes/archive:

openspec/specs:
```

Estructura generada por `openspec init`:

```
openspec/
├── changes/
│   └── archive/      (vacío)
├── config.yaml
└── specs/            (vacío)
```

> Nota: la versión 1.4.1 genera `config.yaml` en lugar del `project.md` que mencionaba el README. La estructura `openspec/` commiteada en este repo es la prueba viva de la instalación.

---

## 2. Parte A — Los 3 Pilares aplicados a una micro-tarea

**Micro-tarea:** Función en TypeScript que valida el formato de una dirección de email.

### Pilar 1 — Herramienta

**Elección:** Claude Code integrado al IDE, con Sonnet como modelo.

**¿Por qué esta y no otra?**
Porque la tarea es una función pura y aislada, y la integración en el IDE aporta lo justo sin fricción: contexto del editor (tipado de TypeScript, archivo activo) y una conversación de diseño dentro del flujo de trabajo. El valor no está en escribir el regex —eso lo hace cualquier autocompletado— sino en decidir hasta dónde validar; para esa conversación, el asistente integrado es ideal. Y Sonnet es más que suficiente: el alcance —una sola función— no justifica un modelo de mayor capacidad.

**¿Por qué no las otras?**

- Un modelo de mayor capacidad (p. ej. Opus) sería sobre-ingeniería de costo: no hay ganancia marginal en una función de pocas líneas. La capacidad se elige por la complejidad del problema, no por costumbre.
- Copilot / autocompletado inline daría el regex obvio, pero no razona el scope (RFC vs pragmático) ni propone casos límite.
- Una interfaz de chat aislada perdería el contexto del editor —el tipado y el archivo activo— que la integración en el IDE sí conserva.

### Pilar 2 — Contexto

**Lo que aporto conscientemente:**

- Lenguaje TypeScript, implementación nativa sin dependencias externas (un regex no justifica sumar un paquete como `validator` o `zod`, ni su peso).
- Restricción clave: es validación de **cliente para UX, no de seguridad**.
- Firma simple y tipada: `isValidEmail(email: string): boolean`.
- Ejemplos ancla de válidos e inválidos, que le marcan al modelo el borde exacto de la decisión.

**Lo que omito a propósito:**

- **RFC 5322 completo.** El regex oficial es un monstruo inmantenible que rechaza correos que la gente sí teclea. Omitirlo es decisión de ingeniería, no pereza.
- **Emails internacionalizados (IDN / unicode).** Solo los incluiría si la app apuntara a esos mercados.
- **Verificación de dominio (MX/DNS).** Eso es runtime con red, no trabajo de un validador de strings; la verificación real es el correo de confirmación en el servidor.

### Pilar 3 — Prompt

**Estructura:** tarea + contexto/restricciones + decisión de scope explícita + firma deseada + ejemplos de borde

**Prompt final:**

> Escríbeme una función pura, sin dependencias externas, que valide el formato de un email para feedback de UX en un formulario (no para seguridad).
>
> Requisitos:
>
> - Firma: `isValidEmail(email: string): boolean`
> - Validación pragmática, NO RFC 5322 completo
> - Tipado estricto; aplica `trim()`; cadena vacía → `false`
> - Debe aceptar: `usuario@dominio.com`, `nombre.apellido@empresa.co`, `user+tag@gmail.com`, `a@b.io`
> - Debe rechazar: `usuario@`, `@dominio.com`, `usuario@dominio` (sin TLD), doble `@`, TLD de 1 letra, doble punto

### Resultado

Funcionó a la primera, sin necesidad de iterar. El modelo acertó tanto los válidos (incluyendo `user+tag@gmail.com` y nombres con punto) como los inválidos de borde más sutiles —doble `@`, TLD de una sola letra y doble punto en la parte local—, que son precisamente los que un regex ingenuo suele dejar pasar. El éxito al primer intento es atribuible a los ejemplos ancla del prompt, que delimitaron el scope con precisión.

**Mejora futura:** devolver `{ valid: boolean; reason?: string }` en lugar de un booleano, para comunicar _por qué_ un email se considera inválido (p. ej. "falta el TLD") y mostrar mensajes de UX más específicos en el formulario.

## 3. Tres observaciones de la exploración

**Observación 1 - Diferencia importante en la versión actual**
La versión 1.4.1 ya no genera el `project.md`; en su lugar aparece `config.yaml`. La configuración base del proyecto pasó de un documento en Markdown a un archivo estructurado en YAML.

**Observación 2 — OpenSpec aplica el modelo mental de Git, pero al diseño en lugar de al código.**
El flujo propose → apply → archive replica la mecánica del control de versiones: `specs/` funciona como la rama `main` —el estado canónico y aprobado—, y `changes/` como las ramas de feature, donde vive una propuesta de modificación aislada antes de integrarse. El paso _apply_ es el merge: la propuesta se incorpora a `specs/`. Y `changes/archive/` es el equivalente al historial de PRs ya fusionados: el rastro auditable de qué se decidió y cuándo.

**Observación 3 — OpenSpec reparte el trabajo entre dos disparadores: el humano y la IA.**
Al inspeccionar la configuración del copiloto, el framework no instala un solo mecanismo, sino dos que operan en capas distintas. Los _slash commands_ (`.claude/commands/`) son los verbos explícitos del flujo —proponer, aplicar, archivar— que el desarrollador invoca manualmente cuando decide ejecutarlos. Los _skills_ (`.claude/skills/`) son el saber-hacer que la IA aplica por su cuenta: se auto-invocan según el contexto al trabajar con un spec, sin que haya que recordárselo.
