# Athena Venture - Web Oficial

## Descripción

Sitio web oficial de Athena Venture, empresa de desarrollo e incubación tecnológica especializada en mejora de procesos. La web incluye un sistema de gestión de proyectos con acceso diferenciado para administradores y clientes.

## Características Principales

### 🎨 Diseño y UX
- **Diseño moderno y responsivo** con paleta de colores profesional
- **Fuente Roboto** para mejor legibilidad
- **Animaciones suaves** y transiciones elegantes
- **Navegación intuitiva** con scroll suave
- **Compatible con móviles** y tablets

### 🚀 Funcionalidades
- **Página principal** con información de la empresa
- **Sección de servicios** enfocada en desarrollo a medida e incubación
- **Athena Lab** - Equipo de desarrollo con perfiles completos
- **Proyectos destacados** (SM y Vitech)
- **Alianzas estratégicas** con Microsoft, UNAP y CEDUC UCN
- **Formularios de contacto** para postulaciones y consultas
- **Countdown** para la convocatoria de incubación 2026 (Mayo 2026)

### 🔐 Sistema de Acceso
- **Login modal** con autenticación local
- **Dashboard diferenciado** por tipo de usuario
- **Acceso superadmin** para gestión completa
- **Acceso cliente** para visualización de proyectos

## Credenciales de Acceso

 ### Superadmin
 - **Usuario:** `admin`
 - **Contraseña:** `admin`
 - **Funcionalidades:** Gestión completa de proyectos, hitos, KPIs y documentación
 
 ### Clientes
 - **Proyecto SM:**
   - Usuario: `adminsm`
   - Contraseña: `admin`
 - **Proyecto Vitech:**
   - Usuario: `adminvitech`
   - Contraseña: `admin`

## Estructura del Proyecto

```
Web Athena V2/
├── index.html              # Página principal
├── Assent/
│   ├── css/
│   │   ├── style.css       # Estilos principales
│   │   ├── login.css       # Estilos del login
│   │   └── dashboard.css   # Estilos del dashboard
│   ├── js/
│   │   ├── main.js         # JavaScript principal
│   │   ├── login.js        # Sistema de login
│   │   └── dashboard.js    # Funcionalidad del dashboard
│   └── img/
│       ├── logos/          # Logos de Athena Venture
│       ├── convenios/      # Logos de alianzas
│       └── incubados/      # Imágenes de proyectos
└── README.md
```

## Funcionalidades del Dashboard

### Superadmin Dashboard
1. **Gestión de Proyectos**
   - Visualización de todos los proyectos
   - Edición de progreso y detalles
   - Vista general del estado

2. **Gestión de Hitos y KPIs**
   - Agregar nuevos hitos
   - Establecer porcentajes de progreso
   - Definir KPIs específicos
   - Seguimiento en tiempo real

3. **Gestión de Documentación**
   - Subir documentos por proyecto
   - Organización por tipo de archivo
   - Control de versiones
   - Eliminación de documentos

### Cliente Dashboard
1. **Vista de Proyecto**
   - Progreso general del proyecto
   - Hitos específicos del cliente
   - KPIs establecidos

2. **Documentación**
   - Descarga de documentos
   - Vista de fechas de actualización
   - Acceso de solo lectura

## Athena Lab - Equipo de Desarrollo

Athena Lab es nuestro equipo especializado de desarrollo tecnológico, enfocado en crear soluciones a medida para cada cliente.

### 👥 Integrantes del Equipo

1. **Catalina Castillo** - Diseñadora UX/UI & Desarrolladora
2. **Fernando Adasme** - Desarrollador Full Stack & Arquitecto de Datos
3. **Kevin Salinas** - Programador & Arquitecto de Datos
4. **Milenko Obilinovic** - Desarrollador Backend & Arquitecto de Datos

### 🎯 Enfoque de Athena Lab

- Desarrollo personalizado según necesidades específicas
- Metodologías ágiles para entregas rápidas
- Tecnologías de vanguardia
- Equipo multidisciplinario dedicado

## Tecnologías Utilizadas

- **HTML5** - Estructura semántica
- **CSS3** - Estilos modernos con variables CSS
- **JavaScript ES6+** - Funcionalidad interactiva
- **Font Awesome** - Iconografía
- **Google Fonts** - Tipografía Roboto

## Instalación y Uso

1. **Clonar o descargar** el proyecto
2. **Abrir** `index.html` en un navegador web
3. **Navegar** por las secciones de la web
4. **Acceder** al sistema de login con las credenciales proporcionadas

## Características Técnicas

### Responsive Design
- **Mobile First** approach
- **Breakpoints** optimizados para diferentes dispositivos
- **Navegación adaptativa** con menú hamburguesa

### Performance
- **Lazy loading** de imágenes
- **Optimización** de CSS y JavaScript
- **Carga rápida** de páginas

### Seguridad
- **Autenticación local** (para demostración)
- **Validación** de formularios
- **Sanitización** de inputs

## Personalización

### Colores
Los colores se pueden modificar en `Assent/css/style.css`:
```css
:root {
    --primary-color: #1a365d;
    --secondary-color: #2d3748;
    --accent-color: #3182ce;
    /* ... más variables */
}
```

### Contenido
- **Textos** se pueden editar directamente en `index.html`
- **Imágenes** se pueden reemplazar en la carpeta `Assent/img/`
- **Datos de proyectos** se pueden modificar en `Assent/js/dashboard.js`

## Próximas Mejoras

- [ ] Integración con base de datos real
- [ ] Sistema de notificaciones push
- [ ] Chat en tiempo real
- [ ] Reportes y analytics
- [ ] Sistema de pagos
- [ ] API REST para integraciones

## Soporte

Para soporte técnico o consultas sobre el proyecto, contactar a:
- **Email:** contacto@athenaventure.cl
- **Sitio web:** https://athenaventure.cl

## Licencia

© 2025 Athena Venture. Todos los derechos reservados.

---

**Desarrollado con ❤️ para Athena Venture**
