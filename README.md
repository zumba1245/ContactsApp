#  ContactsApp - Gestión de Contactos Moderna

Esta es una aplicación de Android diseñada para gestionar contactos de forma eficiente, rápida y con una interfaz moderna basada en **Jetpack Compose**.

---

##  Funcionalidades Principales

1.  **Gestión de Contactos (CRUD):**
    *   **Crear:** Agrega nuevos contactos con nombre, apellido, teléfono y correo electrónico.
    *   **Ver:** Visualiza la lista completa de contactos organizada alfabéticamente.
    *   **Editar:** Modifica la información de cualquier contacto existente (¡Botón de edición rápida incluido!).
    *   **Eliminar:** Borra contactos con un diálogo de confirmación para evitar errores.

2.  **Sistema de Favoritos:**
    *   Marca tus contactos más importantes con un icono de corazón.
    *   Filtra la lista principal para ver solo tus favoritos de un vistazo.

3.  **Personalización con Fotos:**
    *   Asocia fotos a tus contactos tomándolas directamente con la **cámara** o eligiéndolas de la **galería**.
    *   Si un contacto no tiene foto, se genera una imagen de perfil automática con su inicial.

4.  **Búsqueda en Tiempo Real:**
    *   Busca contactos por nombre o número de teléfono de forma instantánea.

---

## 🛠 Detalles Técnicos (Para la Presentación)

*   **Lenguaje:** Kotlin (100%).
*   **Interfaz de Usuario:** **Jetpack Compose** (Declarativa y moderna).
*   **Arquitectura:** MVVM (Model-View-ViewModel) para separar la lógica de la vista.
*   **Base de Datos Local:** **Room Database** (Almacenamiento persistente en el dispositivo).
*   **Navegación:** Navigation Compose para transiciones fluidas entre pantallas.
*   **Carga de Imágenes:** Librería **Coil** para un manejo eficiente de fotos.
*   **Diseño:** Material Design 3 con una paleta de colores personalizada en **tonos verdes**.

---

## Personalización Visual

*   **Color Primario:** Verde Esmeralda (#2E7D32).
*   **Nombre del Paquete:** `com.example.contactsapp`.
*   **Tema:** Soporte para modo claro y oscuro de forma nativa.

---

##  Instrucciones de Uso

1.  **Instalación:** Ejecuta la app desde Android Studio en un emulador o dispositivo físico.
2.  **Agregar:** Presiona el botón flotante **"+"** abajo a la derecha.
3.  **Favoritos:** Pulsa el corazón en la lista para marcar un favorito. Pulsa el corazón de la barra superior para filtrar.
4.  **Editar:** Pulsa el icono del **lápiz azul** en cualquier contacto.

---
**Desarrollado como proyecto de gestión de contactos para Android.**
