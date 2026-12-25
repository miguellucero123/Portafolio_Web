# Portafolio Web — Marca Personal (MetGo3D)

Portafolio web personal de **Miguel Lucero**, orientado al perfil de **Data Analyst**. El
repositorio reúne el sitio del portafolio, varios dashboards interactivos construidos con
[Plotly](https://plotly.com/) y los entregables de las lecciones del curso sobre los que se
fue iterando la marca personal (**MP**) y el proyecto **MetGo3D** (aplicaciones
meteorológicas a medida para minería y agricultura).

## Contenido del repositorio

### Páginas y recursos en la raíz

| Archivo / carpeta | Descripción |
| --- | --- |
| `dashboard_marca_personal.html` | Dashboard de la estrategia de marca personal (cronograma, proyección, matriz de riesgos) generado con Plotly. |
| `dashboard_metgo.html` | Dashboard con la variante MetGo del tablero de marca personal. |
| `leccion3.html` | Actividad de la Lección 3: estilos responsivos con `CSS/styles.css`. |
| `Dashboard_MP.ipynb` | Notebook de Jupyter que genera los dashboards (**MP = Marca Personal**) con `plotly`, `pandas` y `numpy`. |
| `METGO_3D.JPG` | Imagen de identidad visual usada en las páginas. |
| `CSS/` | Hoja de estilos de las lecciones (`styles.css`). |
| `assets/` | Recursos compartidos (`css/`, `js/`) de los dashboards. |
| `js/` | Scripts de apoyo (`dashboard.js`). |

### Carpetas de módulos y versiones del portafolio

| Carpeta | Descripción |
| --- | --- |
| `m2l4/` | Entregable del Módulo 2, Lección 4: dashboard de marca personal con estilo corporativo. |
| `m2l5/` | Entregable del Módulo 2, Lección 5: mini-sitio completo (`index.html`, `cv.html`, dashboard y el notebook `Dashboard_MP.ipynb`). |
| `Portafolio_1Web/` | Versión más completa del sitio del portafolio MetGo3D: `index.html`, `cv.html`, `formulario_contacto.html` y `dashboard_marca_personal.html`, con sus propios `assets/`. |

## Tecnologías utilizadas

- **HTML5** y **CSS3** para las páginas y los estilos responsivos.
- **JavaScript** para la interacción en el navegador.
- **Plotly** para los gráficos de los dashboards.
- **Python** (`pandas`, `numpy`, `plotly`) en el notebook `Dashboard_MP.ipynb`.

## Uso local

```bash
# Clonar el repositorio
git clone https://github.com/miguellucero123/Portafolio_Web.git
cd Portafolio_Web

# Abrir cualquiera de las páginas en el navegador, por ejemplo:
#   dashboard_marca_personal.html
#   Portafolio_1Web/index.html
```

Para regenerar los dashboards desde el notebook:

```bash
pip install plotly pandas numpy
jupyter notebook Dashboard_MP.ipynb
```

## Estructura resumida

```
.
├── README.md
├── .gitignore
├── Dashboard_MP.ipynb
├── dashboard_marca_personal.html
├── dashboard_metgo.html
├── leccion3.html
├── METGO_3D.JPG
├── CSS/ · assets/ · js/
├── m2l4/              # Módulo 2 · Lección 4
├── m2l5/              # Módulo 2 · Lección 5
└── Portafolio_1Web/   # Versión ampliada del portafolio MetGo3D
```

## Notas

- Este repositorio ya **no versiona** archivos comprimidos (`*.rar`), ni carpetas de
  configuración de editores (`.idea/`, `.vscode/`), ni los checkpoints de Jupyter
  (`.ipynb_checkpoints/`). El archivo [`.gitignore`](.gitignore) evita que vuelvan a subirse.
- Los dashboards HTML son autocontenidos (cargan Plotly desde CDN), por lo que pueden abrirse
  directamente en el navegador.
