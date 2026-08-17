# Consola RX

Calculadora educativa de técnica radiográfica (kVp, estación de mA, tiempo de exposición y DFP/SID) por región anatómica, proyección y hábito corporal del paciente. Incluye notas de posicionamiento y rayo central para cada proyección.

Es una PWA (app web progresiva): se puede usar directo desde el navegador o instalarse en el celular/computadora como app, con funcionamiento offline tras la primera carga.

> Uso educativo, no clínico. Ver el aviso dentro de la app.

## Estructura del proyecto

```
consola-rx/
├── index.html          ← la app completa (HTML + CSS + JS en un solo archivo)
├── manifest.json        ← metadatos de instalación (nombre, íconos, colores)
├── sw.js                 ← service worker (caché para uso offline)
├── icons/
│   ├── icon-192.png
│   ├── icon-512.png
│   ├── icon-maskable-192.png
│   ├── icon-maskable-512.png
│   ├── apple-touch-icon.png
│   └── favicon-32.png
└── README.md
```

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub (puede ser público o privado con GitHub Pro/Team; Pages gratis requiere repo público en cuentas normales).
2. Sube todo el contenido de esta carpeta a la raíz del repositorio (no dentro de una subcarpeta), respetando la estructura de arriba.
3. Ve a **Settings → Pages**.
4. En **Source**, elige **Deploy from a branch**.
5. En **Branch**, selecciona `main` (o `master`) y la carpeta `/ (root)`. Guarda.
6. Espera 1-2 minutos. GitHub te dará una URL como:
   `https://tu-usuario.github.io/nombre-del-repo/`
7. Abre esa URL — ya debería cargar la app y (en Chrome/Edge/Android) mostrar el botón **"Instalar app"**.

### Actualizar la app después de cambios

Cada vez que subas cambios a `index.html`, sube el número de versión del caché en `sw.js`:

```js
const CACHE_NAME = 'consola-rx-v2'; // súbelo cada vez que publiques cambios
```

Esto obliga a los navegadores que ya instalaron la app a descargar la versión nueva en vez de servir la copia guardada en caché.

## Instalar la app

- **Android / Chrome / Edge (escritorio):** abre la URL, aparecerá el botón "Instalar app" en la parte superior, o el ícono de instalación en la barra de direcciones.
- **iPhone / iPad (Safari):** abre la URL → botón compartir (cuadro con flecha) → **"Agregar a pantalla de inicio"**. iOS no dispara el aviso automático de instalación, por eso el botón propio no aparece ahí; el atajo manual siempre funciona.
- **Acceso directo sin instalar:** cualquiera puede simplemente abrir la URL en el navegador y usarla ahí, sin instalar nada.

## Desarrollo local

No requiere build ni dependencias. Para probarlo localmente con service worker funcionando (los `file://` no activan service workers), levanta un servidor simple desde la carpeta del proyecto:

```bash
python3 -m http.server 8080
```

Y abre `http://localhost:8080` en el navegador.

## Próximas mejoras pendientes

- Imágenes de posicionamiento por región/proyección (fotos propias, no de libros de texto).
- Modo quiz para adivinar la técnica antes de verla.
- Historial de exposiciones calculadas guardado en el dispositivo.
- Ficha imprimible/PDF para llevar a prácticas clínicas.
- Comparar dos proyecciones lado a lado.
