Esta es una pequeña guía que explica las dificultades que hemos encontrado al traducir código Java a C# para Unity y cómo los hemos resuelto. Está organizada según el orden alfabético de las expresiones encontradas:

| Expresión Java   | Expresión C#/Unity   | Explicaciones y comentarios  |
| ---------------- |:--------------------:| ----------------------------:| 
| boolean          | bool                 | Ojo que es muy fácil de olvidarse de ir cambiando esto |
| LinkedHashSet    | HashSet              | Es una conversión aproximada, únicamente. Una alternativa interesante para obtener las ventajas de una lista enlazada sería crear [nuestro propio tipo LinkedHashSet](https://stackoverflow.com/questions/9346526/what-is-the-equivalent-of-linkedhashset-java-in-c) |
| Object           | object               | En C# object en minúscula es el alias recomendado para System.Object |
| Set              | ISet                 | Importante recordar que los interfaces en C# empiezan por I |
| Set (addAll)     | ISet (UnionWith)     | Parece el método equivalente |
| String           | string               | En C# string en minúscula es el alias recomendado para System.String |
|                  |                      |                             |
 
                                              
                                 