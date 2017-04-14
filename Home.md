# ¿Como publicar un post?

Crear una publicación es tan fácil como crear un archivo dentro de la carpeta [`_posts`](https://github.com/taller-de-programacion-2/taller-de-programacion-2.github.io/tree/master/_posts). Esto lo pueden hacer desde la interfaz de _Github_ o clonando el repositorio.

## Nombre del archivo

El nombre del archivo debe respetar el siguiente formato: `YYYY-MM-DD-NOMBRE.md`, donde:

* `YYYY`: Es el año de la publicación
* `MM`: Mes de la publicación
* `DD`: Día de la publicación
* `NOMBRE`: Debe ser un nombre significativo, respetar las siguientes convenciones:
  * Usar minúsculas
  * No usar espacios, reemplazarlos por `-`
  * No usar caracteres _raros_ (letras con tildes, paréntesis, etc)

## Contenido

Como se utiliza _Jekyll_ como generador estático de la página hay que tener en cuenta que se deberá escribir con un formato específico.

### Cabecera

Es importante no olvidar el concepto de [Front Matters](https://jekyllrb.com/docs/frontmatter/), es decir, escribir la cabecera del archivo:

```
---
layout: post
title: music.io
subtitle: Enunciado del Trabajo Práctico 1C 2017
bigimg: /img/path.jpg
tags: [trabajos-practicos, 2017-1C]
---
```

Esta cabecera tiene un formato de [_yaml_](http://yaml.org/), en cual se usarán las siguientes etiquetas:

* `layout`: Es la plantilla a utilizar, para las publicaciones deberá tener siempre el valor de `post`
* `title`: El título de la publicación
* `subtitle`: Subtitulo
* `tags`: _(Opcional)_ Lleva el formato de lista, aunque sea opcional, se recomienda escribir el cuatrimestre al cual pertenece la publicación (utilizando el formato de `YYYY-NC`, donde `YYYY` es el año y `N` el número de cuatrimestre). **Si es publicación de presentación de trabajo práctico** incluir el tag `trabajos-practicos`, esto hará que se liste en el histórico de trabajos prácticos.
* `bigimg`: _(Opcional)_ Imagen que se muestra por detrás del título al ver la publicación ([Ejemplo](http://deanattali.com/beautiful-jekyll/2015-02-26-flake-it-till-you-make-it/))

Hay más opciones mirarlas del [`README`](https://github.com/taller-de-programacion-2/taller-de-programacion-2.github.io#yaml-front-matter-parameters) de este repositorio

### Cuerpo

El cuerpo lo deberán escribir en el formato _markdown_. [Github tiene una guía acerca de esto](https://guides.github.com/features/mastering-markdown/).