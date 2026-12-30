---
trigger: always_on
---

# Navegación con BloodBrowser

<!-- rule id=blood-browser/use-blood-browser-first -->
- Cuando una tarea requiera un navegador, usá primero BloodBrowser (`blood-browser`) para navegar, inspeccionar, probar interacciones y tomar capturas en sitios públicos y aplicaciones locales.
  - Consultá `blood-browser --help` para elegir el comando.

<!-- rule id=blood-browser/use-user-chrome-for-private-session -->
- Usá el Google Chrome del usuario si una página privada o un inicio de sesión necesita su sesión existente y BloodBrowser no puede usarla.
  - Abrí una pestaña nueva y preservá sus otras pestañas y sesiones.
  - Si hace falta ingresar credenciales u OTP, pedile al usuario que lo haga.

<!-- rule id=blood-browser/explain-technical-fallback -->
- Si BloodBrowser no está disponible o hay otro impedimento técnico, explicá qué falló antes de recurrir a una herramienta de navegador disponible que cubra la operación.
  - Aplicá los límites de acceso de `browser-before-user-questions.md`.
