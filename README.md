# HardLab-AR
HardLab AR es una plataforma web open source diseñada para comparar precios de componentes de PC en distintas tiendas de Argentina. Además de encontrar la mejor oferta contemplando envíos y descuentos (por transferencia o temporadas especiales), busca convertirse en un asistente integral para el armado y la actualización (upgrade) de computadoras.

# Objetivo
Facilitar la búsqueda y compra de hardware en el mercado argentino centralizando precios en un solo lugar, ofreciendo herramientas inteligentes para usuarios tanto principiantes como avanzados.

Al ser un proyecto de código abierto, su arquitectura está pensada para ser escalable y adaptable, permitiendo que otros desarrolladores puedan replicar la idea para otros países o rubros (electrodomésticos, herramientas, automotor, etc.).

# Caracteristicas
## Comparador de Precios y Catálogo: Búsqueda y filtrado avanzado por categoría (GPUs, procesadores, motherboards, RAM, almacenamiento, gabinetes, etc.), marca, especificaciones y precio. Contempla descuentos por transferencia/efectivo y redirige directamente a la tienda oficial.

## Sección de Destacados: Visualización rápida de ofertas relevantes y promociones por eventos (Black Friday, Navidad, etc.).

## Asistente de Armado de PC (Próximamente):

### Modo Manual: Selección paso a paso verificando compatibilidad (sockets, consumo, cuello de botella) y exportando un presupuesto en PDF con alternativas (Opción B).

### Modo Automático: Recomendación de presupuestos cerrados según el monto disponible y el uso principal (Escolar, Oficina, Gaming específico, Edición, etc.).

## Asistente de Mejora / Upgrade (Próximamente): Diagnóstico basado en los componentes actuales del usuario y síntomas de rendimiento (ej. caídas de FPS en juegos específicos o falta de RAM en multitarea) para sugerir un orden óptimo de actualización.

## Sistema de Reportes y Comunidad: Espacio para que los usuarios sugieran nuevas tiendas confiables o reporten sitios caídos/fraudulentos para mantener la base de datos segura y actualizada.

# Tiendas Soportadas (Iniciales)

El sistema realiza extracción de datos (web scraping) de las siguientes tiendas de Argentina (con posibilidad de seguir expandiéndose):
[x] Mercado Libre
[x] Maximus Gaming
[x] Compra Gamer
[x] Gezatek
[x] FullH4rd

# Stack Tecnológico y Arquitectura

Frontend: HTML5, CSS3 y JavaScript Vanilla (sin frameworks en sus etapas iniciales para priorizar rendimiento y simplicidad).
Backend: Java con Spring Boot.
Web Scraping: Jsoup (análisis de HTML mediante selectores CSS).
Base de Datos: MySQL.

# Contribuciones
¡Las contribuciones son bienvenidas! Si querés agregar soporte para una nueva tienda, mejorar los selectores de scraping o proponer mejoras en la interfaz:

Hacé un Fork del proyecto.
Creá una rama para tu funcionalidad (git checkout -b feature/NuevaTienda).
Hacé Commit de tus cambios (git commit -m 'Agrega scraper para Tienda X').
Hacé Push a la rama (git push origin feature/NuevaTienda).
Abrí un Pull Request.

# Licencia
Este proyecto está bajo la Licencia MIT - mirá el archivo LICENSE para más detalles.
