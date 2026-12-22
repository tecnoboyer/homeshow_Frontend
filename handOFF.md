# Handoff: Frontend mínimo para tareas domésticas (Dashboard protegido por token)

## Contexto y restricción principal
- App familiar para asignar/validar tareas domésticas con recompensa al completar.
- Objetivo UX: **cero estímulo de celular**. El dashboard es una vista fija/kiosco sin feed, sin animaciones de casino, sin rankings ni notificaciones push.
- La captura de evidencia (foto del "después" + audio opcional procesado con Whisper en backend) ocurre fuera del dashboard; el frontend solo consulta, filtra y aprueba/rechaza.

## Stack objetivo (mínimo)
- HTML + CSS minimalista + JS vanilla (o React/Vite si ya existe repo), sin librerías de UI pesadas.
- Autenticación por **token** (Bearer token o `X-Task-Token` ingresado en pantalla de acceso y guardado en `sessionStorage` o memoria; evitar hardcodearlo en el bundle).
- Si se sirve en LAN/HTTP local, indicar explícitamente la limitación de TLS y cómo migrar a HTTPS/reverse proxy.

## Contrato API esperado (ajustar a tu backend real)
- `GET /api/tasks?status=pending_review` -> lista de tareas (`id`, `title`, `assignee`, `reward`, `status`, `photo_url`, `transcript_optional`, `created_at`).
- `POST /api/tasks/{id}/approve` -> aprueba tarea y dispara recompensa.
- `POST /api/tasks/{id}/reject` -> rechaza con motivo corto opcional.
- `POST /api/tasks` -> crear tarea (`title`, `assignee`, `reward`, `due_date`).
- Todas las rutas requieren `Authorization: Bearer <TOKEN>` (responder `401` si falta/expira).

## Alcance del MVP (no agregar extras)
1. Pantalla/modal de token (con botón "Limpiar sesión").
2. Lista compacta de tareas pendientes + filtro simple (`pending_review`, `approved`, `rejected`).
3. Vista de evidencia: miniatura de foto + transcripción de audio (si existe) + botones `Aprobar` / `Rechazar`.
4. Formulario mínimo para crear tarea.
5. Manejo claro de `401` (pedir token de nuevo), `404/409` y estado vacío.

## Entregables pedidos en esta sesión
- Árbol de archivos mínimo.
- Código funcional listo para probar contra el backend.
- Comandos exactos para levantar en local y verificar con `curl` (sin secrets reales).