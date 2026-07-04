# DigiStock

Aplicación web desarrollada por Mazttek para presentar DigiStock, una propuesta orientada a la gestión de inventario y soluciones empresariales. El repositorio contiene el código fuente Angular; la versión compilada se publica desde la rama `gh-pages`.

## Demo

[Ver aplicación publicada](https://jesusacastillo.github.io/DigiStock/)

## Funcionalidades

- Presentación del producto DigiStock y sus características.
- Secciones corporativas de productos, misión, visión, valores y equipo.
- Planes y precios presentados mediante componentes reutilizables.
- Navegación responsiva con páginas y rutas independientes.
- Animaciones de entrada y página personalizada para rutas inexistentes.

## Tecnologías

- Angular 21 y TypeScript.
- Angular Material y Angular CDK.
- RxJS.
- Font Awesome y Material Icons.
- AOS para animaciones.
- Vitest para pruebas.
- GitHub Pages para despliegue.

## Instalación

### Requisitos

- Node.js compatible con Angular 21.
- npm 11 o una versión compatible con el archivo de bloqueo.

### Desarrollo local

```bash
git clone https://github.com/JesusACastillo/DigiStock.git
cd DigiStock
npm ci
npm start
```

Abre `http://localhost:4200` en el navegador. El servidor recargará la aplicación cuando detecte cambios.

### Pruebas y build

```bash
npm test
npm run build
```

El build de producción se genera dentro de `dist/`.

## Capturas

### Identidad de DigiStock

![DigiStock](public/images/DigiStock.png)

### Sitio corporativo

![Vista del sitio](public/images/site.jpg)

## Estructura

```text
DigiStock/
├── public/                 # Imágenes y recursos públicos
├── src/app/pages/          # Páginas y módulos funcionales
├── src/app/shared/         # Encabezados, pies y elementos compartidos
├── src/main.ts             # Punto de entrada
├── angular.json            # Configuración de Angular
└── package.json            # Scripts y dependencias
```

## Mejoras futuras

- Conectar los módulos de inventario con un backend documentado.
- Añadir pruebas de componentes y flujos críticos.
- Automatizar pruebas y despliegue mediante GitHub Actions.
- Eliminar artefactos y registros de build versionados.
- Ampliar la documentación con arquitectura y decisiones técnicas.

## Autor

**Jesús Castillo** — [GitHub](https://github.com/JesusACastillo)
