# Changelog

## 0.6.1

- On the TV, the Telegram welcome sits in the middle of the screen and the floating Telegram button no longer shows

## 0.6.0

- Telegram (std 1.12.0), behind the owner's remote switch: a welcome picture once per device (TV: QR; phone: tap or Join) and a Telegram floating button on the home

## 0.5.13

- Home rows open their full list with Ver más

## 0.5.12

- The catalog door also lists a series' episodes, for the author's other plugins (std 1.10.1)

## 0.5.11

- Every Home row is typed anime, the movies row too (donghua is Chinese animation), so Kino's Home by categories fills its Anime shelf; new episodes lead

## 0.5.10

- Categorías: every genre tile now shows a picture (a well-known donghua or anime of the genre, static, no extra requests; Ecchi and Harem stay plain)

## 0.5.7

- A rich Home that opens at once: a ready slider (TMDB backdrops and synopses) and at least 4 rows, from a snapshot in this repository refreshed every 6 hours (the site only as a fallback) (std 1.8.1)

## 0.5.6

- Back arrow instead of the X: leaving goes back to where you came from (std 1.7.1)

## 0.5.5

- Catalog door: Da-Video finds titles here (std 1.7.0)

## 0.5.4

- Kino's own settings form shows again in Ajustes (settingsIn both); Retry keeps the queued work (std 1.6.2)

## 0.5.3

- Back closes the search box (the screen declares onBack while searching) instead of the whole screen (std 1.6.1)

## 0.5.2

- Back closes the search box instead of the screen; a tab Kino cut short offers Retry instead of skeletons; fewer TMDB lookups per tick (std 1.6.0)

## 0.5.1

- The standard screen catches up: a hero from TMDB backdrops when the site has none, TMDB lookups three at a time, one card shape per rail, a row's English title (std 1.5.1)

## 0.5.0

- The standard xuper-plugin screen (src/std 1.4.0): one bar with the logo and the name, Buscar (the words go to Kino's own search) and Ajustes (Kino's own form of the settings, and the donation); a hero of slides; cards and slides open Kino's own title page. The plugin's own search page is gone. apiVersion 30 (Kino 0.9.91).

## 0.1.7

- Home (and every call) leaves at its own budget: Kino waits for every request a call left running before it delivers the answer, so a Home that skipped a slow row was still held until that request ended or retried (measured on users' devices: Home ran 21-34 s with rows logged as skipped, and Kino threw the answer away at 20 s). The plugin now asks Kino to drop what a call leaves running (`globalThis.__kinoDropPendingFetches = true`, read by Kino 0.9.55 and later; an older Kino ignores it), with a test (`test/dropFetches.test.mjs`).

## 0.1.6

- Home answers inside Kino's 20 s. Measured on users' devices (TV boxes and sticks) Home ran 21-26 s and Kino threw the whole answer away: the rows were asked with `Promise.all`, so the slowest site (each request may wait 15 s) decided. Now the rows are asked together and the ones that answer inside 11 s are shown; slow ones go on filling the cache for the next opening, and the last Home that worked is kept (12 h) for when none answers in time (`src/util/home.js`, tests in `test/home.test.mjs`).

## 0.1.5

- A search that finds nothing now tries the work's original title and the other titles Kino knows (`originalTitle`, `altTitles`) and the typed text cut at its first colon or dash, and an empty answer is no longer kept in the cache for ten minutes. (Found searching "Yosuga no Sora" in SoloLatino.)
  / Una búsqueda sin resultados ahora prueba el título original, los otros títulos que Kino conoce y el texto cortado en el primer dos puntos o guion; una respuesta vacía ya no se guarda diez minutos en la caché.

## 0.1.4

- Search inside a "Ver más" page (`scopedSearch`: the movies page keeps movies, the others keep series), the audio language on each title (`lang`) and `telemetry`.
  / Búsqueda dentro de una página «Ver más», el idioma de audio en cada título y `telemetry`.

## 0.1.3

- Declares `callistanise.com` (where VidHide redirects) so Kino no longer interrupts the episode with a permission question.
  / Declara `callistanise.com` (adonde redirige VidHide): Kino ya no interrumpe el episodio con una pregunta de permiso.

## 0.1.2

- Declares `mdplayer.xyz` (the Asura server's host) so Kino no longer asks to allow it in the middle of an episode.
  / Declara `mdplayer.xyz` (host del servidor Asura): Kino ya no pide permiso a mitad de un episodio.

## 0.1.1

- Settings: **Preferred server** (automatic, VidHide, StreamWish, Filemoon, VOE, StreamP2P or Asura): the one chosen is tried first and the rest follow.
  / Ajustes: **servidor preferido**; se prueba primero y, si falla, los demás.

## 0.1.0

- First version, built on Kino's plugin API from the start: **Home rows** (new episodes, airing, all, movies), a **section of its own**
  ("Donghua", tabs novedades, series, géneros, películas, a hero with the first cover), **categories** (24 of the site's 45 genres, each a
  paged list), **search**, **seasons and episodes**, a **page of its own** for a show (`details`), a **settings form** (show only dubbed or
  only subtitled, status, clear the cache), a magenta **theme**, the **download** capability and English texts. Needs Kino 0.9.55.
  Servers: VidHidePro and EmbedWish (StreamWish) with plain requests; Asura (a playlist address) with one request; Filemoon/ByseSX, VOE and
  StreamP2P through the hidden browser (`kino.browser.capture`, at most three pages per resolve), which only works in the app.
  / Primera versión, con la API de Kino desde el principio: filas de Inicio, sección propia, categorías por género, búsqueda,
  temporadas y capítulos, ficha propia, ajustes, tema magenta, descargas y textos en inglés. Servidores: VidHidePro y EmbedWish sin
  navegador; Asura con una petición; Filemoon, VOE y StreamP2P con el navegador oculto.
