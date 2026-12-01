# Instrucciones para agentes de programación

1. Lee `SPEC.md` completo antes de escribir código. Es la fuente de verdad; no cambies requisitos en silencio.
2. Registra ambigüedades y decisiones como ADR en `docs/adr/` (usa `0000-template.md`) o como preguntas para el mantenedor.
3. Empieza por la fase P0 (spike). Propón `design.md`, `tasks.md` y una matriz requisito→test antes de implementar.
4. Genera primero contratos, fixtures y pruebas negativas; construye en vertical. Fija versiones y digests.
5. **Prohibido sin aprobación explícita del mantenedor:** `apply`/`destroy` sobre nubes reales, llamadas a plataformas de streaming reales, registro de cuentas y cualquier prueba con costo. CI usa simuladores.
6. Nunca incluyas credenciales reales, claves de stream ni URLs SRT con secretos en código, fixtures, logs o commits.
7. Cada cambio documenta: requisitos afectados, comandos de prueba ejecutados, resultados, limitaciones y riesgos.
8. No simules resultados de pruebas reales ni uses mocks como evidencia de un despliegue real.
