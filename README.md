# Black Hawk Down

Juego táctico sobre la batalla de Mogadiscio (3 y 4 de octubre de 1993).
Creado y desarrollado por **Jesús Navas Aller · ÉPSILON Games Studio** (España).

Proyecto sin ánimo de lucro. Basado en el libro *Black Hawk Down: A Story of Modern War* (Mark Bowden, 1999),
en la película *Black Hawk Down* (2001, Ridley Scott) y en su banda sonora (Hans Zimmer).
Los derechos del libro, la película y la banda sonora pertenecen a sus titulares.

## Cómo jugar

Es una página web: abre `index.html` desde un servidor (no con doble clic, porque el navegador bloquea la carga de
modelos y sonidos desde disco). La forma más sencilla es GitHub Pages:

1. Sube todo el contenido de esta carpeta a la raíz del repositorio (`index.html`, `a/`, `img/`, `media/`, `snd/`).
2. En el repositorio: **Settings → Pages → Branch: main / (root) → Save**.
3. A los pocos minutos el juego estará en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

Para probarlo en tu ordenador: `python3 -m http.server` dentro de la carpeta y abre `http://localhost:8000`.

## Estructura

- `index.html` — el juego completo (código, estilos y textos)
- `a/` — modelos 3D y sus texturas
- `img/` — imágenes, texturas e interfaz
- `media/` — música e intro/final en vídeo
- `snd/` — efectos de sonido
