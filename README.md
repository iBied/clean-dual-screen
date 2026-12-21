<p align="center">
  <img src="logo.png" alt="Clean Second Screen" width="160">
</p>

# Clean Second Screen · iBied 🔥

Deja limpia la pantalla inferior de tu consola Android de dos pantallas: tu imagen, GIF o vídeo a pantalla completa y las apps escondidas en un cajón.

<p align="center">
  <img src="capturas/1-limpia.jpg" alt="Pantalla de abajo limpia" width="49%">
  <img src="capturas/11-video.jpg" alt="Vídeo de fondo con el medidor y el reproductor" width="49%">
</p>

## Cómo se usa
1. Descarga [CleanSecondScreen.apk](https://github.com/iBied/clean-second-screen/releases/latest/download/CleanSecondScreen.apk), instálalo y ábrelo. Aparece en la pantalla de abajo.
2. **Doble toque** → *Añadir fondos*: **imágenes, GIF o WebP animados y vídeos** (en bucle y sin sonido). Puedes elegir varios a la vez.
   - Trae **9 fondos de ejemplo**, 5 animados y 4 fijos. Con el mismo doble toque los quitas o los vuelves a poner; si ya usabas la app, *Añadir fondos de ejemplo*.

   <img src="capturas/12-fondos.jpg" alt="Los 9 fondos de ejemplo" width="66%">

3. **Desliza** a izquierda o derecha para cambiar de fondo.
4. **Botón flotante:** tócalo para abrir el cajón de apps y arrástralo para moverlo.
   - Las apps se agrupan solas en carpetas: **Google, Juegos, Emuladores, Ports y Otras**.
   - **Mantén pulsada una app** → *Mover a…* para cambiarla de carpeta. Los ports se colocan así, a mano.
   - El icono del **cuadro medio transparente** abre una barra para ajustar la **opacidad** del cajón.

   <img src="capturas/2-cajon.jpg" alt="Cajón de apps" width="32%"> <img src="capturas/3-carpeta.jpg" alt="Una carpeta abierta" width="32%"> <img src="capturas/4-mover.jpg" alt="Mover una app de carpeta" width="32%">

5. **Botón del velocímetro** (encima del botón del cajón, y se mueve con él): abre el **medidor de rendimiento**, un panel de cristal con los **FPS reales** del juego de arriba, **CPU** y **GPU** (uso y temperatura), **RAM** y **batería** (con el tiempo que queda). Se cierra con la **✕**, tocándolo o con el mismo botón. Solo mide mientras está abierto, así que no gasta batería de más.
   - Sus textos toman el **color de tu fondo de pantalla** (el que más contrasta). Con el botón **arcoíris**, al lado de la ✕, eliges un **color fijo** de la paleta o vuelves al automático (**A**).
   - Tiene su propio botón de **opacidad** (el cuadro medio transparente, junto al arcoíris), independiente del cajón.
   - Si tienes **ClusterTune**, el medidor muestra botones para cambiar de perfil: **Stock, Small, Medium y Large**. La primera vez ClusterTune te pide permiso: pulsa *Allow*, toca cualquier perfil y *Save*. Si no tienes ClusterTune, los botones no aparecen. Después de apagar o reiniciar la consola hay que abrir ClusterTune una vez; si no, la app te avisa con un botón para abrirlo.

   <img src="capturas/5-medidor.jpg" alt="Medidor de rendimiento" width="32%"> <img src="capturas/6-colores.jpg" alt="Paleta de colores" width="32%"> <img src="capturas/7-opacidad.jpg" alt="Opacidad del medidor" width="32%">

6. **Botón de la nota** (encima del velocímetro): abre el **reproductor de música**, con portada, anterior, pausa, siguiente y una barra que sube o baja **solo la música**, sin tocar el volumen del juego.
   - La primera vez, tócalo y activa el **acceso a notificaciones**: Android lo pide para saber qué suena. La app no lee ni guarda tus notificaciones.
   - Solo, se arrastra a donde quieras. Con el medidor abierto se coloca debajo.
   - Si una flecha sale **apagada**, es que tu app de música no permite esa acción (por ejemplo, *anterior* en Spotify sin Premium).
   - Si sale *Volumen no disponible ahora*, la app de música no deja controlar su sonido en ese momento: pasa en los anuncios de Spotify, y a veces basta con pausar y reanudar. Con los navegadores no se puede.

   <img src="capturas/8-musica.jpg" alt="Reproductor de música" width="49%"> <img src="capturas/9-medidor-y-musica.jpg" alt="Medidor y reproductor juntos" width="49%">

7. **Doble toque** sobre un fondo → *Quitar este fondo*.

   <img src="capturas/10-menu.jpg" alt="Menú" width="49%">

8. **Pulsación larga** para ocultar la app. Vuelve con su icono.

Para que se abra sola al encender la consola: doble toque → *Abrir al encender la consola* y activa **Mostrar sobre otras apps**.

Desde la **v1.7** la app te avisa sola cuando hay una versión nueva y la instala con un toque. Si vienes de una versión anterior, descarga esta una vez a mano.

## Si sale «Ajuste restringido»
Desde Android 13, el sistema bloquea el acceso a notificaciones en las apps instaladas desde fuera de Google Play. Solo hace falta quitarlo si quieres el reproductor:
1. Toca *¿«Ajuste restringido»? Toca aquí* en el reproductor. Se abre la información de la app.
2. Menú **⋮** de arriba → **Permitir ajustes restringidos**.
3. Vuelve al reproductor y activa el acceso.

Si tu consola no muestra ese menú (pasa en la AYN Thor), se puede quitar desde un PC con la depuración USB activada:
```
adb shell appops set com.ibied.fondo ACCESS_RESTRICTED_SETTINGS allow
```

## A tener en cuenta
- Necesita **Android 12 o superior** y **dos pantallas**.
- Se **adapta al tamaño de cada pantalla**. Probada en la **AYN Thor** y la **Retroid Pocket Duo** (la v1.8 y la v1.9, en la Thor), y con otros tamaños simulados.
- Los **fondos de ejemplo** son originales y se publican como [CC0](https://creativecommons.org/publicdomain/zero/1.0/deed.es): úsalos como quieras.
- Los **vídeos y GIF** gastan más batería que una imagen, también mientras juegas. Con la pantalla de abajo tapada por otra app se paran. Que un vídeo se vea depende de los formatos que admita tu consola.
- Con un fondo animado, los **FPS** del medidor pueden salir más altos que los del juego: en consolas como la AYN Thor el sistema cuenta las dos pantallas juntas. Para medir un juego, pon una imagen fija.
- En el medidor, si la consola tiene la GPU a frecuencia fija (modo rendimiento alto), el sistema no da su % de uso: verás los MHz y la temperatura.
- Si pulsas *Inicio* en la pantalla de abajo, se cierra y hay que volver a abrirla.

▶ [Suscríbete a iBied en YouTube](https://www.youtube.com/@iBied?sub_confirmation=1)
