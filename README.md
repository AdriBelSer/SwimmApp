# 🏊‍♂️ SwimmApp (Wear OS)

Aplicación nativa de seguimiento de entrenamientos de natación para **Wear OS** (diseñada y optimizada para **Samsung Galaxy Watch 4**), desarrollada en **Java** y conectada a **Firebase**.

Su objetivo es permitir consultar las sesiones de natación directamente en la piscina sin depender de la pantalla táctil bajo el agua, aprovechando el hardware físico del reloj (bisel giratorio y botones).

---

## ✨ Características principales

* **Autenticación con Google y Firebase:** Inicio de sesión con Google Sign-In e intento automático de login silencioso (`silentSignIn`) para evitar pasos innecesarios en el reloj.
* **Gestión de sesiones:** Separación clara entre **sesiones pendientes** y **sesiones realizadas**, ordenadas numéricamente por su identificador.
* **Actualización segura:** Al seleccionar una sesión pendiente, se registra automáticamente como completada en Firestore (`FieldValue.arrayUnion` + `SetOptions.merge()`) antes de abrir el entrenamiento.
* **Optimización y rendimiento:**
  * Consultas paralelas a Firestore mediante `Tasks.whenAllSuccess`.
  * Caché en memoria dentro del repositorio Singleton para cargas rápidas al navegar entre listas.
  * Precarga silenciosa desde el menú principal (`MainActivity`).
  * Esqueletos de carga animados con **Shimmer** (`ShimmerFrameLayout`).
* **UX diseñada para la piscina (`SessionDetailActivity`):**
  * **Pantalla siempre encendida:** `FLAG_KEEP_SCREEN_ON` activo durante el entrenamiento.
  * **Bloqueo táctil total:** Interceptación de `dispatchTouchEvent` para evitar pulsaciones accidentales provocadas por el agua.
  * **Control por bisel giratorio:** Desplazamiento vertical fluido mediante `SOURCE_ROTARY_ENCODER` en `dispatchGenericMotionEvent`.
  * **Botón físico de respaldo:** Interceptación del botón inferior (Atrás) con `OnBackPressedCallback` para hacer scroll hacia abajo en caso de que el agua dificulte el uso del bisel.

---

## 🛠️ Stack tecnológico

* **Lenguaje:** Java
* **Plataforma:** Android / Wear OS (`ComponentActivity`, `WearableRecyclerView`, `WearableLinearLayoutManager`)
* **Backend:** Firebase Authentication & Cloud Firestore
* **UI:** XML Layouts + Facebook Shimmer (`ShimmerFrameLayout`)
* **Arquitectura:** Patrón **Repository + Singleton** con *callbacks* asíncronos.
