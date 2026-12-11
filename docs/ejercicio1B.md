# Ejercicio 1B: Blog Jekyll en un bucket de Amazon S3

Publico el blog "Apuntes IAW" del ejercicio 1A en un bucket de S3, sin CDN, sin HTTPS y sin compilación en la nube.

- **Bucket:** `iaw-actividad21-1b-pelayodiego`
- **Región:** Norte de Virginia (`us-east-1`)
- **URL del sitio:** `http://iaw-actividad21-1b-pelayodiego.s3-website-us-east-1.amazonaws.com`

---

## Captura 1: acceso público y política del bucket

![Captura 1: bloqueo de acceso público desactivado y política del bucket](img/1b-captura-1.png)

Entro en el bucket `iaw-actividad21-1b-pelayodiego`, pestaña **Permisos**. Arriba compruebo que **Bloquear todo el acceso público** está **Desactivado**, porque con el bloqueo activo nadie podría leer los archivos del sitio.

Debajo, en **Política de bucket**, tengo pegada la política de lectura pública:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "LecturaPublica",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::iaw-actividad21-1b-pelayodiego/*"
    }
  ]
}
```

Esta política permite a cualquier persona (`Principal: *`) leer (`s3:GetObject`) todos los objetos del bucket (`/*`), pero no listarlos, subirlos ni borrarlos.

## Captura 2: alojamiento de sitios web estáticos

![Captura 2: alojamiento de sitios web estáticos](img/1b-captura-2.png)

En **Propiedades → Alojamiento de sitios web estáticos → Editar** activo la opción **Habilitar** y elijo el tipo **Alojar un sitio web estático**. Configuro:

- **Documento de índice:** `index.html`, la portada del sitio.
- **Documento de error:** `404.html`, la página que se muestra cuando no se encuentra una URL.

La consola avisa de que para acceder al sitio por el punto de enlace todo el contenido debe ser legible públicamente, algo que ya resolví con la política de la captura 1. Dejo vacías las reglas de redireccionamiento.

## Captura 3: objetos subidos

![Captura 3: objetos subidos al bucket](img/1b-captura-3.png)

En la pestaña **Objetos** hago la primera subida arrastrando el **contenido** de la carpeta `_site` (no la carpeta en sí). En el bucket aparecen 11 objetos:

- Archivos: `404.html`, `index.html`, `feed.xml` y `amplify.yml`.
- Carpetas: `about/`, `assets/`, `contacto/`, `contenedores/`, `docs/`, `proyectos/` y `servidores/`.

`amplify.yml` y `docs/` no forman parte del blog: son archivos del proyecto que Jekyll copió a `_site`. No afectan al funcionamiento.

## Captura 4: sitio publicado

![Captura 4: blog publicado en S3](img/1b-captura-4.png)

Abro el punto de enlace del sitio web (`http://iaw-actividad21-1b-pelayodiego.s3-website-us-east-1.amazonaws.com`) y se ve el blog **Apuntes IAW** con:

- El menú **Sobre mí**, **Contacto** y **Proyectos**.
- Los tres posts: *Mi primer contenedor Docker* (15 oct 2026), *Apache frente a Nginx* (8 oct 2026) e *Instalar Apache en Ubuntu Server* (1 oct 2026).
- El pie de página con mi nombre, el correo y los enlaces a GitHub y Twitter.

El navegador marca **No seguro** porque el endpoint de sitio web de S3 solo sirve por HTTP.