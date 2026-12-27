# Phishing: cómo reconocerlo antes de hacer clic

Microsecuencia web para estudiantes de media. Enseña a reconocer cinco señales de phishing y a decidir qué hacer con un mensaje sospechoso.

Edwin Sire, Anthony Pinto y Jason Gutiérrez
Maestría en TIC · Diseño de Recursos Multimedia en Entornos Virtuales · Universidad Tecnológica OTEIMA

## Contenido

```
microsecuencia-tic/
├── index.html                    sitio completo (HTML, estilos y código)
├── assets/pdf/guia-phishing.pdf  ficha para imprimir, 2 páginas
└── docs/
    ├── guia-ia-prompt.md         prompt empleado, fuentes y decisiones
    └── transcripcion-video.txt   texto para los subtítulos
```

## Cambiar el video o el Genially

En `index.html`, buscar `const CONFIG` y pegar los enlaces entre las comillas:

```js
const CONFIG = {
  video: "https://youtu.be/XXXXXXXXXXX",
  genially: "https://view.genially.com/XXXXXXXX"
};
```

- `video` acepta cualquier enlace de YouTube. Para ScreenPal hay que pegar la dirección que aparece en `src` dentro del código para insertar.
- Mientras `genially` esté vacío, esa sección no se muestra y el simulador queda como actividad interactiva.

## Código del simulador

El código final depende del nombre y de los aciertos al primer intento. El mismo nombre con el mismo resultado da siempre el mismo código, así que el docente puede comprobarlo repitiendo el simulador.
