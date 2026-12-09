Valhalla | Auditoría de software

Landing page para Valhalla, un servicio de auditoría de software que revisa código, detecta riesgos antes de que lleguen a producción y ayuda a lanzar software confiable.

Secciones
Encabezado: logo y menú de navegación.
Hero: propuesta de valor y formulario de suscripción.
Nosotros: enfoque de auditoría (revisión humana y herramientas automáticas).
Servicios: Publicación, Analítica y Acompañamiento.
Preguntas frecuentes: acordeón con <details> y <summary>.
Boletín: segundo formulario de suscripción.
Testimonios: carrusel animado de opiniones.
Pie de página: enlaces de navegación.
Tecnologías
HTML5 semántico
Tailwind CSS v4 mediante el script para navegador (CDN)
CSS propio en css/styles.css
Estructura del proyecto
.
├── index.html
├── README.md
├── css/
│   └── styles.css
└── assets/
    └── img/
Cómo ejecutarlo

No requiere instalación ni compilación.

Clona o descarga el proyecto.
Abre index.html en el navegador, o usa la extensión Live Server de VS Code.

Se necesita conexión a internet para cargar Tailwind desde el CDN.

Diseño adaptable

La distribución se ajusta a móvil, tableta y escritorio con los puntos de quiebre md y lg de Tailwind.

Pendientes
Conectar los formularios a un servicio que guarde los correos.
Compilar Tailwind para producción, ya que el script para navegador está pensado para desarrollo.
Autor

Alejandro