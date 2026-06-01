# Duo90

MVP de fantasy live de partido único.

## Stack

- Next.js
- React
- TypeScript
- Tailwind CSS
- Preparado para Supabase en siguientes fases

## Arranque local

```bash
npm install
npm run dev
```

Abre `http://localhost:3000`.

## Subir a GitHub

```bash
git init
git add .
git commit -m "Initial Duo90 MVP"
git branch -M main
git remote add origin <URL_DEL_REPOSITORIO>
git push -u origin main
```

## Notas

Esta versión empaqueta una demo funcional en cliente para validar el flujo principal:

1. Login demo.
2. Calendario de partidos.
3. Sala aleatoria, por código o creada.
4. Lobby.
5. Draft de 2 picks.
6. Boost previo.
7. Carta de un uso.
8. Directo simulado con eventos y ranking live.
9. Resumen final y feedback.

La conexión real a Supabase, salas persistentes y eventos en directo reales quedan preparados para la siguiente fase.
