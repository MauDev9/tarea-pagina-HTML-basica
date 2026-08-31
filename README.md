# Página de presentación personal

Página web de una sola pantalla construida con HTML5 semántico y con
buenas prácticas de accesibilidad, sin frameworks ni dependencias externas.

## Propósito y público

El objetivo es presentar a la persona (nombre, breve biografía,
habilidades, proyectos) y ofrecer una forma de contacto. Está pensada para
que la vean reclutadores, colegas de estudio o cualquier visitante que
quiera conocer el perfil de la persona y, opcionalmente, escribirle a
través del formulario de contacto.

## Cómo verla

No requiere instalación ni servidor. Basta con:

1. Descargar/clonar esta carpeta.
2. Abrir el archivo `index.html` en cualquier navegador (doble clic, o
   arrastrarlo a la ventana del navegador).

También puede servirse con un servidor local, por ejemplo:

```bash
python3 -m http.server 8000
# luego abrir http://localhost:8000 en el navegador
```

## Estructura de archivos

```
.
├── index.html          # Página principal
├── styles.css           # Estilos (colores, tipografía, layout)
├── assets/
│   └── foto-perfil.jpg  # Foto de perfil
└── README.md
```

## Decisiones de semántica HTML5

- `<header>` contiene el nombre del sitio y la navegación principal
  (equivale al landmark `banner`).
- `<nav aria-label="Navegación principal">` agrupa los enlaces a cada
  sección. Se usa `aria-label` porque hay más de un `<nav>` en la página
  (también existe uno en el pie para redes sociales), así un lector de
  pantalla puede distinguirlos al listar los landmarks.
- `<main>` envuelve todo el contenido único de la página (solo hay un
  `<main>` por documento, como exige la especificación).
- Cada bloque temático (inicio, sobre mí, habilidades, proyectos,
  contacto) es un `<section>` con su propio `<h2>` y con
  `aria-labelledby` apuntando a ese título, para que el landmark tenga
  nombre accesible.
- `<article>` se usa para contenido autocontenido que tendría sentido por
  sí solo si se sacara de la página: el bloque "Sobre mí" y cada tarjeta
  de proyecto.
- `<aside>` se usa para el "dato curioso", que es información
  complementaria y no forma parte del hilo principal del texto.
- `<footer>` contiene los datos de cierre (copyright) y enlaces
  secundarios (landmark `contentinfo`).
- Jerarquía de encabezados: un único `<h1>` (el nombre de la persona),
  `<h2>` para cada sección y `<h3>` para subdivisiones (tarjetas de
  proyecto, dato curioso). No se salta ningún nivel.

## Decisiones de accesibilidad

- **Enlace de salto ("skip link")**: primer elemento enfocable de la
  página; permite saltar directo a `#contenido-principal` sin recorrer
  toda la navegación con el teclado. Está oculto visualmente y aparece
  al recibir foco.
- **Navegación por teclado**: todos los elementos interactivos son
  nativos (`<a>`, `<button>`, `<input>`, `<textarea>`), por lo que son
  enfocables con Tab de forma automática. Se definió un estado
  `:focus-visible` con contorno visible en `styles.css` en vez de
  quitar el `outline` por defecto del navegador.
- **Imagen con `alt` descriptivo**: la foto de perfil tiene un texto
  alternativo que describe la imagen (quién aparece, qué está haciendo y
  dónde), en vez de un texto genérico como "foto" o el nombre del
  archivo.
- **Formulario accesible**: cada campo tiene un `<label for="...">`
  asociado a su `id` (no solo un `placeholder`, que no es un sustituto
  válido de una etiqueta). Los campos van dentro de un `<fieldset>` con
  `<legend>` que describe el grupo. El campo de correo usa
  `aria-describedby` para vincular el texto de ayuda con el input, y se
  usa el atributo nativo `required` (se evitó `aria-required`, redundante
  cuando ya existe `required`, tal como señala el validador).
- **`aria-label` en enlaces ambiguos**: los enlaces "Ver detalles" se
  repiten varias veces en la página con el mismo texto visible, así que
  cada uno tiene un `aria-label` que aclara a qué proyecto pertenece. Lo
  mismo para los íconos de redes sociales del pie de página.
- **Contraste de color**: la paleta usa texto gris muy oscuro
  (`#1f2933`) sobre fondo blanco y un azul oscuro (`#1d4e73`) para
  enlaces y botones, ambos por encima del mínimo AA (4.5:1) exigido por
  WCAG para texto normal.
- **Texto oculto visualmente**: la clase `.visualmente-oculto` se usa
  para dar un encabezado (`<h3>`) al bloque "Sobre mí" que es necesario
  para la estructura semántica pero redundante visualmente, ya que el
  `<h2>` de la sección ya lo indica.

## Validación

El HTML y el CSS fueron validados con el **W3C Markup Validation
Service** (motor `vnu`, el mismo que usa
[validator.w3.org](https://validator.w3.org/nu/)), sin errores ni
advertencias. Para revalidar tras hacer cambios, puedes:

- Subir `index.html` a <https://validator.w3.org/nu/> y revisar el
  resultado, o
- Ejecutar el validador localmente (requiere Java):

```bash
curl -sL -o vnu.jar "https://github.com/validator/validator/releases/download/latest/vnu.jar"
java -jar vnu.jar --also-check-css index.html styles.css
```

## Personalizar

Las habilidades, los proyectos y los enlaces a redes sociales son
de ejemplo.