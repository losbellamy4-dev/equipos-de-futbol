# Andalucía FC — Mapa interactivo de los equipos andaluces

Proyecto educativo web realizado con HTML, CSS y JavaScript, sin dependencias de instalación.

## Ver la web
Abre `index.html` en un navegador o activa GitHub Pages:
1. Entra en **Settings → Pages**.
2. En **Build and deployment**, selecciona **Deploy from a branch**.
3. Selecciona `main` y la carpeta `/(root)`.
4. Guarda los cambios. GitHub publicará la web en unos minutos.

## Contenido
- Portada animada con acceso al mapa.
- Mapa interactivo con las ocho provincias de Andalucía.
- Fichas individuales de los clubes principales seleccionados para cada provincia:
  - Sevilla — Real Betis Balompié
  - Málaga — Málaga CF
  - Cádiz — Cádiz CF
  - Córdoba — Córdoba CF
  - Granada — Granada CF
  - Huelva — Recreativo de Huelva
  - Jaén — Real Jaén CF
  - Almería — UD Almería
- Cada ficha incluye nombre destacado con colores del club, estadio, imágenes, datos básicos y enlace a la web oficial.
- Solo la ficha de Sevilla (Real Betis) incluye historia del equipo y enlace a su clasificación liguera, tal como se pidió.

## Imágenes
Las fotografías se buscan al abrir cada ficha mediante la API de Wikimedia Commons. Cuando hay resultados, se muestra la atribución y la licencia que proporciona Commons. La búsqueda puede devolver fotografías históricas: la imagen de equipo no garantiza representar la plantilla de la temporada actual. Para confirmar jugadores y plantilla vigente, consulta la web oficial del club enlazada en cada ficha. La carga de estas imágenes requiere conexión a Internet.

## Mapa
El mapa es una representación esquemática interactiva para seleccionar provincias; no es un mapa cartográfico a escala.

## Tecnologías
HTML5, CSS3 y JavaScript vanilla. Google Fonts y Wikimedia Commons se cargan desde Internet.
