# Haven

Reproductor de música para Windows, hecho en Rust, que toca la música de tu propio servidor
[Navidrome](https://www.navidrome.org/) (o cualquier otro compatible con Subsonic).

![Haven](assets/logo.png)

- **Modo DJ**: mezcla a tempo las canciones que elijas, pasando batería, bajo y voz por separado.
- **Karaoke**: quita la voz de cualquier canción y pinta la letra a medida que se canta.
- **Letras** sincronizadas, buscadas en [LRCLIB](https://lrclib.net/). Si el servidor tiene los tiempos de cada sílaba (archivos `.ttml`), se pintan al ritmo de la voz; si solo hay tiempo por línea, la app estima el avance dentro de la línea. Con romaji y traducción cuando el servidor las trae.
- **Radio de una canción**: al poner una canción suelta se arma una cola de hasta 15 que van con ella (parecidas, del mismo género y artista). Los álbumes y playlists conservan su orden.
- **Me gusta**, portada en grande y un fondo animado del espacio mientras suena la música.
- **Importar playlists** de YouTube, Spotify, Deezer o Apple Music: arma la lista con las canciones que ya están en tu servidor. No descarga música.
- Ecualizador, velocidad y tono, repetir un tramo, canciones guardadas para escuchar sin internet y barra lateral que se puede ocultar (botón ☰ o `Ctrl+B`).

## Instalar

1. Descarga `Instalar-Haven.exe` de la [última versión](../../releases/latest).
2. Ábrelo y sigue los pasos. No pide permisos de administrador. Si Windows muestra «Windows protegió su PC», elige *Más información* y luego *Ejecutar de todas formas*: el programa no está firmado.
3. Abre Haven y escribe la dirección del servidor, tu usuario y tu contraseña.

**Haven no trae música ni letras**: hace falta un servidor.

- **Si alguien te da acceso al suyo**, paso a paso:
  1. Pídele tres datos: la dirección del servidor, tu usuario y tu contraseña (una cuenta tuya, no la del administrador).
  2. Si el servidor está en una red privada con [Tailscale](https://tailscale.com/download), instálalo en tu PC e inicia sesión. Después acepta la invitación o el equipo compartido que esa persona te envíe.
  3. Instala Haven (arriba) y, en la pantalla de entrada, escribe la dirección, el usuario y la contraseña.
  4. Si no conecta: comprueba que Tailscale esté activo (ícono junto al reloj) y que la dirección esté escrita completa, con `https://` o `http://` y el puerto.
- **Si quieres el tuyo**: instala [Navidrome](https://www.navidrome.org/docs/installation/windows/) y apúntalo a tu carpeta de música; en la misma PC la dirección es `http://127.0.0.1:4533`.

Requisitos: Windows 10 (1809) o posterior de 64 bits y unos 2 GB libres. El karaoke usa la tarjeta gráfica si admite DirectX 12; si no, el procesador.

## Créditos

Hecho con [Slint](https://slint.dev/). Separación de instrumentos con [Demucs](https://github.com/facebookresearch/demucs) (Meta) y de voz con el modelo MDX-Net Kim Vocal 2 de KimberleyJSN, distribuido con [Ultimate Vocal Remover](https://github.com/Anjok07/ultimatevocalremovergui).

Este repositorio solo distribuye los instaladores. El código fuente es privado por ahora.
