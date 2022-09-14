# First steps

The first thing is to follow the steps of `Install from github` in the `readme`, where it is also explained how to launch the tests to verify that everything is going well (in some Windows installations the tests fail because of how the line breaks of the templates, although I haven't detected what causes the failure because on my Windows machines they do run correctly), and also to access the calculator example, in `examples/MyCalculator`. That same example is used to see the structure of folders and files by default:

Lo primero es seguir los pasos de `Install from github` del `readme`, donde se explica también como lanzar los test para comprobar que todo va bien (en algunas instalaciones de Windows fallan los tests por cómo se generan los saltos de línea de las plantillas, aunque no he detectado qué provoca el fallo porque en mis equipos con Windows 10 sí se ejecutan correctamente), y también se para acceder al ejemplo de la calculadora, en `examples/MyCalculator`. Ese mismo ejemplo sirve para para ver la estructura de carpetas y ficheros por defecto:

  * Carpeta `code`: el código fuente de la aplicación "anotado".
  * `config.json`: es un fichero de configuración para decirle al motor cuales son los delimitadores de las anotaciones (en función de la extensión de los ficheros), y qué ficheros y carpetas se deben ignorar al generar los productos.
  * `extra.js`: en este fichero javascript se pueden definir funciones y variables que se pueden usar durante el proceso de derivación. Lo más habitual es que esté vacío, ya que solo hace falta para temas avanzados.
  * `model.[json|xml]`: el *feature model*. En el ejemplo está en formato *json*, pero soporta el XML editado con FeatureIDE.
  * `product.json`: en este fichero tenemos la configuración de un producto concreto para poder generarlo. Para entenderlo, lo mejor es ver el código anotado y así se puede ver que lo que aparece en el código referenciado viene de aquí. Se divide en la lista de *features* que se incluyen en un fichero y un mapa con ciertos datos para interpolar.

Además de los ejemplos, se puede revisar los tests implementados para comprobar como funcionan el motor, la gestión de la variabilidad o cualquier otro detalle del derivador, ya que hay tests para todas las funcionalidades porque se siguió TDD en su desarrollo.

# Tipos de anotaciones

El motor de derivación soporta tres tipos de anotaciones. Vamos a suponer que tenemos un producto con un JSON de especificación tal que así:

```
{
  features: [ A, B, C ],
  data: {
    formularios: [ { nombre: "formularioA" }, { nombre: "formularioB" }, { nombre: "formularioC" } ]
    tituloAplicacion: "Aplicación de ejemplo"
  }
}
```

## Anotación normal

Las anotaciones normales se interpretan por el motor y simplemente se ejecutan al mismo tiempo. Suelen servir para incluir condiciones `if` o bucles. A continuación se muestra un ejemplo de una anotación normal. El código mostrado es java, por lo que los delimitadores son `/*% %*/`). 

```
/*% if (feature.A) { %*/
código a incluir en caso de que la feature A sea seleccionada
/*% } 
    if (feature.X) { %*/
código a incluir en caso de que la feature X sea seleccionada
/*% } %*/
```

El resultado con la especificación de ejemplo sería:

```
código a incluir en caso de que la feature A sea seleccionada
```

## Anotación de interpolación

Estas anotaciones se utilizan para incluir valores generados en las anotaciones directamente en el código generado. A continuación se muestra un ejemplo de una anotación de interpolación. El código mostrado es html, por lo que los delimitadores son `<!--% %-->`). Como vemos, las anotaciones de interpolación se indican con el carácter `=` a continuación del delimitador de inicio (`<!--%=`).

```
<head>
  <title><!--%= data.tituloAplicacion %--></title>
</head>
```

El resultado con la especificación de ejemplo sería:

```
<head>
  <title>Aplicación de ejemplo</title>
</head>
```

## Anotaciones de generación de ficheros

Las anotaciones de generación de ficheros sirven para generar nuevos ficheros a partir de la especificación. Son necesarios por ejemplo para crear las clases de cada entidad en función de un modelo de datos, o, para nuestro ejemplo, para crear un fichero por cada formulario indicado en la propiedad `data.formularios`. Funcionan de una forma diferente al resto, ya que siempre tienen que estar al principio de los ficheros, y tienen que contener la implementación de una función que reciba la especificación (`data` y `feature`) y devuelva un array de objetos con dos propiedades: `fileName` y `context`. Indicamos este tipo de anotaciones con el carácter `@` a continuación del delimintador de inicio. A continuación se muestra un ejemplo con código html (delimitadores `<!--% %-->`).

```
<!--%@ return data.formularios.map(function(form) {
    return {
        fileName: normalize(form.nombre) + '.html',
        context: form 
    };
})%-->
<head>
  <title><!--%= context.nombre %--></title>
</head>
```

El resultado serían tres ficheros, uno por cada formulario del array `data.formularios`, con nombres `formularioA.html`, `formularioB.html` y `formularioC.html` (explico la función normalize más abajo en este documento). Para cada fichero generado, el contenido puede estar anotado y tiene acceso a una variable `context` definida en la anotación de generación de ficheros. En este caso estamos pasando a `context` el objeto de cada formulario en sí, que para cada elemento lo que hace la anotación es `context: form`. En el resto del contenido del fichero se pueden usar anotaciones de todo tipo (incluso se pueden enlazar varias veces las anotaciones de generación de ficheros). El resultado de la plantilla anterior con el ejemplo de arriba serían los siguientes tres ficheros:

* `formularioA.html`: 
```
<head>
  <title>formularioA</title>
</head>
```
* `formularioB.html`: 
```
<head>
  <title>formularioB</title>
</head>
```
* `formularioC.html`: 
```
<head>
  <title>formularioC</title>
</head>
```

# Otros

## Función `normalize`

La función `normalize(str, upper)` está definida en el propio código del motor. Se puede usar en cualquier anotación. Lo que hace es quitar espacios y caracteres raros de una cadena de texto. El primer parámetro sería la cadena en cuestión (o la variable con la cadena). El segundo parámetro sirve para indicar si el resultado debe empezar por letra mayúscula o minúscula. 

```
normalize('Alex Cortiñas');         // alexCortinas
normalize('Alex Cortiñas', true);   // AlexCortinas
normalize('Alex _ Cortiñas', true); // AlexCortinas
```

## Artículo sobre la herramienta en castellano

[1] es un artículo inicial de la herramienta en un congreso nacional, donde se explica un poco el funcionamiento básico y la motivación para crearla. 

[1] Brisaboa, N. R.; Cortiñas, A.; Luaces, M. R.; Pedreira, O.: "[Aplicando scaffolding en el desarrollo de Líneas de Producto Software](https://lbd.udc.es/Repository/Publications/Drafts/1472199879813_CEDI_2016_paper_80.pdf)", en Actas de las XXI Jornadas de Ingeniería del Software y Bases de Datos (JISBD 2016), Ediciones Universidad de Salamanca, Salamanca (España), 2016, pp. 23-36. 

