# Marc Márquez · 93 — El archivo

Sitio de homenaje (no oficial) a Marc Márquez: 19 temporadas, 10 títulos del mundo,
106 victorias y todos los récords de su carrera. Página única, HTML + CSS + JS sin
frameworks ni dependencias de build.

**En producción:** https://marquez-93.vercel.app

## Contenido

- Portada con foto a sangre, banda de cifras y el 93 como marca de agua.
- Despedida (anuncio del 27 de noviembre de 2026) y cita.
- Trayectoria: 17 fechas, de Donington 2008 a Cheste 2026.
- Palmarés: las 10 coronas con moto, equipo, victorias y puntos.
- Números: tabla por categoría, gráfico de victorias por temporada y tabla de las 19 temporadas.
- Récords vigentes.
- Galería de 10 fotos con visor: al hacer clic se abre la ficha del gran premio con lo que consiguió.

## Estructura

```
index.html              todo el sitio (CSS y JS embebidos)
assets/img/*-400.jpg    variantes responsive (400 / 800 / 1600 px)
assets/img/*.jpg        originales descargados de Wikimedia Commons
assets/img/credits.json autor, licencia y fecha de cada foto
```

## Datos

Cifras cerradas tras el Gran Premio de Malasia de 2026 (antes de Valencia).
Fuentes: Wikipedia (artículo y anexo de victorias) y prensa del día del anuncio.
Para añadir la última carrera, edita el bloque `#numeros` y la ficha `2012` del
timeline está ya corregida (título de Moto2 ganado en Australia, no en Valencia).

## Despliegue

```bash
vercel deploy --prod --yes
```

El proyecto está vinculado en `.vercel/project.json` (no versionado).
Sin build: Vercel sirve la carpeta tal cual.

## Créditos

Fotografías de Wikimedia Commons: Lukas Raich, Denkmit, René 2782, Liauzh,
Alberto-g-rovi (CC BY-SA 4.0 / 3.0), Box Repsol (CC BY 2.0) y TeamEG00
(dominio público). Cada imagen indica autor y licencia en el propio sitio.

Sitio no afiliado a Marc Márquez, Ducati Lenovo Team, Dorna Sports ni MotoGP.
