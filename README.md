# Nexus Hardware · Tienda de piezas de PC

Tienda en línea de componentes de computadora con catálogo, carrito, armador de PC, rastreo de pedidos, facturación y panel de administración.

**Demo:** https://maresdevops.github.io/sistema-piezas/

## Funcionalidades

- **Catálogo y detalle de producto**, con reseñas y calificaciones de los usuarios.
- **Carrito y checkout**, con pedidos guardados en Firestore.
- **Armador de PC:** elige una pieza por categoría y arma tu equipo.
- **Rastreo de pedidos** por código, con historial de estatus.
- **Mis compras y facturación:** captura de datos fiscales (RFC, régimen, uso de CFDI).
- **Autenticación** con Firebase Auth y roles de usuario y administrador.
- **Panel de administración:** dashboard con gráficas (Recharts) y gestión de productos, pedidos y usuarios.

## Tecnologías

React 19 · Vite · React Router · Tailwind CSS 4 · Firebase (Auth y Firestore) · Recharts · lucide-react

## Rutas principales

| Ruta | Descripción |
| --- | --- |
| `/` | Catálogo |
| `/producto/:id` | Detalle del producto |
| `/builder` | Armador de PC |
| `/rastreo` | Rastreo de pedidos |
| `/mis-compras` | Historial de compras |
| `/facturacion` | Datos de facturación |
| `/admin` | Panel de administración (productos, pedidos y usuarios) |

## Cómo ejecutarlo

```bash
npm install
npm run dev
```

Otros comandos:

- `npm run build`: genera la versión de producción en `dist/`.
- `npm run deploy`: publica `dist/` en GitHub Pages.
- `npm run deploy:firebase`: publica en Firebase Hosting.

La configuración de Firebase está en `src/firebase.js`.

---

Desarrollado por [Jorge Mares](https://maresdevops.github.io).
