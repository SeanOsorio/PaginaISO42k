# UNE-ISO/IEC 42001 - Gestión de Inteligencia Artificial

Página web interactiva construida con React (usando CDN) para mostrar y especificar información completa sobre la certificación **UNE-ISO/IEC 42001** de AENOR, que asegura una gestión responsable y transparente de la inteligencia artificial en las organizaciones.

## 📋 Descripción

Esta es una página web de una sola página (SPA) que proporciona información exhaustiva sobre UNE-ISO/IEC 42001, incluyendo:

- **Descripción General**: 6 áreas clave - Propósito, gestión de riesgos IA, cumplimiento legal, aplicabilidad, IA responsable e integración ISO
- **Alcance**: Requisitos específicos del SGIA, ciclo de vida de IA, estructura de alto nivel adaptada a IA
- **Beneficios**: Cumplimiento normativo, gestión de riesgos, confianza, operacionales, estratégicos y éticos
- **Implementación**: 10 pasos detallados con timeline, desde gap analysis hasta mantenimiento continuo
- **Dashboard de Activos**: Panel interactivo con visualizaciones de activos de información, vulnerabilidades y amenazas
  - 📊 Métricas clave (Total activos, activos críticos, riesgo promedio, valoración promedio)
  - 📈 Gráficas de barras interactivas (Distribución por nivel, tipo, riesgo, vulnerabilidades, amenazas)
  - 🔍 Filtros y búsqueda en tiempo real
  - 📋 Tablas detalladas de inventario con 8 activos de información
  - ⚠️ Gestión de 6 vulnerabilidades y 12 amenazas identificadas
- **Recursos**: Documentación oficial, formación AENOR, herramientas MLOps, marcos regulatorios (AI Act, GDPR)

## 🚀 Cómo Usar

### Opción 1: Abrir directamente en el navegador

Simplemente haz doble clic en el archivo `index.html` o ábrelo con tu navegador favorito.

### Opción 2: Usar un servidor local (recomendado)

Para evitar problemas de CORS y tener una mejor experiencia:

#### Con Python:
```powershell
# Python 3
python -m http.server 8000

# Luego abre http://localhost:8000 en tu navegador
```

#### Con Node.js (npx):
```powershell
npx http-server -p 8000

# Luego abre http://localhost:8000 en tu navegador
```

#### Con la extensión Live Server de VS Code:
1. Instala la extensión "Live Server" en VS Code
2. Haz clic derecho en `index.html`
3. Selecciona "Open with Live Server"

## 🛠️ Tecnologías Utilizadas

- **React 18** (vía CDN de unpkg.com)
- **ReactDOM 18** (vía CDN)
- **Babel Standalone** (para transpilar JSX en el navegador)
- **CSS3** con variables personalizadas y diseño responsive
- **JavaScript ES6+**

## 📁 Estructura de Archivos

```
ISO43k/
├── index.html          # Página principal con React
├── styles.css          # Estilos CSS personalizados
└── README.md           # Este archivo
```

## ✨ Características

- ✅ Navegación por pestañas interactiva (6 secciones)
- ✅ Dashboard completo de activos de información
- ✅ Gráficas de barras dinámicas con datos reales
- ✅ Tablas interactivas con filtros y búsqueda
- ✅ Visualización de vulnerabilidades y amenazas
- ✅ Métricas y KPIs en tiempo real
- ✅ Diseño responsive (se adapta a móviles y tablets)
- ✅ Animaciones suaves
- ✅ Timeline visual para implementación
- ✅ Tarjetas informativas organizadas
- ✅ Sin dependencias locales (usa CDNs)
- ✅ Fácil de desplegar (solo archivos estáticos)

## 🎨 Personalización

### Cambiar colores:

Edita las variables CSS en `styles.css`:

```css
:root {
    --primary-color: #2563eb;      /* Color principal */
    --secondary-color: #10b981;    /* Color secundario */
    --text-color: #1f2937;         /* Color del texto */
    --bg-color: #f9fafb;           /* Color de fondo */
}
```

### Agregar o modificar contenido:

Edita el archivo `index.html` y busca los componentes de React (funciones como `OverviewSection`, `BenefitsSection`, etc.) dentro del `<script type="text/babel">`.

## 🌐 Despliegue

Esta página puede ser desplegada fácilmente en:

- **GitHub Pages**: Sube los archivos a un repositorio y activa GitHub Pages
- **Netlify**: Arrastra la carpeta a Netlify Drop
- **Vercel**: Conecta tu repositorio o usa Vercel CLI
- **AWS S3**: Sube los archivos como sitio web estático
- **Cualquier hosting web**: Sube los archivos vía FTP/SFTP

## 📝 Notas Importantes

- Esta página es con **fines informativos y educativos**
- Para certificación oficial UNE-ISO/IEC 42001, consulta [AENOR](https://www.aenor.com) o [ISO.org](https://www.iso.org)
- La norma ISO/IEC 42001:2023 es el primer estándar internacional certificable para gestión de IA
- No se requiere instalación de Node.js ni npm - funciona directamente en el navegador
- Contenido actualizado según la norma vigente y el AI Act de la UE

## 🔧 Solución de Problemas

**Problema**: La página no carga correctamente
- **Solución**: Asegúrate de tener conexión a internet (se cargan librerías desde CDN)

**Problema**: Los estilos no se aplican
- **Solución**: Verifica que `styles.css` esté en la misma carpeta que `index.html`

**Problema**: Error de CORS al abrir localmente
- **Solución**: Usa un servidor local (ver sección "Cómo Usar")

## 📄 Licencia

Este proyecto es de código abierto y está disponible para uso educativo y personal.

## 👨‍💻 Autor

Creado con ❤️ usando React y JavaScript

---

**Fecha de creación**: Octubre 2025
