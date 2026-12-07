# Respaldo previo a la migración

- `opportunities-2026-12-07.json`: las 17 oportunidades exactamente como están en `index.html` (commit de origen indicado en el archivo).
- SHA-256: `609e0ca7fe6aec992809155aea39239602c46f69f5a3c5f3a0533d1d48f3a9e4`
- Validación: 17 registros, 17 ids únicos, todos con campos completos y enlace o contacto.
- El estado "Ya postulé" vive en el navegador (`localStorage`, clave `postulado`) y se importará en el primer inicio de sesión tras la migración.
