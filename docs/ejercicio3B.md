# Ejercicio 3B: Sitio de tema libre en AWS Amplify sin Git

Publico el sitio del ejercicio 3A (tema Jekyll *academic*) en AWS Amplify **sin conectar ningún repositorio**. En este modo Amplify no compila nada: publica exactamente el ZIP que le subo.

- **App en Amplify:** `app2495` (ID `d2vaijpi52lzlo`)
- **URL de staging:** `https://staging.d2vaijpi52lzlo.amplifyapp.com`
- **URL de producción:** `https://main.d2vaijpi52lzlo.amplifyapp.com`

---

## Captura 1: el ZIP del sitio

![Captura 1: actividad21-3A.zip en la carpeta Descargas](img/3b-captura-1.png)

En el explorador de archivos, en la carpeta **Descargas**, tengo el ZIP `actividad21-3A.zip` (53,6 MB) con el sitio ya compilado. Es el archivo que voy a arrastrar a Amplify.

## Captura 2: contenido del ZIP

![Captura 2: contenido del ZIP con index.html en la raíz](img/3b-captura-2.png)

Abro el ZIP para comprobar su contenido. `index.html` está **en la raíz**, junto a `contact.html`, `courses.html`, `cv.html`, `people.html` y `publications.html`, y las carpetas `2020`, `assets`, `courses`, `people` y `publications`. No hay una carpeta `_site` por encima, que es lo que exige Amplify: se comprime el contenido de la carpeta de salida, no la carpeta.

## Captura 3: aplicación creada con la rama `staging`

![Captura 3: panel de Amplify con la rama staging](img/3b-captura-3.png)

Creo la aplicación en Amplify con la opción **Implementar sin Git** y arrastro el ZIP. Amplify le asigna el nombre `app2495`. En el panel aparece la rama **staging** con el estado **Implementación realizada**, y su dominio:

`https://staging.d2vaijpi52lzlo.amplifyapp.com`

Esta rama es solo el nombre de un entorno de Amplify, no una rama de Git. A su derecha está el botón **Implementar actualizaciones**, que uso más adelante.

## Captura 4: sitio abierto en `staging`

![Captura 4: sitio en staging con el título original](img/3b-captura-4.png)

Abro la URL de `staging` y se ve el sitio con el tema *academic*, con el título **academic** y la descripción *a Jekyll theme for academia*, el menú (people, publications, courses, cv, contact) y la imagen de la portada. Es la primera versión publicada.

## Captura 5: sitio actualizado en `staging`

![Captura 5: sitio en staging con el título cambiado](img/3b-captura-5.png)

Tras cambiar algo y volver a subir el ZIP (pasos de las capturas 6 a 8), recargo la misma URL de `staging` y el cambio se ve: ahora el título es **IAW** y la descripción es *Tema de Jekyll para practica IAW*. Así compruebo que la actualización se ha publicado en la misma rama.

## Captura 6: nuevo ZIP generado desde `_site`

![Captura 6: carpeta _site con el nuevo ZIP](img/3b-captura-6.png)

Para actualizar el sitio abro la carpeta `_site` del proyecto (`Repositorios/actividad21-3A/_site`), que contiene el sitio compilado: `2020`, `assets`, `courses`, `people`, `contact.html`, `index.html`, etc. Selecciono todo su contenido y lo comprimo. El resultado es el nuevo ZIP `actividad21-3A3.zip` (53,6 MB), que aparece seleccionado.

## Captura 7: compilación del sitio

![Captura 7: compilación con jekyll build](img/3b-captura-7.png)

En la terminal, dentro de `~/Repositorios/actividad21-3A`, compilo el sitio con:

```bash
JEKYLL_ENV=production bundle exec jekyll build
```

Jekyll lee `_config.yml` y genera el sitio en la carpeta `_site`. La advertencia sobre `bigdecimal` es un aviso de Ruby 3.4 y no impide la compilación.

## Captura 8: Implementar actualizaciones

![Captura 8: botón Implementar actualizaciones en la rama staging](img/3b-captura-8.png)

En el panel de la aplicación, en la rama **staging**, pulso **Implementar actualizaciones** (marcado en rojo) y arrastro el nuevo ZIP compilado.

## Captura 9: nueva ramificación `main`

![Captura 9: agregar ramificación main](img/3b-captura-9.png)

Pulso **Agregar ramificación** y relleno:

- **Nombre de la aplicación:** `app2495`.
- **Nombre de la ramificación:** `main`.
- **Método:** **Arrastrar y soltar**, con **Elegir la carpeta.zip** para subir el archivo.

Amplify recuerda que hay que comprimir el contenido de la salida de compilación y no la carpeta de nivel superior.

## Captura 10: las dos ramas desplegadas

![Captura 10: panel con las ramas staging y main](img/3b-captura-10.png)

El panel de `app2495` muestra ahora **2 ramificaciones**, las dos con **Implementación realizada**:

- **staging:** `https://staging.d2vaijpi52lzlo.amplifyapp.com`.
- **main:** `https://main.d2vaijpi52lzlo.amplifyapp.com`.

Con esto tengo un entorno de pruebas y uno de producción sin usar Git. El paso "Conectar nuevas ramificaciones" figura como **Conectado**.

## Captura 11: sitio publicado en `main`

![Captura 11: sitio publicado en la rama main](img/3b-captura-11.png)

Abro `https://main.d2vaijpi52lzlo.amplifyapp.com` y se ve la versión definitiva con el título **IAW** y la descripción *Tema de Jekyll para practica IAW*. El navegador ofrece traducir la página porque el contenido del tema está en inglés.