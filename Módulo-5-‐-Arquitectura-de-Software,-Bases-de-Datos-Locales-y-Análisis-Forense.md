# Módulo 5: Arquitectura de Software, Bases de Datos Locales y Análisis Forense

Este módulo documenta la integración de la arquitectura de datos, la implementación de bases de datos locales (SQLite) y su relación directa con los esquemas visuales (wireframes) y la informática forense dentro del ecosistema de **KidQuest**.

---

## 🏗️ 1. El Fundamento de la Arquitectura y Persistencia de Datos
El desarrollo, el diseño y las bases de datos no son elementos aislados, sino que conforman la columna vertebral de **KidQuest**. Siguiendo las directrices oficiales de la *Guía de Arquitectura de la App de Android*, el sistema se construye sobre el principio inquebrantable de la "separación de responsabilidades".

* **Estructuración desde el Wireframe:** El diseño visual funciona como el mapa exacto de la base de datos. Si el wireframe de configuración de perfil exige un campo para la "Edad", la arquitectura responde creando una columna `INTEGER` específica para alojarlo.
* **Eficiencia y Rendimiento:** Separar la interfaz gráfica (lo que el niño y el padre interactúan) de la lógica de almacenamiento (SQLite) evita cuellos de botella, garantizando que el entorno 3D, el estilo Glossy y las animaciones de la app fluyan sin interrupciones ni cierres inesperados.

---

## 🛠️ 2. Planificación Estratégica de los Datos (Las 5W y 1H)
Basado en las metodologías de arquitectura de software móvil y el diseño de bases de datos (Informatec Digital, s.f.), estructuramos el almacenamiento bajo las siguientes definiciones:

* **¿Qué? (What):** La creación de entidades, esquemas de datos y clases de "Contrato" (como `KidProfileContract`) que respaldan y almacenan de manera segura la información recolectada en la interfaz visual.
* **¿Quién? (Who):** Definido por los desarrolladores y arquitectos de software, estructurando la información para proteger el progreso de los usuarios finales (Padres y Niños).
* **¿Cuándo? (When):** Durante la etapa temprana de maquetación y *wireframing*, anticipando las necesidades técnicas de almacenamiento estrictamente antes de programar las interfaces visuales complejas.
* **¿Dónde? (Where):** De forma persistente y local en la memoria del dispositivo móvil, utilizando herramientas nativas del ecosistema Android para garantizar la disponibilidad offline.
* **¿Cómo? (How):** Mapeando cada componente de la pantalla (ej. un `EditText` para el nombre) a su tipo de dato correspondiente en la tabla, aplicando sentencias SQL mediante `SQLiteOpenHelper`.
* **¿Por qué? (Why):** Porque construir una interfaz hermosa sin entender las limitaciones de su base de datos resulta en una aplicación ineficiente. La base de datos es la garantía de que el progreso, las monedas y las recompensas del niño jamás se pierdan.

---

## 🔍 3. El Rol de la Informática Forense en el Diseño Móvil
La informática forense en dispositivos móviles depende intrínsecamente del entendimiento profundo de los sistemas de bases de datos locales. En **KidQuest**, al estructurar datos de manera persistente, la app interactúa con la memoria del dispositivo dejando huellas digitales analizables.

### Componentes Forenses Clave:
1.  **Archivos Persistentes y Registros:** Cuando el usuario interactúa con el Tablero de Aventuras, sus acciones se guardan en tablas físicas (`.db`) y en archivos temporales de registro de escritura anticipada (archivos `.wal`).
2.  **Reconstrucción de Eventos:** La ciencia forense digital aprovecha los esquemas relacionales creados por los desarrolladores para extraer, decodificar y reconstruir historiales de actividad.
3.  **Validez de la Evidencia:** Esto permite trazar el comportamiento del sistema y del usuario con validez legal, incluso si la información fue eliminada superficialmente desde la interfaz gráfica.

---

## 💾 4. Arquitectura de Datos: Lógica de SQLite y UI
Para materializar el flujo de información bidireccional en KidQuest, implementamos una separación estricta entre la vista (los *Wireframes*) y el motor de almacenamiento local, utilizando empaquetadores de datos para una inyección segura.

```
+-------------------------------------------------------------+
|                LÓGICA DE PERSISTENCIA Y UI                  |
|                                                             |
|  [ Wireframe: Ingreso de Perfil ] ---> [ ContentValues ]    |
|               ^                               |             |
|               |                               v             |
|  [ UI: Mostrar Tarjeta del Niño ] <--- [ Cursor / SQLite ]  |
+-------------------------------------------------------------+
```

### Aplicación Práctica en la Creación de Perfil:
* **Escritura de Datos (Create):** Mediante la clase `ContentValues`, la app captura el texto escrito por el padre en los campos de la pantalla de configuración y lo inserta como una nueva fila en SQLite.
* **Lectura de Datos (Read):** Al iniciar sesión, la interfaz ejecuta una consulta (`query`). A través de un objeto `Cursor`, extrae el nombre del niño guardado para personalizar dinámicamente el Tablero de Aventuras.

---

## 🌐 5. Optimización del Almacenamiento Local
Un diseño de software avanzado requiere seleccionar la herramienta de infraestructura adecuada para cada tipo de dato, asegurando que la aplicación sea rápida y no consuma recursos innecesarios del dispositivo.

* **Almacenamiento Clave-Valor (SharedPreferences):** Para datos simples y únicos que no requieren relaciones complejas (como recordar el nombre del niño elegido o la sesión del padre activa), KidQuest utiliza SharedPreferences. Esto permite una recuperación instantánea de la información sin sobrecargar el motor principal de SQLite.
* **Resiliencia de Sesión:** Si el dispositivo se apaga o la aplicación se cierra de golpe, la arquitectura de persistencia asegura que los datos del perfil se mantengan intactos, ofreciendo una experiencia continua y sin frustraciones al volver a abrir el portal.