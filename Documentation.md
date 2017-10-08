# Introducción


  Gestión de usuarios con sus categorias.
***


## Entities
![entidades](https://raw.githubusercontent.com/rafaelfalconi/APAW-ECP2-RAFAELFALCONI/master/docs/ECP-employee-category.png)
# API Rest

## Crear una nueva categoria **POST/categories**
Admite varias veces la misma categoria, pero no llamadas sin cateogria o categoria vacia

### Ejemplo : **POST/categories{15:Marketing}**
Entrada | Respuesta | Respuesta sin categoria
--------|-----------|------------------------
categoryId long,categoryRank:int categoryTitle:String| CREATE (201) | BAD_REQUEST(400) {"error"="CategoryFieldInvalidException"}

***
## Lee una categoria **GET /categories/{id}**

Ejemplo : **GET/categories/2

Paramaetro | Respuesta | Respuesta si id no existe, id no es long
-----------|-----------|-------------
--|OK(200) {"id":1564."rank":1,"title":"Marketing"}|BAD_REQUEST(400) {"error":"CategoryIdNotFoundException"} {"error":"RequestInvalidException"}

***
## Lista de categorias **GET /categories**

Ejemplo : **GET/categories/2

Paramaetro | Respuesta | 
-----------|-----------|
--|OK(200) [{"id":1."rank":1,"title":"Marketing"},{"id":2."rank":2,"title":"Sistemas"}]|

***
## Crear una nuevo usuario**POST/users**
### Ejemplo : **POST/users{15:Rafael,true,1}**
Entrada | Respuesta | Respuesta sin categoria
--------|-----------|------------------------
userId:long, userName:String, userActive:boolean, categoryId: long| CREATE (201) | BAD_REQUEST(400) {"error"="CategoryFieldInvalidException"}





