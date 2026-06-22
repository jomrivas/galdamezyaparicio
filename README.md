# Galdámez & Aparicio - Landing Page

Landing page profesional, minimalista y moderna para Galdámez & Aparicio - Servicios de Contabilidad, Auditoría y Capacitaciones.

## 📋 Contenido del Proyecto

```
proyecto/
├── index.html                # Archivo HTML principal
├── ./css/style.css           # Estilos CSS (profesional y responsive)
├── ./js/script.js            # Funcionalidad JavaScript
├── ./img/images/             # Carpeta para imágenes
│   ├── hero-image.jpg
│   ├── favicon_g&a.png
│   ├── logo-nav.png
│   ├── logotipo-nav.png
│   └── about-image.jpg
└── README.md                 # Este archivo
```

## 🚀 Características

- **Diseño Minimalista y Moderno**: Respeta la línea gráfica del brandbook de G&A
- **Fully Responsive**: Funciona perfectamente en desktop, tablet y mobile
- **Colores Profesionales**: Basados en la paleta corporativa (#0b47bd, #001f5c, etc.)
- **Accesibilidad**: Cumple con estándares WCAG 2.1
- **Optimizado para SEO**: Estructura semántica y meta tags
- **Sin Dependencias Externas**: Solo HTML, CSS y JavaScript vanilla
- **Animaciones Suaves**: Scroll effects y transiciones elegantes
- **Formulario de Contacto**: Validación integrada

## 📁 Estructura de Archivos

### index.html
Contiene la estructura semántica completa de la página:
- Navbar sticky con navegación
- Hero section con CTA
- Sección de servicios (3 tarjetas)
- Sección "Sobre Nosotros"
- Estadísticas de la empresa
- Formulario de contacto
- Footer con información

### style.css
- Variables CSS para colores, espaciado y sombras
- Sistema de tipografía consistente
- Componentes reutilizables (botones, cards, etc.)
- Media queries responsive (768px, 480px)
- Animaciones y transiciones
- Accesibilidad (focus-visible, reduced-motion)

### script.js
- Menú móvil funcional
- Validación de formulario
- Notificaciones toast
- Intersection Observer para animaciones
- Scroll effects en navbar
- Lazy loading de imágenes
- Animación de contadores

## 🖼️ Imágenes Requeridas

Crea una carpeta llamada `images/` en la raíz del proyecto y agrega:

1. **hero-image.jpg** (440x400px mínimo)
   - Imagen profesional para el hero section
   - Recomendado: fotografía del equipo o oficina

2. **about-image.jpg** (440x400px mínimo)
   - Imagen para sección "Sobre Nosotros"
   - Recomendado: profesionales en acción o equipo

### Optimización de Imágenes
```
# Usar herramientas online:
- TinyPNG (compresión PNG/JPG)
- ImageOptim (macOS)
- FileOptimizer (Windows)
- ImageMagick (línea de comandos)

Tamaños recomendados:
- Hero image: 600x400px @ 80KB máximo
- About image: 600x400px @ 80KB máximo
```

## 🌐 Instalación

### Opción 1: Hosting Tradicional (Recomendado)

1. **Obtener Hosting**
   - Proveedores: Hostinger, Bluehost, SiteGround, Namecheap
   - Mínimos requeridos: PHP 7.4, soporte HTTPS

2. **Subir Archivos**
   - Conectar via FTP/SFTP
   - Subir `index.html`, `style.css`, `script.js`
   - Crear carpeta `/images` y subir imágenes

3. **Estructura en Servidor**
   ```
   public_html/
   ├── index.html
   ├── style.css
   ├── script.js
   └── images/
   ```

### Opción 2: GitHub Pages (Gratis)

1. Crear repositorio en GitHub
2. Subir archivos
3. Activar GitHub Pages en Settings
4. Dominio: `username.github.io/repo-name`

### Opción 3: Netlify (Gratis con dominio)

1. Conectar repositorio GitHub
2. Configurar build settings
3. Desplegar automático en cada push
4. Conectar dominio personalizado

### Opción 4: Vercel (Gratis)

1. Importar proyecto desde GitHub
2. Configurar automáticamente
3. Deploy en segundos
4. Soporte para dominio personalizado

## 🔧 Configuración Personalizada

### Cambiar Colores

Edita las variables en `style.css`:

```css
:root {
    --color-primary: #0b47bd;        /* Azul principal */
    --color-primary-dark: #001f5c;   /* Azul oscuro */
    --color-dark: #111b34;           /* Muy oscuro */
    /* ... más variables ... */
}
```

### Cambiar Tipografía

```css
--font-primary: 'Tu Font Aquí', sans-serif;
--font-secondary: 'Tu Font Secundaria', sans-serif;
```

### Personalizar Contenido

Edita `index.html`:
- Teléfonos: Busca `(+503) 7887 1483`
- Email: Busca `consultoria@galdamezyaparicio.com`
- Dirección: Busca `Colonia Utila`
- Servicios: Edita las 4 cards en sección `#servicios`

### Agregar Google Analytics

En `index.html`, antes de `</head>`:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_ID"></script>
<script>
    window.dataLayer = window.dataLayer || [];
    function gtag(){dataLayer.push(arguments);}
    gtag('js', new Date());
    gtag('config', 'GA_ID');
</script>
```

## 📝 Formulario de Contacto

Actualmente, el formulario muestra una notificación simulada. Para funcionalidad real:

### Opción A: Formspree (Recomendado)

1. Ir a https://formspree.io
2. Registrarse y crear nuevo formulario
3. Copiar endpoint
4. Reemplazar en `script.js`:

```javascript
fetch('https://formspree.io/f/YOUR_ID', {
    method: 'POST',
    body: new FormData(contactForm),
    headers: {
        'Accept': 'application/json'
    }
})
```

### Opción B: Netlify Forms

1. Agregar atributo en `<form>`:
   ```html
   <form name="contact" method="POST" netlify>
   ```
2. Netlify procesa automáticamente

### Opción C: EmailJS

1. Registrarse en https://www.emailjs.com
2. Copiar credenciales
3. Integrar con script en `script.js`

## 🔒 SSL/HTTPS

**Obligatorio en 2026:**
- Todos los hosting modernos incluyen SSL gratis (Let's Encrypt)
- El protocolo se activa automáticamente
- No hay costo adicional

## ✅ Checklist Pre-Lanzamiento

- [ ] Subir todas las imágenes en carpeta `/images`
- [ ] Verificar que todas las imágenes cargan correctamente
- [ ] Cambiar teléfonos, email y dirección
- [ ] Prueba en mobile, tablet y desktop
- [ ] Verificar formulario funciona
- [ ] Prueba todos los enlaces internos
- [ ] Configurar dominio personalizado
- [ ] Activar HTTPS/SSL
- [ ] Agregar Google Analytics
- [ ] Crear sitemap.xml
- [ ] Verificar robots.txt
- [ ] Test de velocidad (Google PageSpeed Insights)

## 📊 Métricas de Rendimiento

Benchmarks esperados:
- **Lighthouse Desktop**: 90+ (Performance)
- **Lighthouse Mobile**: 85+ (Performance)
- **Core Web Vitals**: Todos en "Good"
- **Tiempo de carga**: < 2.5 segundos

Optimizaciones aplicadas:
- Minificación automática (si usas Netlify/Vercel)
- Lazy loading de imágenes
- CSS crítico inlined
- JavaScript async/defer
- Compresión gzip

## 🎨 Customización Avanzada

### Agregar Secciones Nuevas

Estructura básica de sección:

```html
<section id="nueva-seccion" class="nueva-seccion">
    <div class="container">
        <div class="section-header">
            <h2>Título</h2>
            <p>Descripción</p>
        </div>
        <!-- Contenido -->
    </div>
</section>
```

### Agregar Efectos de Scroll

Los observadores ya están configurados. Solo agrega:

```css
.nuevo-elemento {
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.6s ease-out, transform 0.6s ease-out;
}
```

## 🆘 Troubleshooting

**Las imágenes no cargan**
- Verificar ruta: `/images/imagen.jpg`
- Verificar permisos (644 o 755)
- Comprobar extensión (jpg, png, etc.)

**Formulario no funciona**
- Verificar consola del navegador (F12)
- Implementar servicio de email (Formspree, Netlify)

**Menú móvil no se abre**
- Verificar JavaScript en consola
- Limpiar caché del navegador

**Estilos no aplican**
- Verificar ruta a `style.css`
- Hard refresh: Ctrl+Shift+R (Windows) o Cmd+Shift+R (Mac)

## 📞 Contacto y Soporte

www.jomrivas.com.

## 📄 Licencia

Este proyecto es de uso exclusivo de Galdámez & Aparicio.

---

**Versión**: 1.0.0  
**Última actualización**: 2026  
**Compatibilidad**: Todos los navegadores modernos (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+)
