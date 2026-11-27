# CharTracker

**Versión 1.8.4 | World of Warcraft 3.3.5a**

CharTracker es un addon diseñado para centralizar la información de hasta 18 personajes de una misma cuenta. Facilita la administración de recursos, profesiones, emblemas e ID de banda mediante una interfaz compacta y organizada.

## Características

- Registro automático de personajes y sus datos generales.
- Seguimiento de oro, plata, cobre, muestras de joyero y premios de cocina.
- Registro de profesiones, habilidades secundarias y equitación.
- Seguimiento de emblemas y estadísticas de PvP.
- Control de ID de banda de ICC, VoA, RS, ToC y ToGC.
- Registro global de DKP y dos paneles de notas con guardado automático.
- Eliminación individual de personajes y restablecimiento completo de registros.
- Interfaz compacta con colores de clase, iconos y tablas organizadas.
- Botón en el minimapa y almacenamiento persistente.

**Nota:** Los registros se actualizan al iniciar sesión con cada personaje. La información se almacena de manera independiente por cuenta.

## Desarrollo

Desarrollado en **Lua** mediante la API de World of Warcraft 3.3.5a. Utiliza eventos del juego, componentes nativos de interfaz y almacenamiento mediante `SavedVariables`, sin dependencias externas.

## Instalación desde GitHub

1. Descarga el ZIP del repositorio y descomprímelo.
2. Elimina cualquier sufijo como `-main` o `-1.8.4` de la carpeta para que se llame **`CharTracker`**.
3. Comprueba que `CharTracker.toc` y los archivos Lua estén directamente dentro de esa carpeta.
4. Copia `CharTracker` a `World of Warcraft/Interface/AddOns/`.
5. Activa el addon desde el menú **Complementos** del juego.

## Comandos

| **Comando** | **Acción** |
| --- | --- |
| `/ct` | Mostrar u ocultar el panel principal. |
| `/chartracker` | Acceso alternativo al panel. |
| `/ctsave` | Actualizar los datos del personaje actual. |
| `/emblems` | Abrir el panel principal. |
| `/ctdebug` | Mostrar información de diagnóstico. |
| `/ctguild` | Comprobar la detección de hermandad. |

---

*Proyecto independiente, no afiliado a Blizzard Entertainment. World of Warcraft es una marca de Blizzard Entertainment.*
