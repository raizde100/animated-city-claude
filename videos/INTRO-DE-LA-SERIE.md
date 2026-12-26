# Intro "Así funciona"

Archivo: `chavimochic/compositions/intro.html`. Es igual en todos los videos; solo cambian dos variables:

- `episodio`: título del capítulo (hasta 46 caracteres).
- `acento`: color de fondo del capítulo.

Para un video nuevo: copia `intro.html`, `assets/musica/intro.wav`, `assets/voz/02.wav`, `assets/fonts/` y
`assets/vendor/gsap.min.js`, y monta la escena en el `index.html` nuevo:

```html
<div id="intro" data-composition-id="intro" data-composition-src="compositions/intro.html"
     data-start="…" data-duration="…" data-track-index="1" data-width="1920" data-height="1080"
     data-variable-values='{"episodio":"Título nuevo","acento":"#0F86AE"}'></div>
```

La duración es la misma que en `chavimochic/index.html`.
