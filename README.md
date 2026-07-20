# Rediseño centrado en el usuario con Framework CSS + Accesibilidad ¿Cómo funciona la Web? 🌐
**Estudiante:** Erika Puetate  
**Asignatura:** Desarrollo Web  
**Periodo:** Segundo Bimestre  

---

##  Objetivo del Proyecto
Rediseñar y optimizar el sitio web desarrollado durante el primer bimestre utilizando el framework CSS **Bootstrap 5.0.2**. El enfoque principal de este rediseño se enfoca en la aplicación estricta de principios de diseño centrado en el usuario (UX), usabilidad, diseño responsivo (adaptabilidad móvil) y pautas de accesibilidad web para ofrecer una experiencia educativa moderna, accesible e inclusiva.

---

##  Framework y Tecnologías Utilizadas
*   **HTML5:** Estructuración semántica de las páginas.
*   **Bootstrap 5.0.2 (Framework CSS):** Utilizado de forma pura mediante CDN para toda la maquetación, rejillas elásticas y componentes de interfaz gráfica.
*   **Estilos Puros:** El proyecto no have uso de archivos CSS personalizados adicionales, para así demorstrar el dominio absoluto de las clases utilitarias nativas del framework (`bg-*`, `p-*`, `m-*`, `border-*`, `text-*`).

---

##  Estructura de Páginas del Proyecto (Rediseño a 3 Páginas)
Para optimizar la arquitectura de la información y la usabilidad, las 5 páginas HTML originales del primer bimestre se unificaron en **3 páginas independientes** bien definidas:

1.  **`index.html` (Inicio):** Introduce el simulador y cubre el *Paso 1* (Ingreso de la URL y el funcionamiento del Sistema de Nombres de Dominio - DNS).
2.  **`contenido.html` (Contenido Principal):** Centraliza el núcleo técnico integrando el *Paso 2* (Anatomía de la Solicitud HTTP y Métodos GET/POST), el *Paso 3* (Procesamiento lógico en el Servidor Web) y el *Paso 4* (Conceptos de Respuesta y Renderizado en el cliente).
3.  **`recursos.html` (Recursos y Contacto):** Implementa el *Paso 5* que actúa como un laboratorio práctico autocontenido (muestras de código, imágenes elásticas, tablas informativas) junto al formulario accesible de retroalimentación y contacto.

---

## Componentes de Interfaz Implementados (Bootstrap)
Se evidencia el uso nativo de los siguientes componentes del framework en las 3 secciones:
*   **Barras de Navegación (`.navbar`):** Menú superior responsivo con colapso automático (menú de hamburguesa) en resoluciones móviles.
*   **Grids y Columnas (`.row`, `.col-12`, `.col-lg-*`):** Sistema de rejilla elástica para la distribución proporcional de texto e imágenes según el dispositivo.
*   **Tarjetas (`.card`):** Bloques limpios para segmentar de forma visual e independiente los conceptos pedagógicos.
*   **Alertas (`.alert`):** Componentes interactivos de notificación con botón de cierre integrado para ubicar contextualmente al estudiante.
*   **Medallas (`.badge`):** Indicadores visuales de estado y etiquetas de categorías tecnológicas.
*   **Botones (`.btn`):** Controladores de acción e hilos conductores para avanzar fluidamente entre las fases del simulador.

---

##  Checklist de Accesibilidad Web Aplicado (WCAG 2.1)
El sitio web incorpora las siguientes mejoras directas de accesibilidad para cumplir con los estándares de inclusión:

*   **[✓] Idioma Declarado (WCAG 3.1.1):** Uso de `html lang="es"` para la correcta interpretación de los lectores de pantalla.
*   **[✓] Estructura Semántica (WCAG 1.3.1):** Reemplazo de maquetación basada en tablas antiguas por etiquetas estructurales `<header>`, `<nav>`, `<main>`, `<section>` y `<footer>`.
*   **[✓] Textos Alternativos (WCAG 1.1.1):** Atributo `alt` descriptivo incorporado de forma explícita en todos los diagramas y gráficos técnicos.
*   **[✓] Foco de Teclado Visible (WCAG 2.4.7):** Anillos de enfoque intensificados nativos de Bootstrap al navegar el sitio web exclusivamente con la tecla `Tab`.
*   **[✓] Jerarquía de Encabezados (WCAG 1.3.1):** Escala lógica y consecutiva de títulos (`h1` a `h5`) para un rastreo visual y técnico ordenado.
*   **[✓] Vinculación de Formularios (WCAG 3.3.2):** Uso estricto de atributos `for` e `id` en el formulario para asegurar que las tecnologías de asistencia dicten correctamente las instrucciones de llenado.

---

## Instrucciones de Despliegue Local
1.  Descarga o clona la carpeta principal **`Redise-o-centrado-en-el-usuario-con-Framework-CSS-Accesibilid---UTPL`** en tu computadora.
2.  Asegúrate de mantener las imágenes dentro de la subcarpeta local `/imagenes` para que las rutas relativas se carguen correctamente.
3.  Abre el archivo `index.html` haciendo doble clic desde cualquier navegador web (se requiere conexión activa a Internet para el correcto renderizado de los estilos CDN de Bootstrap).
