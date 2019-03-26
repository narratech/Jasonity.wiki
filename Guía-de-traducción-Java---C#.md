Esta es una pequeña guía que explica los problemas que hemos encontrado al traducir código java a c# y cómo los hemos solucionado. 

| Expresión Java   | Expresión C#/Unity   | Explicaciones y comentarios  |
| ---------------- |:--------------------:| ----------------------------:|
| Set              | ISet                 | Importante recordar que los interfaces en C# empiezan por I |
| LinkedHashSet    | HashSet              | Es una conversión aproximada, únicamente. Una alternativa interesante para obtener las ventajas de una lista enlazada sería crear [nuestro propio tipo LinkedHashSet](https://stackoverflow.com/questions/9346526/what-is-the-equivalent-of-linkedhashset-java-in-c) |
|   |        |     |

          
                                              
                                 