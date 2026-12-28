# El Potrero: web para canchas de fútbol 5

La página entera es una cancha de noche, con reservas en un tablero de estadio.

**[Probala online](https://nachoggarcia1.github.io/demo-futbol5/)**

![Captura de la página](captura.png)

## Qué tiene

- Reflectores que se encienden al entrar y una pelota que baja por la línea de costado mientras recorrés la página.
- Tablero de turnos con letras de luces.
- Sorteo de equipos con camisetas y división del precio entre los jugadores.
- Mensaje listo para copiar y pegar en el grupo.

## Cómo verla

Entrá a [nachoggarcia1.github.io/demo-futbol5/](https://nachoggarcia1.github.io/demo-futbol5/), o descargá el repositorio y abrí `index.html` en el navegador. No hay que instalar nada.

## Reservas

Es una demo: el negocio y los precios son inventados. Los turnos se leen y se guardan de verdad en [TurnoYA](https://reservaya-3wy8.onrender.com), con nombre, WhatsApp y un PIN de 4 números; las reservas de prueba se borran de la agenda al día siguiente. Si TurnoYA no responde, la página sigue funcionando con turnos simulados.

Para usarla con otro negocio alcanza con cambiar `slug` en el objeto `CLUB`, al principio del script. Las canchas, los precios y la seña se cargan desde el panel de TurnoYA.

## Tecnología

HTML, CSS y JavaScript sin frameworks, en un solo archivo.
