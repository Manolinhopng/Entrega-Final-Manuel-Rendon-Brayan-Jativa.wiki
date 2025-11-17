### Definición del Problema
Muchos usuarios que asisten al gimnasio enfrentan dificultades para llevar un registro sistemático de sus entrenamientos, lo que dificulta medir su progreso, mantener la motivación y planificar mejoras. Las soluciones existentes —ya sean aplicaciones de terceros o cuadernos físicos— suelen ser complejas, requerir conexión a internet, no ser personalizables o no ofrecer estadísticas accesibles. Además, muchas apps dependen de servicios en la nube, lo que compromete la privacidad y la funcionalidad sin conexión.

Por ello, se propone desarrollar una aplicación móvil Android que ofrezca una experiencia integral, intuitiva y 100% offline para el registro, seguimiento y análisis de entrenamientos de gimnasio. La app permitirá a los usuarios registrar sus rutinas, visualizar su evolución mediante estadísticas visuales y mantener el control total de sus datos, sin necesidad de cuentas en la nube ni dependencia de internet.

### Objetivos
**Objetivo General**
Desarrollar una aplicación Android que permita a los usuarios registrar, visualizar y analizar sus entrenamientos de gimnasio de forma sencilla, segura y eficiente.

**Objetivos Específicos**
* Registrar datos personales del usuario: nombre, edad, peso, correo, género y contraseña.
* Permitir el inicio de sesión mediante correo y contraseña.
* Crear, editar y eliminar entrenamientos con ejercicios, series, repeticiones y peso.
* Visualizar el historial de entrenamientos ordenado por fecha y duración.
* Mostrar estadísticas semanales y mensuales (número de entrenamientos, tiempo total, volumen levantado) con gráficas para medir el progreso.


### **Requerimientos funcionales** 

* RF01 — Registro y login de usuarios (email + contraseña)
* RF02 — Crear, editar y eliminar entrenamientos
* RF03 — Añadir, editar y eliminar ejercicios dentro de un entrenamiento (series, repeticiones, peso)
* RF04 — Asignar nombre personalizado a cada entrenamiento (ej: “Pecho y tríceps”, “Piernas”)
* RF05 — Calcular automáticamente el volumen total por ejercicio y por entrenamiento (series × repeticiones × peso) 
* RF06 — Ver historial de entrenamientos ordenado por fecha
* RF07 — Generar estadísticas (nº entrenos por periodo, tiempo total, volumen levantado) y mostrar gráficas.
* RF08 — Filtrar historial por fecha (día, semana, mes) o por nombre de entrenamiento
* RF09 — Exportar historial de entrenamientos como archivo CSV o PDF (opción en menú de configuración)
* RF10 — Notificación push opcional para recordar entrenamientos programados (ej: “Hoy es día de piernas”)

### **Requerimientos no funcionales**
 
* RNF01 — **Rendimiento:** la app debe iniciar en < 3s en dispositivos modernos y listar historiales sin lag apreciable.
* RNF02 — **Persistencia:** datos almacenados localmente con Room DB y exportables; respetar integridad ante cierres inesperados.
* RNF03 — **Seguridad:** contraseñas almacenadas con hashing/seguro y conexiones externas mediante HTTPS.
* RNF04 — **Usabilidad:** interfaz adaptada a Android (Material / Jetpack Compose), accesible y usable con una mano.
* RNF05 — **Compatibilidad:** soportar Android API mínima (ej: 24+) y adaptarse a pantallas desde 360×640 en adelante.

### **Historias de usuario  **

1. Como usuario nuevo, quiero registrarme con mi correo y contraseña, para crear mi perfil personal y comenzar a registrar mis entrenamientos.

2. Como usuario registrado, quiero iniciar sesión con mi correo y contraseña, para acceder a mis datos y historial sin tener que registrarme de nuevo.

3. Como usuario que entrena 3 veces por semana, quiero crear un nuevo entrenamiento con un nombre personalizado, para identificar fácilmente el tipo de rutina (piernas, espalda, etc.).

4. Como usuario que levanta pesas, quiero añadir ejercicios con series, repeticiones y peso, para llevar un registro preciso de mi progreso.

5. Como usuario que mejora su fuerza, quiero editar un ejercicio de un entrenamiento pasado, para corregir errores o actualizar datos si me equivocé al registrar.

6. Como usuario que quiere ver su evolución, quiero ver un historial de todos mis entrenamientos ordenados por fecha, para recordar qué hice en días anteriores.

7. Como usuario motivado por datos, quiero ver gráficas de volumen total levantado por semana, para entender si estoy progresando o estancado.

8. Como usuario con rutinas variables, quiero filtrar mi historial por mes o por nombre de entrenamiento, para analizar solo mis rutinas de “pecho y tríceps”.

9. Como usuario que viaja o no tiene internet, quiero que la app funcione sin conexión, para registrar mis entrenamientos en cualquier lugar.

10. Como usuario que quiere compartir su progreso, quiero exportar mi historial como archivo CSV o PDF, para entregárselo a mi entrenador o guardarlo en mi computadora.

11. Como usuario que olvida entrenar, quiero recibir una notificación diaria recordándome mis días de entrenamiento programados, para mantener la constancia.

12. Como usuario con discapacidad visual, quiero que la app sea compatible con lectores de pantalla y tenga contraste adecuado, para usarla de forma independiente.

13. Como usuario con dispositivo de gama baja, quiero que la app sea ligera y no consuma mucha memoria, para que funcione sin lentitud en mi celular.

14. Como usuario que cambia de peso, quiero actualizar mi peso y edad en mi perfil, para que las estadísticas reflejen mi estado actual.

15.Como usuario que valora la privacidad, quiero que mis datos no se envíen a servidores externos, para tener control total sobre mi información personal.

**## link mockups**

https://www.figma.com/design/DpmLfpJLNrxoZf3tRjpRGf/Untitled?node-id=0-1&t=kkIS69g0Up2kpcT7-1
