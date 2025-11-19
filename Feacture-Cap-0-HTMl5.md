# Capitulo 0: 5 COSAS QUE DEBES DE SABER SOBRE HTML5

## 1. No solo es una sola cosa importante

"¿Cómo puedo empezar a usar HTML5 si los navegadores antiguos no lo admiten?"
La pregunta en si es engañosa. HTML5 no todo es homogéneo, son un conjunto de características, individuales, por lo que no se puede detectar en si la "compatibilidad con HTML5" porque no tiene sentido porque si es compatible pero, en el caso de la compatibilidad de algunas otras características especificas, como canvas, video o geolocalización

![enter image description here](https://mislav.github.io/diveintohtml5/i/video.png)

HTML no son solo etiquetas aunque esa sea la parte mas importante, no lo es todo, tambien es como interactúan esos corchetes angulares en JavaScript, a través del modelo de Objetos del Documento (DOM). HTML5 no solo es definida por una etiqueta <video> sino que también existen una API DOM correspondiente para video, en el DOM. Puedes usar esta API para detectar la compatibilidad con diferentes formatos de video, 

## 2. No necesitas tirar nada

No necesitas desechar tu marcado actual. No necesitas volver a aprender lo que ya has aprendido o ya sabes. Si tu aplicación web ya funcionaba en HTML4 seguirá funcionando aunque la cambies a HTML5
![HTML5](https://mislav.github.io/diveintohtml5/i/forms.png)

HTML5 es compatible con todos los controles de formulario de HTML4 y incluye los nuevos controles de entrada.
Algunos de ellos serian los controladores deslizantes y los selectores de fecha, por ejemplo: el email input el cual se ve como un cuadrado de texto, pero los navegadores móviles personalizan su teclado en pantalla para facilitar la escritura de direcciones de correo electrónico. 

## 3. Es fácil empezar

Actualizar a HTML5 es muy sencillo, tan sencillo que como cambiar el `doctype`. `El doctype`ya debería de estar en la primera línea de cada página de cada pagina HTML. En las versiones anteriores de HTML era difícil definir los doctypes, y elegir el correcto resultaba complicado. En HTML5, solo hay un doctype:

> `<!DOCTYPE html>`

Actualizar al doctype HTML5 no puede y no debería afectar a tu codigo HTML ya que las etiquetas HTML4 seguiran siendo compatibles para HTML5

![enter image description here](https://mislav.github.io/diveintohtml5/i/markup-with-arrow.png)

## 4. Ya funciona

En el caso de que quieras reproducir un video o diseñar formularios mejorados o crear aplicaciones web que funcionen sin necesidad de estar conectado a conexión a internet ya que cuanta con un amplio soporte.
Firefox, Safari, Chrome, Opera y los navegadores móviles ya son compatibles con canvas, video, geolocalización, almacenamiento local y mucho más.
Google ya admite anotaciones de microdatos. incluso Microsoft, que rara vez se caracteriza por ser pionera en el soporte de estándares, es compatible con la mayoría de las funciones de HTML5 en internet Explorer 9.

![enter image description here](https://mislav.github.io/diveintohtml5/i/rel-email.png)

## 5. Ha llegado para quedarse

Tim Berners-Lee inventó la World Wide Web a principios de la década de 1990. Después fundó el W3C para que actuara como garante de los estándares web, función que la organización ha desempeñado durante más de 15 años. Esto es lo que el W3C declaró sobre el futuro de los estándares web en julio de 2009:

> Hoy, el Director anuncia que, una vez que expire el mandato del Grupo de Trabajo XHTML 2, como estaba previsto a finales de 2009, dicho mandato no se renovará. Con esta medida, y al aumentar los recursos del Grupo de Trabajo HTML , el W3C espera acelerar el progreso de HTML5 y clarificar su postura respecto al futuro de HTML .
