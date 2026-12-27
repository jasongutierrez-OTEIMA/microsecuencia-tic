<a href="https://jasongutierrez-oteima.github.io/microsecuencia-tic/"><img src="assets/img/portada.png" alt="Portada del sitio: un celular con cuatro mensajes, uno de ellos enganchado por un anzuelo"></a>

# Phishing: cómo reconocerlo antes de hacer clic

Microsecuencia web para estudiantes de media. Enseña a reconocer cinco señales de phishing y a decidir qué hacer con un mensaje sospechoso. Toma unos 25 minutos y funciona en el celular.

**[Abrir el sitio](https://jasongutierrez-oteima.github.io/microsecuencia-tic/)** | [Retos en Genially](https://view.genially.com/6b3125f3c241df692b2ed818) | [Ficha en PDF](assets/pdf/guia-phishing.pdf) | [Registro del uso de IA](docs/guia-ia-prompt.md)

## Recorrido

| Momento | Qué hace el estudiante | Medio |
| --- | --- | --- |
| Inicio | Decide qué haría con un mensaje sospechoso y ve el video | Audiovisual |
| Desarrollo | Conoce las cinco señales, revisa un correo y descarga la ficha | Impreso |
| Cierre | Resuelve tres retos y cinco casos, y obtiene su código | Digital interactivo |

## Archivos

```
microsecuencia-tic/
├── index.html                    sitio completo (HTML, estilos y código)
├── assets/
│   ├── pdf/guia-phishing.pdf     ficha para imprimir, 2 páginas
│   ├── fonts/                    tipografías del sitio
│   └── img/                      portada y miniatura de la ficha
└── docs/
    ├── guia-ia-prompt.md         prompt empleado, fuentes y decisiones
    └── transcripcion-video.txt   texto para los subtítulos
```

<details>
<summary>Cómo cambiar el video o el Genially</summary>

En `index.html`, buscar `const CONFIG` y pegar los enlaces entre las comillas:

```js
const CONFIG = {
  video: "https://youtu.be/XXXXXXXXXXX",
  genially: "https://view.genially.com/XXXXXXXX"
};
```

`video` acepta cualquier enlace de YouTube. Para ScreenPal hay que pegar la dirección que aparece en `src` dentro del código para insertar.

</details>

<details>
<summary>Cómo comprobar el código del simulador</summary>

El código final depende del nombre y de los aciertos al primer intento. El mismo nombre con el mismo resultado da siempre el mismo código, así que el docente puede comprobarlo repitiendo el simulador.

</details>

## Equipo

Edwin Sire, Anthony Pinto y Jason Gutiérrez

Maestría en TIC, Diseño de Recursos Multimedia en Entornos Virtuales. Universidad Tecnológica OTEIMA, 2026.
