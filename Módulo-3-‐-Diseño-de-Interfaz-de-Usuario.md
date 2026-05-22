# Módulo 3: Diseño de Interfaz de Usuario (UI/UX) y Wireframes

Este módulo documenta la importancia de la planificación visual previa al desarrollo técnico en Android Studio y expone los esquemas de página (wireframes) diseñados para **KidQuest**.

## 📐 Importancia del Wireframing en Android
El *wireframe* actúa como el plano arquitectónico de la aplicación móvil. Diseñar interfaces directamente en el código XML o Jetpack Compose sin un esquema previo incrementa los costos y tiempos de desarrollo.

* **Optimización del Tiempo:** Permite identificar la jerarquía de componentes visuales (`TextView`, `RecyclerView`, `Button`) requeridos antes de escribir código.
* **Iteración de Experiencia de Usuario (UX):** Facilita la detección de flujos confusos o cuellos de botella en la navegación de manera temprana.
* **Alineación de Diseño:** Asegura el cumplimiento de las pautas de *Material Design 3* de Google para entornos Android.

## 🖋️ El Proceso de Diseño de KidQuest

### Fase 1: Bocetos Análogos (Papel y Lápiz)
El proceso inició alejándose del entorno digital. Dibujar a mano alzada permitió resolver rápidamente el reto principal del proyecto: el diseño de un sistema con **Control de Acceso Basado en Roles (RBAC)** que separa drásticamente la experiencia del adulto de la del niño.

### Fase 2: Digitalización en Figma
Los bocetos validados en papel se trasladaron a Figma para establecer proporciones reales de pantalla, espaciados estándar y simular la interactividad entre pantallas.

---

## 📱 Arquitectura de Doble Interfaz

### 1. Consola de Administración (Perfil del Padre)
* **Enfoque:** Funcional, sobrio, informativo y protegido por PIN de seguridad.
* **Componentes Clave:** Uso de un `RecyclerView` estructurado en forma de lista para supervisar las misiones del día enviadas por los niños en estado "En Revisión", botones de acción rápida para confirmar o rechazar, y un panel de control para administrar el temporizador de la Zona Arcade.

### 2. Interfaz Inmersiva (Perfil del Niño)
* **Enfoque:** Altamente visual, lúdico, adaptado cognitivamente para niños de 3 a 10 años.
* **Accesibilidad para No Lectores (3-5 años):** Reducción de textos al mínimo. Las tareas se representan mediante iconos gigantes y el sistema incluye refuerzo auditivo (efectos de sonido alegres al recibir aprobaciones).
* **Componentes Clave:** Un contenedor central interactivo para el Avatar, un menú horizontal (`CardViews`) para seleccionar las misiones del día y una cuadrícula (`GridLayout`) para la Tienda de Insignias y la Zona Arcade Educativa (Minijuegos).

---

## 🖼️ Galería de Wireframes del Proyecto

### Bocetos Iniciales a Mano
<img width="500" alt="Adobe Scan 21 may 2026_1" src="https://github.com/user-attachments/assets/a715232d-0ba1-44d1-9fce-e30daa7ccad2" />


### Prototipo Digitalizado en Figma

<img width="500" alt="image" src="https://github.com/user-attachments/assets/c0508268-58fd-4d36-ba51-31d2de1441e8" />
