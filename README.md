# GAOT 2026 - Proyecto HTML

Proyecto web que recrea el diseño de Figma "Región Sureste Ordenamiento Ecológico Territorial" para los estados de Campeche, Chiapas y Tabasco.

## 📁 Estructura del Proyecto

```
.
├── Proyecto HTML          # Archivo HTML principal
├── images/                 # Carpeta con las imágenes (mapas)
│   ├── mapa-1-1-*.png
│   ├── mapa-3-1-*.png
│   └── mapa-5-1-*.png
└── README.md              # Este archivo
```

## 🚀 Cómo usar

### Opción 1: Abrir directamente
Simplemente abre el archivo `Proyecto HTML` en tu navegador.

### Opción 2: Servidor local
Si quieres usar un servidor local (recomendado):

```bash
# Con Python 3
python -m http.server 8000

# Con Node.js (http-server)
npx http-server

# Con PHP
php -S localhost:8000
```

Luego abre: `http://localhost:8000/Proyecto%20HTML`

## 📤 Compartir en GitHub

### Pasos para subir a GitHub:

1. **Crear un repositorio en GitHub**
   - Ve a [github.com](https://github.com) y crea un nuevo repositorio
   - No inicialices con README, .gitignore o licencia

2. **Inicializar Git localmente** (si no lo has hecho):
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Proyecto GAOT 2026"
   ```

3. **Conectar con GitHub**:
   ```bash
   git remote add origin https://github.com/TU-USUARIO/TU-REPOSITORIO.git
   git branch -M main
   git push -u origin main
   ```

4. **Habilitar GitHub Pages** (opcional, para ver el sitio en línea):
   - Ve a Settings > Pages en tu repositorio
   - Selecciona la rama `main` y la carpeta `/ (root)`
   - Tu sitio estará disponible en: `https://TU-USUARIO.github.io/TU-REPOSITORIO/Proyecto%20HTML`

## 📝 Notas Importantes

- **Rutas relativas**: Las imágenes usan rutas relativas (`images/...`), por lo que funcionarán correctamente en GitHub
- **Enlaces**: Los enlaces actualmente apuntan al diseño de Figma. Puedes cambiarlos editando el archivo HTML
- **Fuente**: El proyecto usa la fuente "Instrument Sans" desde Google Fonts

## 🔗 Enlaces en el Proyecto

Los siguientes elementos tienen hipervínculos (actualmente apuntan a Figma):
- "Consulta el mapa interactivo..."
- Todos los botones "Portal" (CONABIO, SNSP, INEGI, CONAPO, Atlas Nacional de Riesgos)
- "Bitácora"
- "Bases de datos"
- "Lista de cotejo"

## 📦 Archivos Incluidos

- `Proyecto HTML`: Archivo HTML principal con todo el diseño
- `images/`: Carpeta con las imágenes de los mapas descargadas desde Figma

## 🛠️ Tecnologías

- HTML5
- CSS3
- Google Fonts (Instrument Sans)
- Diseño responsive con posicionamiento absoluto basado en Figma

## 📄 Licencia

Este proyecto es parte del curso GAOT 2026-1 de la Facultad de Ingeniería, UNAM.

