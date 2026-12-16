# Interfaz de Usuario de Aplicaciones Nativas Android (`NavigationView` y `Toolbar`)

Proyecto práctico desarrollado en **Kotlin** para Android que implementa componentes de interfaz de usuario basados en Material Design: `DrawerLayout`, `NavigationView` con cabecera personalizada, `MaterialToolbar`, `FloatingActionButton` y navegación mediante `Fragments`.

---

## Datos Académicos

* **Institución:** Universidad Técnica Estatal de Quevedo (UTEQ) — Facultad de Ciencias de la Ingeniería (FCI)
* **Carrera:** Ingeniería de Software (Modalidad en Línea)
* **Asignatura:** Aplicaciones Móviles
* **Docente:** Cristian Zambrano Vega, PhD
* **Estudiante:** Alejandro Coello
* **Unidad 2:** Interfaz de Usuario de las Aplicaciones Nativas Android
* **Tema 8:** Barras de Tareas (`ActionBar`, `FloatingActionBar`, `ToolBar`, `NavigationView`) — Semana 7 (Corte 1)
* **Prácticas:** Práctica 8.1 (*UI Toolbar, Menu, Floating Buttons, NavigationDrawer*) y Práctica 8.2 (*UI NavigationDrawer Dynamic Menu*)

---

## Personalización Realizada

1. **Recursos Gráficos (`app/src/main/res/drawable/`):**
   * `navheader_uteq.png`: Banner institucional utilizado como fondo de la cabecera lateral (`NavigationView`).
   * `user.png`: Avatar circular del perfil de usuario (`CircleImageView`).
   * `navheader.jpeg`: Imagen principal integrada en la vista de inicio (`fragment_home.xml`).
2. **Vistas y Layouts (`app/src/main/res/layout/`):**
   * **`nav_header.xml` y `nombre_fondo.xml`:** Actualización del encabezado del menú lateral con el fondo institucional, avatar circular y el nombre **Alejandro Coello**.
   * **`fragment_home.xml`:** Incorporación del banner gráfico y el título identificativo **Alejandro Coello** en la pantalla principal.

---

## Vista Previa de Recursos Integrados

| Banner Institucional (`navheader_uteq.png`) | Perfil (`user.png`) | Banner Principal (`navheader.jpeg`) |
| :---: | :---: | :---: |
| ![Banner UTEQ](app/src/main/res/drawable/navheader_uteq.png) | ![Avatar Usuario](app/src/main/res/drawable/user.png) | ![Banner Principal](app/src/main/res/drawable/navheader.jpeg) |
