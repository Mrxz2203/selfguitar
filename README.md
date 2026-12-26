# SelfGuitar 🎸

Archivo personal de punteos y notas de guitarra. Organiza canciones por categoría → módulo (película/álbum/artista) → canción, con acceso rápido al video de referencia y a las notas/tabs de guitarra.

## Stack

- **React 19** + **Vite** — SPA con hot reload
- **React Router v6** — enrutamiento por parámetros dinámicos
- **Tailwind CSS v4** — vía plugin de Vite, sin `tailwind.config.js` ni `postcss.config.js`

## Requisitos

- Node.js 18+
- npm (o pnpm, ver nota abajo)

## Instalación

```bash
npm install
npm run dev
```

Abre `http://localhost:5173`.


## Arquitectura de carpetas

```
src/
├── assets/              # Imágenes (categorías, grupos, carrusel del Hero)
├── components/
│   ├── common/           # Componentes reusables (BackButton)
│   ├── layout/            # Header, Footer, Logo
│   ├── home/              # Hero, HeroCarousel, ModulesGrid
│   ├── category/          # GroupCard, SongCard
│   └── song/               # SongDetail
├── pages/                # Home, CategoryPage, GroupPage, SongPage
├── data/
│   └── songs.js           # Única fuente de datos del sitio
├── hooks/                # useCategory, useGroup, useSong, useInView
├── routes/
│   └── AppRouter.jsx      # Definición de rutas
├── App.jsx                # Layout raíz + scroll a anclas
├── main.jsx                # Punto de entrada, BrowserRouter
└── index.css                # Import de Tailwind + keyframes propios
```
