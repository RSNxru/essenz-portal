<img src=".github/banner.png" alt="Essenz Portal: la entrada a los proyectos de Essenz" width="100%">

# Essenz Portal

![React](https://img.shields.io/badge/React-149ECA?style=flat-square&logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-0891B2?style=flat-square&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-249361?style=flat-square&logo=supabase&logoColor=white)

Frontend raíz del ecosistema Essenz (`essenz.cl/`). Es la **Landing** de
la marca + el **Hub "Essenz Master"**: tras iniciar sesión muestra tus
proyectos como *canales* y abre cada uno en su ruta del dominio.

- **Stack:** React 19 + Vite + Tailwind + Supabase (auth).
- **En línea:** <https://essenz-portal.vercel.app>
- **Canales:** se configuran en [`src/data/channels.js`](src/data/channels.js).
  Cada proyecto vive bajo `essenz.cl/...` (p.ej. `/InShop`, `/essenzplay`).
  Para agregar uno futuro, copia una casilla `soon`.

## Desarrollo

```bash
cp .env.example .env   # rellena tus claves de Supabase
npm install
npm run dev
```

> Las sesiones de Supabase se comparten entre el portal y los demás
> proyectos **solo si se sirven en el mismo origen** (detrás del gateway,
> `localhost:8080` en dev o `essenz.cl` en prod). En `npm run dev` cada app
> corre en un puerto distinto, así que ahí no se comparte la sesión.

## Despliegue

Se construye como imagen Nginx ([`Dockerfile`](Dockerfile)) y la orquesta
el compose maestro de `essenz-master-orchestrator`, detrás del gateway:

| Ruta pública        | App                |
|---------------------|--------------------|
| `essenz.cl/`        | Essenz Portal      |
| `essenz.cl/InShop`  | InShop (inventario)|
| `essenz.cl/WatchParty` | Watch Party (sala privada) |
| `essenz.cl/essenzplay` | EssenzPlay      |

## El ecosistema Essenz

| Repositorio | Qué hace |
| --- | --- |
| [essenz-master-orchestrator](https://github.com/RSNxru/essenz-master-orchestrator) | Gateway y Docker Compose que levantan los tres servicios |
| [essenz-auth](https://github.com/RSNxru/essenz-auth) | Usuarios, roles y tokens JWT |
| [essenz-notifications](https://github.com/RSNxru/essenz-notifications) | Envío por Email, Telegram, Discord y WhatsApp |
| [essenz-events](https://github.com/RSNxru/essenz-events) | Registro y procesamiento asíncrono de eventos |
| [essenz-securescan](https://github.com/RSNxru/essenz-securescan) | Escáner de dependencias vulnerables |
| **essenz-portal** (este repositorio) | Landing y acceso a los proyectos |

---

Hecho por [Jesús Ríos Valdivia](https://github.com/RSNxru). Más proyectos en [nxru.me](https://www.nxru.me).
