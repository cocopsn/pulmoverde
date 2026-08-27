# PulmoVerde

Sitio del CBAM con un **bot RAG** (OpenAI `gpt-4o-mini` + embeddings sobre Supabase)
y un **panel de administración** para curar su base de conocimiento.
Next.js 16 (App Router) · TypeScript · Tailwind · Supabase · desplegado en Vercel.

> 🔴 **Este repositorio es PÚBLICO.** No se escriben credenciales aquí — ni completas
> ni en prefijo. Verificado el 2026-08-27: el historial completo no contiene ninguna.

## Rutas

| Ruta | Qué es |
|---|---|
| `/` | Sitio público |
| `/admin` | Panel de administración (login por contraseña, cookie httpOnly de 8 h) |
| `POST /api/chat` | El bot RAG |
| `POST /api/compromisos` | Alta de compromisos |
| `POST /api/admin/login` | Login del panel |
| `GET/POST /api/admin/documents` | Curación de la base de conocimiento |
| `POST /api/admin/reindex` | Re-generación de embeddings |
| `GET /api/admin/stats` | Métricas del panel |

## Arranque

```bash
npm install
npm run dev        # http://localhost:3000
```

La página de entrada es `src/app/page.tsx` (este proyecto usa `src/`).

## Configuración

Las cinco variables y el orden de los pasos están en **[`SETUP.md`](SETUP.md)**:
migración de Supabase → variables en Vercel → primer deploy → carga del conocimiento.

`ADMIN_PASSWORD` **no tiene valor por defecto**: si falta, `isAdminAuthed()` devuelve
`false` y el panel rechaza todo (`src/lib/admin-auth.ts:7-8`). Falla cerrado a propósito.

## Base de datos

`supabase/migrations/001_rag_documents.sql` crea `rag_documents` (base de conocimiento)
y `chat_conversations` (registro de preguntas), con RLS: lectura pública, escritura solo
con `service_role`.
