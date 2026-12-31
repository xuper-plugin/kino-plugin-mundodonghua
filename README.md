# MundoDonghua para Kino

Plugin de [Kino](https://github.com/kinotvapp/kino-light) para ver **donghua** (animación china) en español de
[mundodonghua.com](https://www.mundodonghua.com/): latino, castellano o subtitulado.

> Plugin no oficial. El catálogo y los videos pertenecen a mundodonghua.com y a los servidores donde están alojados; este plugin solo los
> lista y abre dentro de Kino.

## Instalar

En Kino: **Plugins ▸ Agregar plugins ▸ +** (en la TV, **Ajustes ▸ Plugins ▸ +**), y pega:

```
xuper-plugin/kino-plugin-mundodonghua
```

Necesita el plugin **Kino Resolver** (`xuper-plugin/kino-plugin-kino-resolver`), que abre los servidores de video: mientras falte,
la pantalla muestra el botón para instalarlo y no reproduce nada.

Kino pide tres permisos en rojo: *abrir páginas web ocultas para encontrar el video*, *reproducir video desde cualquier servidor que
indique* y *conectarse a cualquier servidor público* (solo https, nunca tu red local). Hacen falta porque algunos servidores del sitio (Filemoon, VOE, StreamP2P) arman su dirección con JavaScript.

## Qué trae

- **Una pantalla propia** (se abre desde el botón **Plugins**) con cuatro pestañas —*Novedades*, *Series*, *Géneros* y *Películas*— y un destacado con la primera carátula.
- **Inicio** con *Nuevos episodios*, *En emisión*, *Donghuas* y *Películas*, cada fila con «Ver más» y páginas.
- **Categorías**: 24 géneros del sitio (Acción, Artes Marciales, Cultivación, Fantasía, Romance…), cada uno con su lista por páginas.
- **Búsqueda** por título, **ficha** con sinopsis y géneros, **temporadas y episodios**, y **descarga**.
- **Ajustes ▸ MundoDonghua**: mostrar todo, solo doblados (latino o castellano) o solo subtitulados; **servidor preferido** (se prueba primero); y vaciar la caché.
- Las carátulas son las del propio sitio, y el icono es su logo (la mascota de Mundo Donghua).

## Servidores

Cada episodio ofrece varios servidores: Kino abre el primero que funcione y deja los demás en el menú **Servidor**:

| Servidor | Cómo se abre |
| --- | --- |
| VidHidePro, EmbedWish (StreamWish), Filemoon/ByseSX y VOE | Kino Resolver |
| Asura | una petición a su lista de reproducción |
| VGEmbed y StreamP2P | el navegador oculto de Kino (`kino.browser`) |

Lo que Kino Resolver no puede abrir también pasa al navegador oculto, que solo funciona dentro de la app (no en el kit de Node) y nunca
resuelve una verificación humana: si un servidor la pide, se salta.

## Límites

- Asura se cae a veces y varios enlaces de VOE y VGEmbed ya no existen: el plugin los intenta
  y pasa al siguiente.
- Cada género es una página enorme del sitio (hasta 430 KB); se pide una vez y se reparte en páginas de 24.

## Desarrollo

```
npm test            # pruebas sin red
npm run validate    # compila plugin.js y valida el manifiesto con el kit
node sdk/run.mjs ./plugin.js home
node sdk/run.mjs ./plugin.js resolve 'e:renegade-immortal:163'
```

Licencia Apache-2.0 (ver `LICENSE` y `NOTICE`).
