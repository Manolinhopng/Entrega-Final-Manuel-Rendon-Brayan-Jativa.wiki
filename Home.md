Objetivo general n/
Desarrollar una aplicación Android que permita a los usuarios registrar, visualizar y analizar sus entrenamientos de gimnasio de forma sencilla, segura y eficiente.
Objetivos específicos
Registrar tus datos de nombre, edad, peso, corre, género y contraseña
logearse con correo y contraseña
Permitir crear y guardar entrenamientos con ejercicios, series, repeticiones y peso.
Ver el historial de entrenamientos con duracion y fecha
Mostrar histórico y estadísticas (semanal/mensual) para medir progreso.

Requerimientos funcionales (10)
RF01 — Registro y login de usuarios (email + contraseña)
RF02 — Crear, editar y eliminar entrenamientos
RF03 — Añadir, editar y eliminar ejercicios dentro de un entrenamiento (series, repeticiones, peso
RF06 — Ver historial de entrenamientos ordenado por fecha
RF07 — Generar estadísticas (nº entrenos por periodo, tiempo total, volumen levantado) y mostrar gráficas.
Requerimientos no funcionales (5)
RNF01 — Rendimiento: la app debe iniciar en < 3s en dispositivos modernos y listar historiales sin lag apreciable.
RNF02 — Persistencia: datos almacenados localmente con Room DB y exportables; respetar integridad ante cierres inesperados.
RNF03 — Seguridad: contraseñas almacenadas con hashing/seguro y conexiones externas mediante HTTPS.
RNF04 — Usabilidad: interfaz adaptada a Android (Material / Jetpack Compose), accesible y usable con una mano.
RNF05 — Compatibilidad: soportar Android API mínima (ej: 24+) y adaptarse a pantallas desde 360×640 en adelante.
Historias de usuario (15)

link mockups
https://www.figma.com/design/DpmLfpJLNrxoZf3tRjpRGf/Untitled?node-id=0-1&t=kkIS69g0Up2kpcT7-1
