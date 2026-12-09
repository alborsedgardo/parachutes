# The Parachutes · App de la banda

App para que los integrantes vean los shows confirmados, escuchen el set en MP3 y abran el playlist de Spotify. Se monta gratis en GitHub Pages y se instala en el teléfono con el logo de la banda.

## Publicarla (una sola vez)

1. Entra a GitHub con la cuenta que quieras usar para la banda.
   - Para no mezclarla con el fantasy de Gil's Arena, lo ideal es una cuenta aparte (por ejemplo `theparachutespr`). Si usas la misma cuenta, crea un **repositorio nuevo**; el fantasy no se toca.
2. Crea un repositorio nuevo, **público**, llamado `parachutes` (o el nombre que quieras).
   - **No** lo llames `tuusuario.github.io`: ese nombre es especial y podría chocar con otra página que ya tengas.
3. Toca **Add file → Upload files** y arrastra **todo el contenido** de esta carpeta (los archivos y las carpetas `img` y `mp3`). Toca **Commit changes**.
4. Ve a **Settings → Pages**. En *Source* escoge **Deploy from a branch**, rama **main**, carpeta **/ (root)**, y toca **Save**.
5. En uno o dos minutos la app queda en:
   `https://TUUSUARIO.github.io/parachutes/`
6. Mándale ese link a la banda. Dentro de la app hay un botón **“Instalar app”** que les explica cómo instalarla.

## Añadir o cambiar un show

Abre `shows.json` en GitHub, toca el lápiz (✏️) y copia un bloque como este. Separa cada show con una coma:

```json
{
  "fecha": "2027-01-15",
  "hora": "21:00",
  "call": "18:30",
  "lugar": "Nombre del sitio",
  "pueblo": "Pueblo",
  "mapa": "https://maps.app.goo.gl/...",
  "notas": "Vestimenta negra, parking atrás"
}
```

- `fecha`: año-mes-día. `hora` y `call`: en formato 24 horas (`21:00` = 9:00 PM). Lo que no sepas, déjalo en `""`.
- Toca **Commit changes**. La app se actualiza sola en uno o dos minutos.
- Los shows que ya pasaron se esconden solos.

## Añadir MP3 al set

1. Sube el MP3 a la carpeta `mp3` (entra a la carpeta → **Add file → Upload files**). Usa nombres sin acentos ni espacios raros, por ejemplo `yellow.mp3`. Máximo 25 MB por archivo si lo subes desde la web.
2. Abre `set.json`, toca el lápiz y añade la canción en `canciones`, en el orden del show:

```json
{
  "playlist": "https://open.spotify.com/playlist/21TKu9sboTADntc5Sxb3t6",
  "canciones": [
    { "titulo": "Yellow", "nota": "Versión ensayo · dic 2026", "archivo": "mp3/yellow.mp3" },
    { "titulo": "Viva la Vida", "nota": "", "archivo": "mp3/viva-la-vida.mp3" },
    { "titulo": "Fix You", "nota": "Ensayo en Drive", "link": "https://drive.google.com/..." }
  ]
}
```

- `archivo` = un MP3 que subiste a la carpeta `mp3` (se escucha dentro de la app).
- `link` = un link de Drive o Dropbox (abre aparte). Úsalo para archivos grandes.

## Importante

- El repositorio es **público**: cualquiera que tenga el link puede ver las fechas y escuchar los MP3. No pongas información privada en las notas.
- Si un cambio no aparece, cierra y abre la app otra vez.
