# Ejercicio 2B: Blog Lagrange con AWS Amplify y GitHub (CI/CD)

Conecto el repositorio del ejercicio 2A a AWS Amplify para que cada `git push` a `main` compile el sitio en la nube y lo publique con HTTPS.

- **Repositorio:** `dpelayog/Actividad21-2A` (rama `main`)
- **App en Amplify:** `Actividad21-2A` (ID `d1brklcuzb3z84`)
- **URL del sitio:** `https://main.d1brklcuzb3z84.amplifyapp.com`

---

## Captura 1: `_config.yml` con `baseurl` vacío y la `url` de Amplify

![Captura 1: _config.yml con baseurl y url](img/2b-captura-1.png)

Abro `_config.yml` en VS Code, en el proyecto `actividad21-2A`. Dejo:

```yaml
baseurl: ""
url: "https://main.d1brklcuzb3z84.amplifyapp.com"
```

`baseurl` va vacío porque en Amplify el sitio vive en la raíz del dominio, y no en `/Actividad21-2A` como en GitHub Pages. La `url` ya es la que me dio Amplify. A la izquierda se ve el explorador, con la carpeta `docs/` del ejercicio 2A.

## Captura 2: `amplify.yml` y subida de los cambios

![Captura 2: amplify.yml y comandos git](img/2b-captura-2.png)

Creo `amplify.yml` en la raíz del proyecto. Es el archivo que le dice a Amplify cómo compilar:

- `preBuild`: muestra la versión de Ruby, instala Bundler, configura `vendor/bundle` como ruta de las gemas y ejecuta `bundle install`.
- `build`: compila con `JEKYLL_ENV=production bundle exec jekyll build`.
- `artifacts`: publica el contenido de `_site`.
- `cache`: guarda `vendor/` para acelerar las siguientes compilaciones.

En la terminal se ve el `git push` anterior (GitHub avisa de que el repositorio se movió a `Actividad21-2A`) y los comandos `git add .` y `git commit -m "Amplify"` con los que subo estos cambios.

## Captura 3: `exclude` con `vendor/`

![Captura 3: _config.yml con exclude vendor](img/2b-captura-3.png)

Al final de `_config.yml` añado:

```yaml
exclude:
  - vendor/
```

Amplify instala las gemas en `vendor/bundle`, y con esta línea Jekyll no intenta procesar esa carpeta al compilar el sitio.

## Captura 4: aplicación desplegada en Amplify

![Captura 4: panel de Amplify con la rama main desplegada](img/2b-captura-4.png)

En la consola de Amplify, en la app **Actividad21-2A**, aparece la rama **main** como **Ramificación de producción** con el estado **Implementación realizada**. Se ve:

- El ID de la aplicación: `d1brklcuzb3z84`.
- El dominio: `https://main.d1brklcuzb3z84.amplifyapp.com`.
- Que la última implementación fue hace 0 minutos y que viene de la confirmación `Amplify / Actividad21-2A:main`.

## Captura 5: sitio publicado

![Captura 5: sitio Lagrange publicado en Amplify](img/2b-captura-5.png)

Abro `https://main.d1brklcuzb3z84.amplifyapp.com` y se ve el blog Lagrange con su cabecera y el menú **About**, **Writing** y **Contact**, los estilos aplicados y las imágenes de los posts. La conexión es HTTPS. Con esto compruebo que `baseurl: ""` es correcto para Amplify.