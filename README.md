# FoodMatch

Web de FoodMatch: encuentra en menos de un minuto los restaurantes de Palma que encajan con tus gustos, tu presupuesto y tu ubicación.

Publicada con GitHub Pages en <https://foodmatch-es.github.io/>.

## Funciones de la demo

- Filtros por tipo de cocina, presupuesto, dieta, ambiente, sabor, momento del día, valoración y distancia, con mapa.
- Cuestionario inicial de gustos, presupuesto y alergias que aplica los filtros.
- Preferencias guardadas entre visitas.
- Reservas de prueba (no se envían al restaurante) y lista "Mis reservas" para cancelarlas.
- Valoraciones propias con estrellas y comentario.
- Formulario de alta para restaurantes (abre el correo con la solicitud).

Todo lo que guarda el usuario se queda en `localStorage` de su navegador; no hay servidor.

## Estructura

| Archivo | Qué contiene |
| --- | --- |
| `index.html` | Página completa (HTML, CSS y JS sin dependencias de compilación). |
| `restaurantes.json` | Base de datos de locales que alimenta la demo y el mapa. |
| `assets/logo.png` | Logo oficial con fondo transparente. |
| `assets/favicon.svg` | Icono del logo (gorro de chef + pin) en vectorial. |
| `assets/apple-touch-icon.png` | Icono para la pantalla de inicio en móviles. |
| `assets/og-image.png` | Imagen de vista previa al compartir el enlace. |

### Campos de `restaurantes.json`

`n` nombre · `c` tipo de cocina · `p` precio (1–4) · `pm` precio medio en € (opcional) · `d` dietas · `e` ambiente · `s` sabor (opcional) · `m` momentos del día · `r` valoración · `rc` nº de reseñas · `la`/`ln` latitud y longitud · `ad` dirección · `id` place_id de Google Maps.

## Probar en local

`fetch` no funciona abriendo el archivo directamente, así que sirve la carpeta:

```bash
python3 -m http.server 8000
```

y abre <http://localhost:8000>.
