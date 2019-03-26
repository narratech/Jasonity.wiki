Esta es una pequeña guía que explica los problemas que hemos encontrado al traducir código java a c# y cómo los hemos solucionado. 

Expresión en Java     Expresión en C# para Unity     Comentarios
-----------------     --------------------------     -----------
Set                   ISet                           Importante recordar que los interfaces en C# empiezan por I
LinkedHashSet         HashSet                        Es una conversión aproximada, únicamente. Una alternativa interesante que me daría las ventajas de la lista enlazada sería crear mi propio LinkedHashSet de C#: https://stackoverflow.com/questions/9346526/what-is-the-equivalent-of-linkedhashset-java-in-c