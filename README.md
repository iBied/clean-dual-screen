<p align="center">
  <img src="logo.png" alt="Clean Dual Screen" width="160">
</p>

# Clean Dual Screen · iBied 🔥

Un inicio limpio para consolas Android de **dos pantallas**: un fondo en cada una (imagen, GIF o vídeo), las apps en un cajón de cristal, widgets y, abajo, la música y el rendimiento de tu juego.

Antes se llamaba *Clean Second Screen*. Es la misma app: se actualiza encima y conserva tus fondos y ajustes.

<p align="center">
  <img src="capturas/13-dos-pantallas.jpg" alt="Las dos pantallas con el fondo Rainbow" width="80%">
</p>

## Dos formas de usarla
**Como inicio de las dos pantallas** (nuevo en la v2.0): doble toque → *Usar como inicio en las dos pantallas*.
- **Arriba:** su propio fondo, el cajón de apps y los widgets. También se maneja con el mando.
- **Abajo:** su propio fondo y los botones de rendimiento y música.
- Para abrir una app en la pantalla de abajo, **mantenla pulsada** en el cajón → *Abrir en la pantalla de abajo*.
- Se abre sola al encender, y el botón de inicio de cada pantalla vuelve a la suya.
- Para volver a tu inicio de antes: doble toque → *Usar otra pantalla de inicio*.

<img src="capturas/14-cajon-arriba.jpg" alt="Cajón de apps en la pantalla de arriba" width="49%"> <img src="capturas/15-abrir-abajo.jpg" alt="Abrir una app en la pantalla de abajo" width="49%">

**Solo en la pantalla de abajo**, como hasta ahora: ábrela con su icono y arriba sigue tu inicio de siempre. Ahí el cajón está abajo.

<img src="capturas/1-limpia.jpg" alt="Pantalla de abajo limpia" width="49%"> <img src="capturas/11-video.jpg" alt="Vídeo de fondo con el medidor y el reproductor" width="49%">

## Widgets (nuevo en la v2.1)
**Reloj** de cristal, **Seguir jugando** (los últimos juegos y emuladores que abriste desde la app), **batería** y **almacenamiento** (con la microSD).
- Abre el cajón y toca el icono de arriba a la izquierda para ponerlos.
- **Mantén pulsado** un widget para moverlo. Con la esquina cambias su tamaño, con el panel el color y la opacidad, y con la **✕** lo quitas.
- Sobre un fondo claro, los que no llevan tarjeta se escriben en oscuro.
- Van en la pantalla del cajón: arriba si la app es tu inicio, y abajo si no lo es.

<img src="capturas/16-widgets.jpg" alt="Widgets en la pantalla de arriba" width="49%"> <img src="capturas/17-editar-widget.jpg" alt="Color y opacidad de un widget" width="49%">

## Cómo se usa
1. Descarga [CleanDualScreen.apk](https://github.com/iBied/clean-dual-screen/releases/latest/download/CleanDualScreen.apk), instálalo y ábrelo. Aparece en la pantalla de abajo.
2. **Doble toque** → *Añadir fondos*: **imágenes, GIF o WebP animados y vídeos** (en bucle y sin sonido). Puedes elegir varios a la vez.
   - Trae **14 fondos de ejemplo** para cada pantalla, 10 animados y 4 fijos. Cinco son parejas que cruzan de una pantalla a la otra: *Rainbow*, a juego con la AYN Thor Rainbow; *16Bit*, a juego con la Retroid Pocket Duo 16Bit; y, nuevos en la v2.2, *Color*, *Grafito* y *Mono*, para la Anbernic RG DDS. Con el mismo doble toque los quitas o los vuelves a poner; si ya usabas la app, *Añadir fondos de ejemplo*.

   <img src="capturas/12-fondos.jpg" alt="Otros 9 fondos de ejemplo" width="60%"> <img src="capturas/19-duo.jpg" alt="Fondo 16Bit en la Retroid Pocket Duo" width="36%">

   <img src="capturas/20-dds.jpg" alt="Color, Grafito y Mono en la Anbernic RG DDS" width="98%">

3. **Desliza** a izquierda o derecha para cambiar de fondo.
4. **Botón flotante:** tócalo para abrir el cajón de apps y arrástralo para moverlo.
   - Las apps se agrupan solas en carpetas: **Google, Juegos, Emuladores, Ports y Otras**.
   - **Mantén pulsada una app** → *Mover a otra carpeta*. Los ports se colocan así, a mano.
   - **Mantén pulsada una app** → *Desinstalar* (nuevo en la v2.3). Android te pide confirmarlo; en las apps que vienen con la consola no aparece.
   - **Nueva carpeta** crea las tuyas: ponles nombre y elige sus apps.
   - **Mantén pulsada una carpeta** para cambiarle el nombre, elegir sus apps o cuántas se ven sin abrirla (**4, 6, 8 o todas**). Las tuyas también se pueden eliminar; sus apps vuelven a su carpeta de siempre.
   - El icono del **cuadro medio transparente** abre una barra para ajustar la **opacidad** del cajón.

   <img src="capturas/2-cajon.jpg" alt="Cajón de apps" width="32%"> <img src="capturas/3-carpeta.jpg" alt="Una carpeta abierta" width="32%"> <img src="capturas/4-mover.jpg" alt="Mover una app de carpeta" width="32%">

   <img src="capturas/18-carpeta.jpg" alt="Ajustes de una carpeta" width="49%">

5. **Botón del velocímetro** (encima del botón del cajón, y se mueve con él): abre el **medidor de rendimiento**, un panel de cristal con los **FPS reales** del juego de arriba, **CPU** y **GPU** (uso y temperatura), **RAM** y **batería** (con el tiempo que queda). Se cierra con la **✕**, tocándolo o con el mismo botón. Solo mide mientras está abierto, así que no gasta batería de más.
   - Sus textos toman el **color de tu fondo de pantalla** (el que más contrasta). Con el botón **arcoíris**, al lado de la ✕, eliges un **color fijo** de la paleta o vuelves al automático (**A**).
   - Tiene su propio botón de **opacidad** (el cuadro medio transparente, junto al arcoíris), independiente del cajón.
   - **FPS del juego (nuevo en la v2.3)**: cuentan solo el juego, sin los fondos animados. Se activan **una sola vez**:
     - **AYN Thor y Retroid Pocket Duo**, sin PC: en el medidor, *Activar FPS del juego* → *Activar ahora*.
     - **Anbernic RG DDS**, con un PC: activa la depuración USB, conecta la consola y ejecuta `adb shell pm grant com.ibied.fondo android.permission.DUMP`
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

8. **Pulsación larga** para ocultar la app. Vuelve con su icono. (Si es tu inicio, abre el menú.)

Si no la usas como inicio y quieres que se abra sola al encender la consola: doble toque → *Abrir al encender la consola* y activa **Mostrar sobre otras apps**.

Cuando hay una versión nueva, la app te avisa sola y la instala con un toque. Desde la **v2.1.1** lo mira cada hora y en cuanto hay internet, y también puedes pedírselo: doble toque → *Buscar actualizaciones*. Si vienes de una versión anterior a la v1.7, descarga esta una vez a mano.

## Si sale «Ajuste restringido»
Desde Android 13, el sistema bloquea el acceso a notificaciones en las apps instaladas desde fuera de Google Play. Solo hace falta quitarlo si quieres el reproductor:
1. Toca *¿«Ajuste restringido»? Toca aquí* en el reproductor. Se abre la información de la app.
2. Menú **⋮** de arriba → **Permitir ajustes restringidos**.
3. Vuelve al reproductor y activa el acceso.

Si tu consola no muestra ese menú (pasa en la AYN Thor), se puede quitar desde un PC con la depuración USB activada:
```
adb shell appops set com.ibied.fondo ACCESS_RESTRICTED_SETTINGS allow
```

## Si deja de ser tu inicio
Si Android te pide elegir una aplicación de inicio, o *Clean Dual Screen* sale marcada en los ajustes pero no se abre: **Ajustes → Aplicaciones → Aplicaciones predeterminadas → Aplicación de inicio**, elige otra y después vuelve a elegir *Clean Dual Screen*.

## A tener en cuenta
- Necesita **Android 12 o superior** y **dos pantallas**.
- Se **adapta al tamaño de cada pantalla**. Probada en la **AYN Thor**, la **Retroid Pocket Duo** y la **Anbernic RG DDS** y con otros tamaños simulados.
- Los **fondos de ejemplo** son originales y se publican como [CC0](https://creativecommons.org/publicdomain/zero/1.0/deed.es): úsalos como quieras.
- Los **vídeos y GIF** gastan más batería que una imagen, también mientras juegas. Cada uno se para cuando otra app tapa su pantalla. Que un vídeo se vea depende de los formatos que admita tu consola.
- Si no activas los **FPS del juego**, el medidor enseña los de la pantalla (*FPS PANTALLA*), que con un fondo animado salen más altos; en la RG DDS sale `--`. En los emuladores se cuentan los fotogramas que el emulador saca en pantalla.
- En la **Anbernic RG DDS** el medidor no muestra la CPU (sale como `--`): su Android no deja que las apps la lean.
- En el medidor, si la consola tiene la GPU a frecuencia fija (modo rendimiento alto), el sistema no da su % de uso: verás los MHz y la temperatura.
- Si no la usas como inicio y pulsas *Inicio* en la pantalla de abajo, se cierra y hay que volver a abrirla.

▶ [Suscríbete a iBied en YouTube](https://www.youtube.com/@iBied?sub_confirmation=1)
