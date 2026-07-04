# DigiStock

Sitio corporativo estático para presentar DigiStock y las soluciones tecnológicas de Mazttek. Este repositorio contiene los artefactos compilados que se publican en GitHub Pages, no el código fuente original de la aplicación.

## Demo

[Ver sitio publicado](https://jesusacastillo.github.io/DigiStock/)

## Funcionalidades

- Presentación de la marca y su propuesta tecnológica.
- Secciones visuales para producto, empresa e infraestructura.
- Navegación responsiva.
- Página de error personalizada para GitHub Pages.

## Tecnologías

- Angular compilado para producción.
- JavaScript, HTML y CSS optimizados.
- Material Icons y tipografía Roboto.
- GitHub Pages.

## Instalación

Este repositorio distribuye una versión compilada. Para revisarla localmente:

```bash
git clone https://github.com/JesusACastillo/DigiStock.git
cd DigiStock
python -m http.server 8000
```

Abre `http://localhost:8000/DigiStock/`. Debido a que el build usa la ruta base `/DigiStock/`, algunos recursos pueden requerir servir la carpeta desde ese prefijo.

## Capturas

### Identidad de DigiStock

![DigiStock](images/DigiStock.png)

### Sitio corporativo

![Vista del sitio](images/site.jpg)

## Estructura

```text
DigiStock/
├── images/        # Recursos visuales
├── media/         # Medios generados por el build
├── index.html     # Entrada de la aplicación compilada
├── main-*.js      # Bundle principal
└── styles-*.css   # Estilos optimizados
```

## Mejoras futuras

- Mantener el código fuente en un repositorio o rama separada.
- Automatizar el despliegue con GitHub Actions.
- Corregir y validar la codificación UTF-8 de los textos publicados.
- Añadir pruebas de accesibilidad, SEO y rendimiento.

## Autor

**Jesús Castillo** — [GitHub](https://github.com/JesusACastillo)
