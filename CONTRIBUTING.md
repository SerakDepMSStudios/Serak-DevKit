# Guía de Contribución — SerakDepMS Studios DevKit

¡Gracias por tu interés en contribuir a **Serak-DevKit**!

Al participar en este repositorio aceptas cumplir nuestro [Código de Conducta](./CODE_OF_CONDUCT.md) y los estándares técnicos documentados en la [Documentación Oficial del SerakDepMS Studios DevKit (PDF)](https://serakdepmsstudios.org/docs/proyectos/documentacion-oficial-serak-devkit.pdf).

> [!IMPORTANT]
> **Canales activos:** Los servidores oficiales de Discord (Devs y Gamer, `https://discord.gg/nphuM8K9aD`) están **temporalmente en pausa por mantenimiento hasta comienzos de 2027**. Para dudas, mentoría o revisión previa de ideas, utiliza el [Grupo oficial de WhatsApp](https://chat.whatsapp.com/GGkcLzydBXZ0IjMI6f731G) o **GitHub Issues / Discussions**.

---

## Flujo de Trabajo (Web → WhatsApp → GitHub)

1. **Haz un Fork** del repositorio oficial: `https://github.com/SerakDepMSStudios/Serak-DevKit`.
2. **Clona tu fork** y conecta el repositorio *upstream*:
   ```bash
   git clone https://github.com/TU_USUARIO/Serak-DevKit.git
   cd Serak-DevKit
   git remote add upstream https://github.com/SerakDepMSStudios/Serak-DevKit.git
   git fetch upstream && git merge upstream/main
   ```
3. **Crea una rama** usando uno de los prefijos oficiales:
   - `feature/<nombre-corto>` — Nueva utilidad, componente o plantilla.
   - `fix/<nombre-corto>` — Corrección de errores en una utilidad existente.
   - `docs/<nombre-corto>` — Mejoras en documentación o `README.md`.
   - `security/<nombre-corto>` — Parches de seguridad o endurecimiento (*hardening*).

   ```bash
   git checkout -b feature/mi-herramienta
   ```

4. **Desarrolla y documenta tu aporte** dentro de una de las 7 divisiones técnicas:
   - `ai-machine-learning/`
   - `backend-apis/`
   - `cybersecurity-devsecops/`
   - `game-development/`
   - `mobile-development/`
   - `python-data-science/`
   - `web-development/`

   > **Nota para prototipos Frontend:** Si desarrollaste tu componente en el [Sandbox Web oficial](https://serakdepmsstudios.com/gamer/pages/laboratorio.html), asegúrate de validarlo con JSHint (0 advertencias), exportarlo en `.zip` y estructurarlo bajo `web-development/<nombre-herramienta>/` con su `README.md` siguiendo la [Guía Oficial del Editor y Sandbox](https://serakdepmsstudios.org/docs/guias/guia-editor-codigo-sandbox.pdf).

5. **Realiza commits con Conventional Commits:**
   ```bash
   git commit -m "feat(python-data-science): add csv-parser utility"
   git commit -m "fix(backend-apis): resolve jwt expiry validation"
   git commit -m "docs(web-development): update usage examples"
   git commit -m "security(cybersecurity-devsecops): sanitize regex input"
   ```

   **Tipos de commit permitidos:**
   - `feat` — Nueva funcionalidad o herramienta
   - `fix` — Corrección de bug
   - `docs` — Cambios en documentación
   - `refactor` — Refactorización sin cambio de comportamiento
   - `test` — Adición o mejora de pruebas
   - `chore` — Tareas de mantenimiento
   - `security` — Corrección o mejora de seguridad

6. **Sube tu rama y abre un Pull Request** usando nuestra [plantilla oficial de PR](./.github/PULL_REQUEST_TEMPLATE.md):
   ```bash
   git push -u origin feature/mi-herramienta
   ```

---

## Qué Aceptamos y Qué Rechazamos

| ✅ Aceptado | ❌ No Aceptado |
|---|---|
| Scripts utilitarios autocontenidos | Malware, troyanos o *keyloggers* |
| Librerías, *helpers* y algoritmos | *Exploits* ofensivos o herramientas de ataque no autorizado |
| Plantillas (*boilerplates*) limpias | Credenciales, API keys, *tokens* o rutas privadas |
| Documentación y guías prácticas | Material protegido por derechos de autor sin licencia compatible |
| Configuraciones seguras (`.env.example`) | Spam, autopromoción o contenido NSFW |

---

## Estándares de Código y Lista de Verificación de Seguridad

Antes de abrir tu Pull Request, verifica:

- **Nombres de carpetas y archivos:** en `kebab-case` (ej. `wcag-contrast-checker/`).
- **Documentación local:** cada herramienta debe incluir su propio `README.md` con propósito, requisitos, uso y ejemplo de salida.
- **Pruebas locales:** código probado y sin errores de sintaxis (Python `py_compile`, Node `--check` o JSHint en frontend).
- **Seguridad (obligatorio):**
  - Cero secretos, contraseñas o *tokens* en el código o historial.
  - Sin uso inseguro de `eval()`, `innerHTML` con entrada no sanitizada ni inyecciones de comandos.
  - Si el proyecto usa variables de entorno, incluye únicamente `.env.example` con valores ficticios.
- **Licencia:** tu aporte debe ser original y compatible con la licencia **MIT** del repositorio.

---

## Reporte de Errores, Sugerencias y Seguridad

- **Bugs:** Usa la plantilla [Bug Report](./.github/ISSUE_TEMPLATE/bug_report.md).
- **Nuevas funcionalidades:** Usa la plantilla [Feature Request](./.github/ISSUE_TEMPLATE/feature_request.md).
- **Propuesta de nueva herramienta:** Usa la plantilla [New Tool](./.github/ISSUE_TEMPLATE/new_tool.md).
- **Vulnerabilidades de seguridad:** **No** abras un Issue público. Envía un reporte privado a `contacto@serakdepmsstudios.com` con el asunto `SECURITY`.
- **Propiedad intelectual y DMCA:** Consulta [.com/legal/dmca.html](https://serakdepmsstudios.com/legal/dmca.html) o [.org/legal/dmca.html](https://serakdepmsstudios.org/legal/dmca.html).

---

© 2026 SerakDepMS Studios · Serak Digital Mastery Studios Solutions