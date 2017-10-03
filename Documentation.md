# Introducción


  Gestión de usuarios con sus categorias.
***


## Entities

# API Rest

## Crear una nueva categoria **POST/category**
Admite varias veces la misma categoria, pero no llamadas sin cateogria o categoria vacia

### Ejemplo : **POST/category{15:Marketing}**
Entrada | Respuesta | Respuesta sin categoria
--------|-----------|------------------------
categorRank:int| CREATE| BAD_REQUEST(400) 
categoryTitle:String|(201)  |{"error"="CategoryFieldInvalidException"}
-------------------|--------|--------------------------



