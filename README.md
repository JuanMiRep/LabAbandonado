# Lab Abandonado – Nivel del Proyecto Transversal

**Asignatura:** Motores de Videojuegos II – Actividad 1
**Autor:** Juan Miguel Muñoz Reyes
**Motor:** Unreal Engine 5.8

## Descripción
El jugador despierta en una cámara criogénica de un laboratorio subterráneo abandonado tras un accidente y debe recorrer el complejo hasta la compuerta de salida.

Recorrido: Criogenia → Pasillo → Laboratorio principal → Reactor → Salida.

## Vídeo de muestra
https://drive.google.com/file/d/1x0ttG8cGJJ1IYGw_zjtDAPKlT6f9ShwC/view?usp=sharing

## Cómo abrirlo
Abrir `LabAbandonado.uproject`. El mapa principal es `Content/Maps/Lvl_Laboratorio`.
Controles: WASD para moverse, ratón para mirar y espacio para saltar.

## Elementos destacados
- **Materiales propios** (Editor de Materiales):
  - `M_ParedLab` y `M_TechoLab`: texturas alineadas al mundo (*Absolute World Position*) para que no se estiren en superficies de cualquier tamaño.
  - `M_Parpadeo`: *Light Function* con dos ondas seno para simular un fluorescente estropeado y una alarma.
- **Iluminación** con Lumen: luces de distinto color por sala (frío en criogenia, naranja en el reactor, rojo en la salida) y exposición fija mediante Post Process Volume.
- **Niebla volumétrica** con *Volumetric Scattering* en la luz del reactor.
- **Partículas Niagara:** polvo en suspensión y chispas de un panel dañado.
- **Postprocesado:** viñeta, grano, aberración cromática, bloom y desaturación.
- **Navegación:** caminos libres entre puertas de 3 m y colisiones revisadas con `show collision`.

## Recursos de terceros
Assets gratuitos de Fab (licencia personal): Sci-Fi Laboratory – Modular Environment pack (ARK.KRA), Sci Fi lab, Sci Fi lab 02 y Sci Fi containers kit (Romain Ferre), Sci-Fi Lab Machine y Sci-Fi Laboratory Op Table (Michael Vest), Sci-Fi Door y Sci-Fi Light Pack.