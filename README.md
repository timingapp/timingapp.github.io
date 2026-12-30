# Página de enlaces (etapa 7)

Estos archivos van en el repositorio **público** `timingapp/timingapp.github.io` (de la organización timingapp), que GitHub publica
gratis en https://timingapp.github.io (GitHub Pages).

| Archivo | Para qué |
|---|---|
| `r/index.html` | Lo que ve quien toca un enlace de rutina y **no** tiene la app: el nombre de la rutina, "Abrir en la app" y "Conseguir la app". |
| `.well-known/assetlinks.json` | La "prueba" de que la app es dueña del dominio. Con ella, Android abre los enlaces directamente en la app, sin preguntar. Lleva la huella SHA-256 de la llave con que se firma la app. |
| `.nojekyll` | Sin este archivo vacío, GitHub Pages esconde las carpetas que empiezan por punto (como `.well-known`). |
| `index.html` | Una portada sencilla. |
| `privacidad/index.html` | Política de privacidad (español e inglés). Google Play y la pantalla de consentimiento de Google piden su enlace: https://timingapp.github.io/privacidad/ |

La rutina viaja en el enlace después de `#`. El navegador no envía esa parte a GitHub: la página
la lee en el propio móvil.

Cuando la app se publique en Google Play hay que **añadir** a `assetlinks.json` la huella SHA-256
de la llave de Google Play (Play Console › Integridad de la app › Firma de apps), además de la de
depuración.
