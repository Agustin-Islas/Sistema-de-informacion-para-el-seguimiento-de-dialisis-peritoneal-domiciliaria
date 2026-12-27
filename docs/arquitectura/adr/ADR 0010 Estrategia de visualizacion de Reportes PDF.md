# ADR 0010 - Estrategia de visualización y exportación de Reportes PDF

## Estado
**Aceptada**

## Contexto
Actualmente, los médicos descargan el reporte PDF a ciegas y/o se ven obligados a compartirlo para poder visualizarlo o guardarlo. Además, al estar diseñados en formato apaisado (landscape), la experiencia en dispositivos móviles obligaba a rotar el celular después de abrir una aplicación externa.
Se requiere estandarizar el flujo para mejorar la experiencia de usuario (UX) tanto en Móvil como en Web, priorizando la revisión antes de la acción de exportación ("View-First").

## Decisión

Se adopta la estrategia "Primero Ver, Luego Actuar" (View-First) adaptada según la plataforma:

### 1. Plataformas Móviles (iOS / Android)
*   **Visor Nativo (Quick Look / Intent):** Se delegará la apertura del PDF al visor predeterminado del sistema operativo del usuario. El documento se genera en memoria, se guarda en un directorio temporal (`getTemporaryDirectory`) y se lanza a través de `open_filex`.
*   **Gestos Nativos:** Al utilizar la aplicación nativa del dispositivo, se garantiza soporte completo para *pinch-to-zoom*, inercia de desplazamiento y manejo de orientaciones sin superposición de componentes de interfaz.
*   **Acciones Nativas:** La descarga final o compartir el documento se realizará utilizando las herramientas nativas que provee el visor del OS.

### 2. Plataforma Web
*   **Nueva pestaña:** Se aprovecharán las capacidades nativas de los navegadores web modernos (Chrome, Edge, Safari). Al seleccionar "Ver reporte", el PDF se abrirá en una nueva pestaña.
*   **Flujo Nativo:** Esto delega la visualización, descarga e impresión a las herramientas nativas altamente optimizadas del navegador, que representan el estándar de oro en aplicaciones Web/Desktop.

## Consecuencias
*   **Positivas:** Reducción dramática de la fricción cognitiva y operativa. El médico puede auditar el documento antes de enviarlo. El sistema se siente más profesional y alineado con apps médicas e industriales.
*   **Negativas/Riesgos:** La implementación en Flutter requerirá usar paquetes adicionales (`printing` u otros visores, `path_provider`, `share_plus`) y un manejo cuidadoso del estado de rotación global del dispositivo.
