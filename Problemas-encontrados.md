* El URL provisto por IMDB contiene un montón de información irrelevante, por lo que se debe realizar una búsqueda bastante directa para encontrar el poster y el trailer. Para ello se utilizo una combinación de regular expressions, substring y json.

* El tiempo para obtener las imágenes y el trailer de la película es bastante extenso ya que se debe conectar a la página descargar todo el URL y realizar una búsqueda a través de este.

* El trailer no se encuentra directamente en el link de IMBD del csv por lo que se debe descargar el URL de este, buscar el componente y buscar dentro de este otro URL que corresponde al del trailer. Esto resulta un poco complejo al tener mucha información innecesaria y tener que realizar una búsqueda muy específica

* Los algoritmos y la forma de obtención de los poster y trailer debe ser generalizada y no debe depender de la película, esto debido a que entre películas el URL puede tener ligeros cambios que afecten la obtención de los datos.

* La paginación de scroll infinito debe irse actualizando constantemente para lograr tener un scroll fluido
