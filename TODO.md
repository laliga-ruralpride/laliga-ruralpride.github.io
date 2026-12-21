# Tareas pendientes — Web La Liga Rural Pride

- [ ] **Bloque del single "De Lunes a Viernes"** con el videoclip
  Se mantiene igual, debajo del EP (decidido el 8 de octubre, confirmado el 14 de octubre).

- [ ] **Vídeo en directo** (retomado el 16 de noviembre; se deja para más adelante)
  Cuando esté en YouTube, añadir en la página un selector "Videoclip / En directo"
  (cambio pequeño en la página única).

- [ ] **Conciertos**: se van añadiendo según salgan fechas (en `bandData.json`, cada uno
  admite `time` y `url`). Primero, el 6 de diciembre: Festival El Milanito (Zaratán),
  11 de julio de 2027 a las 14:30.

## SEO — que Google nos distinga de la liga de fútbol

Ya hecho (8 de octubre): schema `MusicGroup` en la web, title reforzado, sitemap
actualizado y verificación de Google Search Console (propiedad verificada).
Spotify for Artists ya concedido. Correo oficial de contacto: **infolaligamusica@gmail.com**.

Pendiente (editar en cada plataforma, requiere login de admin):

- [x] **Spotify → Redes sociales** (hecho el 14 de octubre): cambiar el nombre que aparece como "La Liga"
  por "La Liga Rural Pride". Si no se actualiza, el cambio definitivo va en la
  distribuidora (DistroKid/RouteNote/etc.) y tarda unos días.
- [x] **YouTube**: enlaces del canal correctos (Instagram, Spotify y Concierto EP).
  Decidido el 14 de octubre no añadir el enlace a la web.
- [x] **Spotify for Artists**: añadir enlaces sociales (Instagram, YouTube). Hecho el 14 de octubre.
- [x] **Linktree**: el botón "Web" ya apunta a `https://` (hecho el 10 de noviembre).
- [x] **Search Console** (cuenta de Google `/u/2/` del Chrome, infolaligamusica@gmail.com):
  el 11 de noviembre la web se mudó a **https://laliga-ruralpride.github.io/**
  (antes `/La-Liga-Rural-Pride/`, que ya da 404). Ese día se añadió la propiedad nueva
  (verificada sola con la etiqueta meta), se envió `sitemap.xml` y se pidió indexar la portada.
  Revisado el 16 de noviembre: 2 páginas indexadas, 0 errores. Del 10 al 14 de noviembre,
  "la liga rural pride" dio 7 impresiones y 4 clics (posición media 5,1).
  El sitemap sigue en "No se ha podido obtener", pero el archivo está bien (200, XML válido,
  enlazado en robots.txt). Al ser una web de una sola página no afecta: se deja así.
- [x] **Sacar de Google la URL antigua** `/La-Liga-Rural-Pride/`: el 23 de noviembre seguía
  indexada (Google no la rastrea desde el 8 de noviembre, aunque ya da 404), así que se pidió
  una retirada temporal en Search Console → Retirada de URLs. Cuando aparezca como "Retirada",
  se puede borrar la propiedad antigua de Search Console.
  Revisado el 29 de noviembre: ya aparece como **"Retirada temporalmente"**. La web nueva
  sigue con 2 páginas indexadas y 0 errores; del 10 al 27 de noviembre, 13 clics y 55
  impresiones (posición media 3,7), 9 clics y 18 impresiones con "la liga rural pride".
  Ese mismo día se quitó la propiedad antigua de Search Console (la retirada sigue
  activa porque se pidió desde la propiedad nueva).
  Revisado el 2 de diciembre: todo igual (2 páginas indexadas, 0 errores, URL antigua
  "Retirada temporalmente"). Del 10 al 30 de noviembre, 13 clics y 59 impresiones
  (posición media 3,6). La retirada temporal dura unos 6 meses (hasta finales de mayo de 2027).
  Revisado el 21 de diciembre: 1 página indexada (la portada, último rastreo 3 de diciembre;
  la otra que salía hasta el ~10 de diciembre era la URL antigua, ahora en "No se ha
  encontrado (404)", lo esperado). Del 10 de noviembre al 19 de diciembre, 20 clics y 118
  impresiones (CTR 16,9 %, posición media 3,8); "la liga rural pride" 14 clics/37 impr.,
  "rural pride" 0/12. El sitemap sigue en "No se ha podido obtener" aunque responde 200 con
  XML válido: no impide indexar una web de una sola página.
- [ ] **Que Google muestre "La Liga Rural Pride" y no "GitHub"** encima del resultado
  (revisar a principios de enero de 2027).
  El 3 de diciembre seguía saliendo "GitHub". La web ya declara el nombre del sitio
  (schema `WebSite` y `og:site_name`, desde el 16 de noviembre), pero Google no la
  rastreaba desde el 11 de noviembre, así que aún no lo había visto. Ese día, en Search
  Console: la prueba de la URL publicada salió bien (ya lee el canonical), se reenvió
  `sitemap.xml` (seguía en "No se ha podido obtener") y se pidió indexar la portada.
  Si en enero sigue saliendo "GitHub", la solución segura es un dominio propio
  (descartado de momento, 3 de diciembre).
- [x] **Cambiar enlaces a la web nueva**: Instagram, Linktree, YouTube, Spotify y
  portfolio (hecho el 11 de noviembre).
- [x] **Quitar el sitemap antiguo** (`/La-Liga-Rural-Pride/sitemap.xml`) de Search Console
  (hecho el 11 de noviembre).

## Mantenimiento

- [x] **Migrar de Create React App a Vite** (hecho el 11 de noviembre).
- ~~(Opcional) Valorar perfiles en Bandcamp / Apple Music~~: descartado de momento
  (16 de noviembre).
