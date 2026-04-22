# 🗂️ Portafolio Web — Data Analyst
### Guía de personalización y despliegue

---

## 📁 Estructura de archivos

```
portfolio/
├── index.html          ← Página principal (toda la estructura)
├── css/
│   └── styles.css      ← Todos los estilos visuales
├── js/
│   └── main.js         ← Animaciones, filtros, formulario
├── assets/
│   └── img/            ← Aquí van tus imágenes y foto
└── README.md           ← Esta guía
```

---

## ✏️ Cómo personalizar

### 1. Tus datos personales (`index.html`)

Busca y reemplaza estas cadenas en el archivo:

| Buscar                          | Reemplazar con                    |
|----------------------------------|-----------------------------------|
| `Ana González`                  | Tu nombre completo                |
| `ana.gonzalez@email.com`        | Tu email profesional              |
| `tu-perfil` (LinkedIn)          | Tu URL de LinkedIn                |
| `tu-usuario` (GitHub/Kaggle)    | Tu usuario de GitHub / Kaggle     |
| `Lima, Perú`                    | Tu ciudad                         |
| `AG.` (logo nav/footer)         | Tus iniciales                     |

### 2. Tu foto profesional

1. Coloca tu foto en `assets/img/foto.jpg` (recomendado: 600×800px, fondo neutro)
2. En `index.html`, dentro de `<div class="about__photo-wrap">`, reemplaza el bloque `<div class="about__photo-placeholder">...</div>` con:
   ```html
   <img src="assets/img/foto.jpg" alt="Tu nombre" class="about__photo">
   ```

### 3. Tus habilidades y porcentajes (`index.html`)

En la sección `#habilidades`, cada habilidad tiene un atributo `data-w` que indica el porcentaje de la barra:
```html
<div class="skill-fill" data-w="93"></div>  ← 93%
```
Ajusta estos valores según tu nivel real.

### 4. Tus proyectos (`index.html`)

Cada `<article class="project-card">` representa un proyecto. Para agregar uno nuevo, copia una tarjeta existente y modifica:

- `data-cat="eda dashboard"` → categoría para el filtro (eda, dashboard, ml, sql)
- `--card-color: #HEX` → color del header de la tarjeta
- Título, problema, metodología, resultados
- Los href de los botones GitHub y demo

### 5. Formulario de contacto

El formulario usa **Formspree** (gratuito hasta 50 envíos/mes):
1. Crea cuenta en https://formspree.io
2. Crea un nuevo formulario y copia el ID
3. En `index.html`, cambia el `action` del formulario:
   ```html
   <form action="https://formspree.io/f/TU_ID_REAL" method="POST">
   ```
4. En `js/main.js`, descomenta el bloque `fetch` y comenta la simulación

### 6. CV descargable

1. Coloca tu CV en `assets/CV_Tu_Nombre_DataAnalyst.pdf`
2. Actualiza el enlace en el nav:
   ```html
   <a href="assets/CV_Tu_Nombre_DataAnalyst.pdf" download>
   ```

### 7. Colores y tema (`css/styles.css`)

Los colores principales están en `:root`. Para cambiar el color de acento (por defecto cyan):
```css
:root {
  --accent: #00D4FF;      ← Cambia este color
  --accent-20: rgba(0,212,255,0.15);
  --accent-10: rgba(0,212,255,0.08);
  --accent-glow: 0 0 40px rgba(0,212,255,0.2);
}
```

---

## 🚀 Cómo publicar gratis

### Opción A: GitHub Pages (más sencilla, gratis)

1. Crea un repositorio en GitHub: `tu-usuario.github.io`
2. Sube todos los archivos al repositorio
3. Ve a Settings → Pages → Source: main branch
4. Tu sitio estará en `https://tu-usuario.github.io`

### Opción B: Vercel (recomendada, más rápida)

1. Crea cuenta en https://vercel.com con tu GitHub
2. "New Project" → importa tu repositorio
3. Click "Deploy" — listo en 2 minutos
4. Configura tu dominio personalizado gratis o desde $10/año

### Opción C: Netlify

1. Ve a https://netlify.com
2. Arrastra y suelta la carpeta `portfolio/` directo en el dashboard
3. Despliega instantáneamente con URL tipo `tu-nombre.netlify.app`

---

## 🌐 Dominio personalizado

Registra `tu-nombre.com` o `tu-nombre.dev` en:
- **Namecheap**: ~$10/año (recomendado)
- **Google Domains**: ~$12/año
- **Porkbun**: ~$9/año

---

## 📊 Integrar dashboards reales

### Tableau Public
```html
<div class='tableauPlaceholder'>
  <object class='tableauViz'>
    <param name='host_url' value='https%3A%2F%2Fpublic.tableau.com%2F'/>
    <param name='name' value='TU_WORKBOOK/TU_DASHBOARD'/>
  </object>
</div>
<script src='https://public.tableau.com/javascripts/api/viz_v1.js'></script>
```

### Power BI
Desde tu reporte en Power BI Service: File → Embed → Iframe. Copia el código y pégalo en la tarjeta del proyecto.

### Streamlit
Usa un `<iframe src="https://tu-app.streamlit.app" width="100%" height="600">` dentro de la tarjeta.

---

## 📈 SEO básico

Antes de publicar, actualiza en `index.html`:
```html
<meta name="description" content="Portafolio de TU NOMBRE, Data Analyst especializado en...">
<meta property="og:title" content="TU NOMBRE — Data Analyst Portfolio">
<title>TU NOMBRE — Data Analyst</title>
```

---

## 🛠️ Agregar nuevos proyectos

1. Copia una tarjeta `<article class="project-card">` existente
2. Pégala dentro de `<div class="projects__grid">`
3. Modifica el contenido
4. ¡No necesitas tocar CSS ni JavaScript!

---

## 📞 Soporte

Para personalización avanzada o preguntas, consulta:
- MDN Web Docs: https://developer.mozilla.org
- Formspree docs: https://help.formspree.io
- Vercel docs: https://vercel.com/docs

---

*Portfolio template creado con HTML5, CSS3 vanilla y JavaScript puro. Sin dependencias ni frameworks — abre directo en el navegador.*
