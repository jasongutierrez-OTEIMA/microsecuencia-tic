# Registro del uso de inteligencia artificial

- Herramienta: Claude (Anthropic)
- Fecha: 27 de diciembre de 2026
- Equipo: Edwin Sire, Anthony Pinto y Jason Gutiérrez
- Base: plantilla de la Sección 5 de la Guía Metodológica y Técnica del curso

## 1. Prompt

```
Actúa como un Diseñador Instruccional Senior y Especialista en Recursos Multimedia Educativos.
Tu tarea es estructurar una microsecuencia de aprendizaje autoinstruccional completa,
rigurosa y concisa, lista para integrarse en un portal web educativo.

Parámetros del proyecto:
- Tema de Especialidad del Grupo: Phishing, cómo reconocerlo
- Público Objetivo: estudiantes de educación media

Genera de manera estructurada los siguientes cuatro componentes:

1. IDENTIFICACIÓN Y SÍNTESIS
   - Título formal y motivador para la microsecuencia web.
   - Síntesis instruccional (máximo 2 líneas) explicando la relevancia del contenido disciplinar.
   - Objetivo de aprendizaje redactado en función de competencias observables.

2. GUION DE CÁPSULA AUDIOVISUAL SCREENPAL (Duración: 2 a 5 minutos)
   - Escaleta temporal condensada:
     * Minuto 0:00 - 0:45: Gancho pedagógico y planteamiento del problema / desafío.
     * Minuto 0:45 - 2:30: Exposición conceptual y procedimental clave con captura en pantalla.
     * Minuto 2:30 - 3:45: Demostración práctica aplicada paso a paso.
     * Minuto 3:45 - 4:30: Síntesis de aprendizajes, conclusiones y llamada a la acción.
   - Indicaciones técnicas visuales (webcam, screencast, b-roll) y locución clara.

3. RESUMEN ESTRUCTURADO PARA FICHA IMPRESA (PDF - 1 o 2 páginas)
   - Glosario de 3 conceptos técnicos indispensables.
   - Flujo metodológico secuenciado en viñetas operativas.
   - Matriz de errores frecuentes con sus diagnósticos y soluciones inmediatas.

4. EXPERIENCIA INTERACTIVA GAMIFICADA (GENIALLY)
   - Inicio: pregunta detonante / predicción previa para activar conocimientos.
   - Desarrollo: 3 retos secuenciados con retroalimentación explícita del error.
   - Cierre: simulador / desafío final con código alfanumérico de verificación
     y referencias académicas.
```

## 2. Condiciones adicionales

- Usar el sitio de Big Data que se mostró en el curso como referencia de estructura (Inicio, Desarrollo, Cierre).
- Todo el sitio en un solo archivo `index.html`, sin librerías externas. Las tipografías y las imágenes están en `assets/`.
- Mensajes, colegio y banco inventados, con direcciones `.example`, para no imitar a ninguna institución real.
- Datos de Panamá con fuente citada.

## 3. Resultado

| Componente | Dónde está |
| --- | --- |
| Título, síntesis y objetivo | Portada de `index.html` |
| Pregunta detonadora | Sección Inicio, mensaje de la beca |
| Guion y transcripción | `docs/transcripcion-video.txt` |
| Ficha impresa | `assets/pdf/guia-phishing.pdf` |
| Diagnóstico y laboratorio | Sección Desarrollo |
| Tres retos en Genially | https://view.genially.com/6b3125f3c241df692b2ed818 |
| Simulador con código | Sección Cierre |

El borrador del Genially se generó con la IA de Genially (formato Quiz, 3 preguntas, estilo Hand-drawn) a partir de las preguntas de este proyecto. Después se rehicieron los retos 1 y 2, el repaso y la pantalla final, y se escribieron las explicaciones de cada respuesta.

## 4. Decisiones de diseño

- El contenido se divide en tramos cortos que el estudiante abre a su ritmo (principio de segmentación).
- En los mensajes y ejercicios, el amarillo marca lo que hay que mirar (principio de señalización).
- No hay música ni imágenes de relleno: la ilustración de la portada muestra los mensajes que después se trabajan (principio de coherencia).
- El mensaje de la beca abre la secuencia y vuelve al final con sus señales marcadas, para que el estudiante compare su primera respuesta.
- Los textos hablan de tú (principio de personalización).
- Cada error explica su causa y permite volver a intentar.

Los principios se tomaron de Mayer (2023).

## 5. Fuentes

- Candanedo Yau, R. M. (2025). Phishing y spam: Un correo malintencionado. Seguridad digital de tu información ante el robo de datos. *Acción y Reflexión Educativa*, (51), 235–254. https://doi.org/10.48204/j.are.n51.a8862
- Hernández, A. (2026, 27 de noviembre). Panamá supera los 5,500 casos de estafas y fraudes en los primeros diez meses de 2026. *Infobae*. https://www.infobae.com/panama/2026/11/27/panama-supera-los-5500-casos-de-estafas-y-fraudes-en-los-primeros-diez-meses-de-2026/
- Instituto Nacional de Ciberseguridad [INCIBE]. (s. f.). *Phishing*. Recuperado el 27 de diciembre de 2026, de https://www.incibe.es/ciudadania/tematicas/ingenieria-social-fraudes-online/phishing
- Mayer, R. E. (2023). Research-based principles for designing multimedia instruction. En C. E. Overson, C. M. Hakala, L. L. Kordonowy y V. A. Benassi (Eds.), *In their own words: What scholars and teachers want you to know about why and how to apply the science of learning in your academic setting* (pp. 143–157). Society for the Teaching of Psychology. https://www.unh.edu/teaching-learning-resource-hub/sites/default/files/media/2023-06/itow-research-based-principles-for-designing-multimedia-instruction-mayer.pdf
- Ministerio Público de Panamá. (s. f.-a). *Denuncia de delito informático*. Recuperado el 27 de diciembre de 2026, de https://ministeriopublico.gob.pa/denuncias/denuncia-del-delito-informatico
- Ministerio Público de Panamá. (s. f.-b). *Intentan suplantar la identidad del Ministerio Público creando sitio web fraudulento* [Nota de prensa]. Recuperado el 27 de diciembre de 2026, de https://ministeriopublico.gob.pa/notas-de-prensa/ntentan-suplantar-la-identidad-del-ministerio-publico-creando-sitio-web-fraudulento/
- Paz, F. (2026, 15 de abril). Phishing es el principal ataque informático que se registra en el país. *Panamá América*. https://www.panamaamerica.com.pa/tecnologia/phishing-es-el-principal-ataque-informatico-que-se-registra-en-el-pais-1260704
