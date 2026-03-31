# Galería de Tipógrafos — Análisis Interactivo

## 📜 Descripción del Proyecto
"Galería de Tipógrafos" es una aplicación web interactiva y educativa diseñada para explorar el origen de la tipografía occidental durante los siglos XV y XVI. El proyecto permite a los estudiantes interactuar con la historia de figuras clave como Johann Gutenberg, Nicolas Jenson y Claude Garamond a través de una interfaz dinámica que incluye exploración visual, líneas de tiempo y un módulo de evaluación.

![Captura de pantalla de la aplicación](ruta-a-tu-imagen-aqui.jpg)

## ✨ Características Principales
El proyecto está compuesto por varias secciones modulares diseñadas para mejorar la retención del conocimiento:

* **Formulario de Identificación:** Captura de datos del estudiante (Nombre, Apellido, Correo) para el registro de la actividad.
* **Navegación por Pestañas (Tabs):** Interfaz fluida para alternar entre los diferentes bloques históricos y tipógrafos sin recargar la página.
* **Sistema de Marcadores (Hotspots):** Imágenes de referencia con marcadores interactivos que activan *tooltips* descriptivos al pasar el cursor, ideal para analizar detalles de las fuentes o la imprenta.
* **Línea de Tiempo Desplegable:** Eventos históricos organizados cronológicamente con paneles tipo acordeón para revelar detalles adicionales.
* **Módulo de Evaluación (Quiz):** * Barra de progreso visual.
    * Preguntas de opción múltiple con retroalimentación inmediata (respuestas correctas/incorrectas).
    * Preguntas abiertas con contador de palabras y área de texto adaptable.
* **Diseño Responsivo:** Adaptación completa a dispositivos móviles (tablets y smartphones).

## 🛠️ Tecnologías Utilizadas
* **HTML5:** Estructura semántica del contenido.
* **CSS3:** Estilos avanzados, variables nativas (`:root`), animaciones (`@keyframes pulse`), diseño en cuadrícula (CSS Grid) y Flexbox.
* **JavaScript (Requerido):** Lógica para la manipulación del DOM, sistema de pestañas, interactividad de los tooltips y validación del formulario/cuestionario.

## 🎨 Diseño y UI (Interfaz de Usuario)
El diseño visual está fuertemente inspirado en los manuscritos y la imprenta clásica, utilizando una paleta de colores cuidadosamente seleccionada:
* **Colores base:** Pergamino (`#f5edd6`), Tinta (`#1a1209`), Carmesí (`#8b1a1a`) y Oro (`#c9973a`).
* **Tipografía:** Integración con Google Fonts utilizando fuentes que evocan la época:
    * *UnifrakturMaguntia* (para los títulos y letras capitulares, evocando la textura gótica de Gutenberg).
    * *EB Garamond* (para el cuerpo de texto, aportando legibilidad clásica).
    * *Playfair Display* (para subtítulos y detalles elegantes).

## 🚀 Instalación y Uso
1. Clona o descarga este repositorio en tu máquina local.
2. Abre el archivo `index.html` en cualquier navegador web moderno (Chrome, Firefox, Safari, Edge).
3. No se requiere instalación de dependencias ni servidores locales para visualizar la maquetación.

---
*Nota: Este proyecto requiere la implementación de un script de JavaScript para habilitar la funcionalidad de las pestañas (`showPanel`), los tooltips globales (`#g-tip`), y el sistema de evaluación.*