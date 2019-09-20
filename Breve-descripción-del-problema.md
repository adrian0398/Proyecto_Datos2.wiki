TecFlix es una aplicación para visualizar metadata y trailers de películas o series de televisión. Es una aplicación de escritorio que consume un dataset de películas que se encuentra en un archivo de extensión csv. Dicho csv contiene 5044 películas con su director, año de estreno y un link de IMDB, la aplicación debe mostrar todas las películas del dataset y mostrar información sobre estas. La aplicación sigue el URL de IMDB y descarga la página con su respectivo trailer y el poster.

La aplicación debe poseer el siguiente aspecto:

![](https://cdn1.imggmi.com/uploads/2019/9/21/c3b0685fc268468f2acedc046cd3a30f-full.png)

Al tener un dataset extenso la aplicación debe ser escalable evitando la sobrecarga de la memoria. Para ello se debe recurrir a la paginación manteniendo así la página anterior, la actual y la siguiente. La aplicación debe tener un modo de paginación normal y un modo de scroll infinito escalando los elementos al hacer zoom y debe adaptarse al tamaño de la ventana.

En el modo scroll infinito se cargan paginas nuevas y se descargan las no visibles, mientras que en la paginación tradicional se tiene un paginador con números para poder saltar entre páginas.


